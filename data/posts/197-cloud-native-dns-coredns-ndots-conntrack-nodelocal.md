---
title: "Cloud-Native DNS Internals: Stub Resolvers, Kubernetes ndots:5, CoreDNS Plugin Chains, the conntrack 5-Second UDP Race, Negative Caching and NodeLocal DNSCache"
tag: devops
description: "How name resolution really behaves inside a Kubernetes cluster: stub, recursive and authoritative resolvers; UDP, EDNS0, the TC bit and TCP fallback; glibc versus musl query behaviour; why the Pod default ndots:5 turns one external lookup into many queries; the Linux conntrack race that drops one of two parallel A and AAAA packets and costs glibc its 5-second timeout; CoreDNS plugin order, the kubernetes plugin's informer caches and autopath pitfalls; RFC 2308 negative caching, CoreDNS cache TTLs, prefetch and VPC resolver rate limits; mitigations from trailing-dot FQDNs and dnsConfig to NodeLocal DNSCache and Cilium socket-level load balancing; Prometheus metrics, kernel counters and a production checklist"
date: "2026-12-22T11:32:53.000Z"
---

## Goal

Name resolution is the first step of almost every outbound connection, yet in a Kubernetes cluster it is also one of the most common sources of mysterious, periodic latency: a request that normally takes a few milliseconds suddenly takes almost exactly five seconds, and nothing in the application logs explains why. The cause is usually a combination of several small decisions made at different layers: how the C library resolves names, what the Pod's `/etc/resolv.conf` contains, how the kernel tracks UDP flows through connection tracking, and how CoreDNS answers negative lookups.

This post follows a DNS query from the application call down to the kernel and back, and explains each of those layers with the mechanisms that are actually documented in RFCs, manual pages, kernel code and project documentation. It builds on the earlier posts on [Kubernetes Service networking](/blog/133-kubernetes-service-networking/en), [eBPF internals](/blog/149-ebpf-internals-verifier-xdp/en) and the [Kubernetes Gateway API](/blog/165-kubernetes-gateway-api/en).

This post covers:

1. DNS resolution fundamentals: stub, recursive and authoritative servers, transports, and C library differences.
2. Kubernetes `ndots:5` and lookup amplification.
3. The 5-second DNS tail-latency spike caused by the Linux conntrack UDP race.
4. CoreDNS architecture and the plugin chain.
5. Negative caching, TTLs and cache stampedes.
6. Mitigation strategies and their trade-offs.
7. Observability, diagnostics and a production checklist.

## 1. DNS resolution fundamentals

### 1.1 Stub, recursive and authoritative resolvers

RFC 1034 and RFC 1035 describe the DNS name space and protocol. In practice, three roles take part in resolving a name:

- A **stub resolver** lives in the client, usually inside the C library or the language runtime. It does not follow referrals itself. It sends a query with the RD (recursion desired) bit set to a configured recursive resolver and waits for the final answer.
- A **recursive resolver** accepts queries from stub resolvers, walks the delegation chain from the root to the top-level domain and then to the authoritative servers, caches results, and returns the answer.
- An **authoritative nameserver** holds the records for a zone and answers from that data, without doing recursion for the client.

Inside a Pod, the application calls something like `getaddrinfo()`, which is the stub resolver. The stub sends its query to the address in `/etc/resolv.conf`, which in Kubernetes is normally the ClusterIP of the `kube-dns` Service backed by CoreDNS. CoreDNS answers cluster-internal names itself from data it watches in the API server, so for those names it acts as an authoritative server. For everything else it forwards to the recursive resolver configured on the node, which in a cloud environment is often the VPC resolver.

```text
application
   | getaddrinfo("api.stripe.com")
   v
stub resolver (glibc / musl / Go / JVM)
   | UDP query, RD=1, to nameserver from /etc/resolv.conf
   v
CoreDNS (behind kube-dns Service ClusterIP:53)
   |-- cluster.local name?  -> answer from informer cache
   |-- other name           -> forward to node / VPC recursive resolver
                                   |
                                   v
                             root -> TLD -> authoritative
```

### 1.2 UDP, EDNS0, the TC bit and TCP fallback

DNS uses port 53 over both UDP and TCP. Classic DNS limited UDP messages to 512 bytes. EDNS0, specified in RFC 6891, adds an OPT pseudo-record to the additional section that advertises the sender's UDP payload size, among other things. When a response does not fit into the size the client can receive, the server sets the TC (truncated) bit in the header. The stub resolver is then expected to retry the query over TCP. RFC 7766 updates the requirements for DNS over TCP and states that TCP is a required part of a full DNS implementation, both for clients and for servers.

Truncation matters in Kubernetes because many query types can produce large answers: names with many A or AAAA records, DNSSEC-signed responses, and SRV lookups used by headless Services. A path that handles UDP but silently drops TCP on port 53 will resolve small answers correctly and fail on large ones, which makes the failure look intermittent and name-dependent.

### 1.3 glibc versus musl

Two C libraries dominate container images, and their stub resolvers behave differently.

**glibc.** The `resolv.conf(5)` manual page documents these defaults and options:

- `nameserver`: up to `MAXNS` (3) name servers may be listed; they are queried in the order listed, and if no servers are listed, the resolver uses the name server on the local machine.
- `timeout:n`: the number of seconds the resolver waits for a response before retrying; the default is 5, and the value is capped at 30.
- `attempts:n`: the number of times the resolver sends a query before giving up; the default is 2, and the value is capped at 5.
- `ndots:n`: the threshold for the number of dots that must appear in a name before an initial absolute query is made; the default is 1, and the value is capped at 15.
- `single-request` (since glibc 2.10): by default, glibc performs IPv4 and IPv6 lookups in parallel; this option makes glibc perform the IPv6 and IPv4 requests sequentially.
- `single-request-reopen` (since glibc 2.9): the resolver uses the same socket for the A and AAAA requests; this option closes the socket and opens a new one before sending the second request.
- `use-vc` (since glibc 2.14): forces the use of TCP for DNS resolutions.

The `single-request-reopen` description is important: it says glibc sends the A and AAAA requests from the **same socket**, which means the same source IP and source port. Section 3 explains why that detail matters.

**musl.** musl is used by Alpine-based images. Its resolver differs in ways that are documented in musl's release notes and in bug reports from Kubernetes and CoreDNS users:

- musl sends queries to all configured nameservers in parallel and uses the first response, whereas glibc tries them one at a time.
- musl also sends A and AAAA queries in parallel.
- musl reads the `search` list and the `ndots`, `attempts` and `timeout` options from `resolv.conf`, with the same defaults as glibc (`ndots` 1, `timeout` 5, `attempts` 2), but it does not implement glibc options such as `single-request`, `single-request-reopen` or `use-vc`.
- musl treats `timeout` as the total time budget for the whole lookup and divides it by `attempts` to get the interval between retransmissions, whereas glibc waits `timeout` seconds for each attempt.
- musl tries the search domains in order, and if the name has at least `ndots` dots, or ends with a dot, it suppresses the search list entirely and only tries the name as given. glibc, by contrast, tries the name as given first when it has at least `ndots` dots, and still falls back to the search list if that fails.
- musl releases before 1.2.4 did not fall back to TCP for large DNS answers; musl 1.2.4 added TCP fallback for large record lookups.

The practical consequence is that the same Pod spec can produce different DNS traffic depending on the base image, and that tuning `resolv.conf` options such as `single-request-reopen` only affects images whose C library implements those options. Runtimes with their own resolver, such as Go when it uses its pure-Go resolver, add yet another behaviour.

## 2. Kubernetes `ndots:5` and lookup amplification

### 2.1 The default Pod resolver configuration

For a Pod with `dnsPolicy: ClusterFirst`, kubelet writes a resolver configuration that looks like this in the namespace `payments`:

```text
nameserver 10.96.0.10
search payments.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

If the node's own resolver configuration has search domains, kubelet appends them, so a node in a cloud VPC may add a fourth entry such as the provider's internal domain. The `kube-dns` Service address depends on the cluster's Service CIDR; `10.96.0.10` is only the conventional address for the `10.96.0.0/12` range.

### 2.2 How ndots changes the lookup order

`resolv.conf(5)` defines the rule: if a name contains fewer dots than `ndots`, the search list is tried first and the name as given is tried afterwards; if it contains at least `ndots` dots, the name as given is tried first. A name that ends with a dot is always treated as absolute, and the search list is not used.

With the default `ndots:1`, a name such as `api.stripe.com` has two dots and is tried as an absolute name first. With the Kubernetes default `ndots:5`, two dots are fewer than five, so the stub resolver walks the search list first.

### 2.3 The exact sequence for an external hostname

For `api.stripe.com` in the `payments` namespace, glibc produces this sequence of candidate names:

```text
dots in "api.stripe.com" = 2  <  ndots:5  -> search list first

1. api.stripe.com.payments.svc.cluster.local.   -> NXDOMAIN (cluster zone)
2. api.stripe.com.svc.cluster.local.            -> NXDOMAIN (cluster zone)
3. api.stripe.com.cluster.local.                -> NXDOMAIN (cluster zone)
4. api.stripe.com.<node-search-domain>.         -> NXDOMAIN (if a node search domain exists)
5. api.stripe.com.                              -> answer from upstream
```

Each candidate name is normally queried twice by a dual-stack-aware stub: once for an A record and once for an AAAA record. With three cluster search domains, that is 4 names x 2 = 8 queries; with an additional node search domain, it is 5 names x 2 = 10 queries. Only the final pair returns the address the application wanted. The earlier queries are answered by CoreDNS from the cluster zone with NXDOMAIN, so they are cheap individually, but they multiply the number of packets, conntrack entries and CoreDNS requests per lookup.

```text
Pod stub                      CoreDNS
   |-- A    api.stripe.com.payments.svc.cluster.local -->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.payments.svc.cluster.local -->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com.svc.cluster.local ---------->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.svc.cluster.local ---------->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com.cluster.local -------------->
   |<-- NXDOMAIN ---------------------------------------
   |-- AAAA api.stripe.com.cluster.local -------------->
   |<-- NXDOMAIN ---------------------------------------
   |-- A    api.stripe.com ---------------------------->
   |<-- A records --------------------------------------
   |-- AAAA api.stripe.com ---------------------------->
   |<-- AAAA records -----------------------------------
```

### 2.4 Trailing-dot FQDNs and `ndots:2`

There are two common ways to avoid the amplification for external names:

- **Trailing dot.** Writing the name as `api.stripe.com.` marks it as absolute. The search list is skipped, and only the A and AAAA queries for the absolute name are sent. This requires control over the hostname in configuration or code, and some libraries or URL parsers may not accept or preserve a trailing dot.
- **Lowering ndots.** Setting `ndots:2` in the Pod's `dnsConfig` makes any name with two or more dots be tried as absolute first. `api.stripe.com` then resolves in two queries, and if the absolute lookup succeeds, no search is performed.

The trade-off of lowering `ndots` appears with short, multi-dot names that are meant to be cluster-internal. Kubernetes documents short names such as `my-svc.my-namespace`, which expands through the search list to `my-svc.my-namespace.svc.cluster.local`. That name has one dot, so it still uses the search list with `ndots:2`. But a name with two dots, such as `my-svc.my-namespace.svc`, has exactly two dots: with `ndots:2` it is tried as an absolute name first, which produces an NXDOMAIN from the upstream resolver before the search list is tried. The lookup still succeeds if the search list is tried afterwards, but it adds an external query and its latency, and it leaks the internal name to the upstream resolver. Applications and charts that rely on such names can therefore behave differently after `ndots` is lowered, which is why this change should be made per workload and checked against the names the workload actually uses.

## 3. The 5-second DNS tail-latency spike: the Linux conntrack UDP race

### 3.1 Service translation for DNS

Queries from a Pod go to the `kube-dns` ClusterIP, not directly to a CoreDNS Pod. kube-proxy, in iptables or IPVS mode, translates the ClusterIP destination to the address of one of the CoreDNS endpoints. Because DNS mostly uses UDP and UDP has no connection handshake, the kernel uses connection tracking (conntrack) to remember which backend was chosen, so that the reply can be translated back and later packets of the same flow reach the same backend. The earlier post on [Kubernetes Service networking](/blog/133-kubernetes-service-networking/en) explains this translation in more detail.

### 3.2 Two packets, one tuple

As described in Section 1.3, glibc sends the A and AAAA queries in parallel from the same socket by default. Both packets therefore have the same source IP, the same source port, the same destination ClusterIP, the same destination port 53 and the same protocol. For conntrack, they belong to the same flow.

When the first packet arrives, conntrack looks up the tuple, finds nothing, and creates a new entry. Service DNAT picks a backend, for example CoreDNS Pod A, and stores that choice in the entry. The second packet should find the existing entry and be sent to the same backend. The race happens when the second packet is processed on another CPU before the first packet's new entry has been confirmed and inserted into the table:

```text
CPU 0                                   CPU 1
-----                                   -----
A query arrives
lookup tuple: not found
allocate new conntrack entry
DNAT -> CoreDNS Pod A
                                        AAAA query arrives (same tuple)
                                        lookup tuple: not found (entry not inserted yet)
                                        allocate new conntrack entry
                                        DNAT -> CoreDNS Pod B
confirm / insert entry for Pod A
                                        confirm / insert entry for Pod B
                                        -> conflict: entry with this tuple exists
                                        -> insert fails, packet dropped
```

The kernel counts these events. The output of `conntrack -S` includes per-CPU counters such as `insert_failed` and `drop`. When the insert fails because another entry with the same original tuple already exists and the two entries are not compatible, the packet is dropped. The client never receives a reply for that query.

### 3.3 Why the delay is about 5 seconds

The stub resolver has no way to know that a packet was dropped inside the node. It simply waits. As the `resolv.conf(5)` manual page documents, glibc's default `timeout` is 5 seconds, after which it retries. The result is a lookup that normally finishes in milliseconds but occasionally takes about 5 seconds, or a multiple of 5 seconds if retries are also lost. Because the race depends on timing and on the two packets being DNATed in a way that produces conflicting entries, it is intermittent and correlates with concurrency and with the number of CoreDNS backends.

This behaviour was reported and analysed in the Kubernetes issue tracker (issue #56903, "DNS intermittent delays of 5s"), which linked the delays to parallel A and AAAA queries and to conntrack insertion conflicts under DNAT.

### 3.4 Kernel improvements and remaining edge cases

Kernel developers addressed part of the problem with clash resolution in conntrack. When an insertion clashes with an existing entry, the kernel can, under certain conditions, treat the new packet as belonging to the existing entry instead of dropping it. For NAT, the clash can be resolved when the existing entry and the new one are compatible. When the two packets were DNATed to different backends, the NAT mappings differ, and the conflict cannot always be resolved this way. Later kernels also improved handling for UDP. The improvements reduce the frequency of drops, but they do not remove every case, and clusters running older kernels or vendor kernels without the relevant fixes remain exposed.

Other conntrack conditions can produce similar or related DNS problems:

- **SNAT port collisions.** When traffic is source-NATed, for example when Pods reach DNS across nodes with masquerading, or when NodePort traffic is SNATed, the kernel must choose a source port that keeps the translated tuple unique. If many flows collide on the same tuple, insertion can fail.
- **Table exhaustion.** Conntrack entries are stored in a table whose size is limited by `nf_conntrack_max`. When `nf_conntrack_count` reaches the limit, new flows cannot be tracked, and the kernel logs messages about the table being full. UDP DNS queries that create short-lived entries contribute to this pressure on busy nodes.
- **UDP timeouts.** Unreplied UDP flows expire according to `nf_conntrack_udp_timeout`, and UDP flows that have seen traffic in both directions use `nf_conntrack_udp_timeout_stream`. The defaults in the kernel are 30 seconds and 120 seconds. Entries that linger occupy table space, and entries that expire early can change how later packets of a flow are handled.
- **Race with entry deletion.** A related race occurs when a conntrack entry is deleted at the same time as a new packet for the same tuple arrives, which has also been discussed in the context of DNS.

## 4. CoreDNS architecture and the plugin chain

### 4.1 Plugins in a fixed order

CoreDNS is a DNS server written in Go whose functionality comes from plugins. Each server block in the `Corefile` lists plugins, but the order in which plugins are executed is **not** the order in which they appear in the `Corefile`. It is determined by the order in the `plugin.cfg` file used when CoreDNS is built. This makes the chain predictable: a plugin such as `cache` always sits at the same place relative to `kubernetes` and `forward`, regardless of how the configuration file is written.

A request passes through the chain. Each plugin decides whether to handle the request, call the next plugin, or write a response. Plugins can also inspect or modify the response on the way back, which is how `cache` stores answers produced by plugins further down the chain.

```text
query
  |
  v
reload -> ready -> health -> prometheus -> errors -> loadbalance -> cache -> kubernetes -> loop -> forward -> ...
                                                                      |          |                    |
                                                                      |          | cluster.local      | other zones
                                                                      v          v                    v
                                                               store answers  answer from       upstream resolvers
                                                               on the way     informer cache
                                                               back
```

### 4.2 The kubernetes plugin and informer caches

The `kubernetes` plugin serves records for Services and Pods in the cluster. It does not query the API server for each DNS request. Like other Kubernetes controllers, it uses client-go informers: it lists the relevant objects and then watches for changes, keeping a local cache that is updated as objects are created, modified or deleted. DNS requests are answered from this in-memory cache. This keeps lookups fast and protects the API server from DNS query load, but it also means that answers reflect the state of the cache, and a newly created Service becomes resolvable only after the watch event has been processed.

The plugin supports several record types:

- **Service A/AAAA records** for the ClusterIP, for names such as `my-svc.my-namespace.svc.cluster.local`.
- **SRV records** for named ports, such as `_http._tcp.my-svc.my-namespace.svc.cluster.local`.
- **Headless Services** (`clusterIP: None`), which return the addresses of the ready endpoints instead of a ClusterIP.
- **Pod records**, controlled by the `pods` option. The `insecure` mode returns an A record for any Pod IP queried in the form described by the documentation; `disabled` turns Pod records off.
- **Endpoint records** and **EndpointSlice** support, depending on configuration and version.

The `ttl` option sets the TTL of records served by the plugin.

### 4.3 autopath and its pitfalls

The `autopath` plugin tries to move search-path handling from the client to the server. When a Pod queries a name that does not exist as given, the server identifies the client Pod by its source IP, determines its namespace, and applies the search path itself, returning the final answer together with a CNAME that points to the name that matched. The idea is that the client sends one query instead of walking the search list.

The pitfalls are significant:

- It depends on identifying the client by source IP. When the source address is changed by SNAT, or when queries pass through a cache on the node, the mapping from source IP to Pod can be wrong or unavailable.
- It changes the shape of responses by adding CNAMEs, which interacts with client expectations and with caching.
- It adds server-side work, because the server performs the search-path lookups.
- Because of these issues and reported defects, `autopath` is not part of the default Kubernetes CoreDNS configuration, and reducing `ndots` or using fully qualified names is usually preferred.

### 4.4 An annotated Corefile

The following Corefile follows the structure of the default configuration that Kubernetes ships for CoreDNS:

```text
.:53 {
    errors                                  # log errors to standard output
    health {                                # liveness endpoint on :8080
        lameduck 5s                         # keep serving briefly during shutdown
    }
    ready                                   # readiness endpoint on :8181, ready once plugins are ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure                       # serve Pod records for queried Pod IPs
        fallthrough in-addr.arpa ip6.arpa   # pass reverse lookups it cannot answer to the next plugin
        ttl 30                              # TTL for records served by this plugin
    }
    prometheus :9153                        # metrics endpoint
    forward . /etc/resolv.conf {            # forward everything else to the node's resolvers
        max_concurrent 1000                 # limit concurrent queries to upstreams
    }
    cache 30                                # cache positive and negative answers, max TTL 30s
    loop                                    # detect forwarding loops and stop the process
    reload                                  # reload the Corefile when it changes
    loadbalance                             # shuffle A/AAAA records in responses
}
```

Notes on individual lines:

- `health` with `lameduck` lets the server continue to answer for a short time after it receives a shutdown signal, so that in-flight queries are not dropped immediately.
- `ready` reports readiness only when all plugins that implement readiness are ready, which matters while the `kubernetes` plugin is still filling its caches.
- `fallthrough` lets reverse lookups for addresses outside the cluster continue to `forward`.
- `forward . /etc/resolv.conf` uses the resolvers from the CoreDNS container's `/etc/resolv.conf`, which comes from the node.
- `loop` detects a forwarding loop, for example when the upstream resolver forwards back to CoreDNS, and terminates the process so the problem becomes visible.

## 5. Negative caching, TTLs and cache stampedes

### 5.1 RFC 2308 negative caching

RFC 2308 defines negative caching: caching the fact that a name does not exist or that a name has no records of a given type. It distinguishes two cases:

- **NXDOMAIN**: the queried name does not exist.
- **NODATA**: the name exists, but there are no records of the requested type. The response code is NOERROR and the answer section is empty.

RFC 2308 changed the meaning of the MINIMUM field of the SOA record: it is the TTL to be used for negative responses. The TTL of a negative response is the minimum of the SOA MINIMUM field and the SOA record's own TTL. Resolvers must not cache negative answers for longer than that value.

This is directly relevant to Section 2: every search-path candidate for an external name produces an NXDOMAIN from the cluster zone, and those negative answers can be cached by CoreDNS and, depending on the client, by the stub.

### 5.2 The CoreDNS cache plugin

The `cache` plugin caches responses. Its documentation describes separate controls for positive and negative answers:

- `success`: capacity and TTL for caching successful responses (by default, responses with a NOERROR status).
- `denial`: capacity and TTL for caching denial responses (NXDOMAIN and NODATA).
- `prefetch`: refreshes popular cached items before they expire, with parameters for the amount of queries that trigger a prefetch, the duration in which those queries must occur, and the percentage of the TTL at which prefetching starts.
- `serve_stale`: serves expired entries while refreshing them, for a configured duration.

The TTL actually stored for an entry is limited by the TTL in the response and by the configured maximum. In the default Kubernetes Corefile, `cache 30` caps the cache TTL at 30 seconds.

Because search-path lookups generate many NXDOMAIN responses for names that will never exist, the denial cache is important: it allows CoreDNS to answer repeated NXDOMAIN lookups for the same candidate from memory. On the other hand, caching NXDOMAIN for names that are about to be created, such as a Service that is being rolled out, can delay visibility of the new name for up to the negative TTL.

### 5.3 Cache stampedes and upstream limits

When a popular cached name expires, many clients may query it at the same moment, and each query can be forwarded upstream. `prefetch` reduces this by refreshing frequently used entries before expiry. Without it, a burst of identical upstream queries can occur at expiry.

Upstream resolvers also have limits. AWS documents that Amazon Route 53 Resolver limits each elastic network interface to 1024 packets per second destined to link-local services, which include the Route 53 VPC Resolver (reached at the VPC DNS address, the VPC network range base plus two, or at `169.254.169.253`), and rejects packets that exceed this limit. The limit applies per network interface, so the DNS traffic of all Pods on a node shares it. When Pods generate many queries because of search-path amplification, retries after timeouts, or the lack of a local cache, the node can approach this limit, and queries beyond it can be dropped, which again leads to timeouts and retries.

## 6. Mitigation strategies and trade-offs

### 6.1 Trailing-dot FQDNs

Appending a trailing dot to external names avoids search-path lookups entirely. It is precise and has no cluster-wide side effects, but it requires changing every place where such names are configured, and it is easy to miss in third-party software.

### 6.2 Pod dnsConfig

Kubernetes allows per-Pod DNS configuration through `dnsConfig`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payments-api
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
      - name: ndots
        value: "2"
      - name: single-request-reopen
      - name: timeout
        value: "2"
      - name: attempts
        value: "3"
  containers:
    - name: app
      image: registry.example.com/payments-api:v1.4.0
```

- `ndots: "2"` makes external names with two or more dots be tried as absolute first.
- `single-request-reopen` makes glibc open a new socket before sending the second of the A and AAAA requests, so the two queries use different source ports and no longer share a conntrack tuple. It only affects clients that use glibc and honour the option.
- `timeout` and `attempts` change how long a client waits and how often it retries. A shorter timeout reduces the penalty of a dropped packet, but it can also cause premature retries when an upstream resolver is merely slow.
- `use-vc` forces TCP, which avoids the UDP conntrack race but adds connection setup overhead for every lookup.

### 6.3 NodeLocal DNSCache

NodeLocal DNSCache runs a DNS cache as a DaemonSet on every node. Pods send their queries to a link-local address, `169.254.20.10`, which is handled on the same node. The documented design has these properties:

- Queries to the link-local address are intercepted on the node by iptables rules, including rules in the `raw` table with `NOTRACK`, so that this traffic does not create conntrack entries. Avoiding conntrack on the path from the Pod to the local cache avoids the UDP conntrack race for that path.
- The local cache answers from its cache when possible, which reduces the load on CoreDNS and on the upstream resolver.
- Cache misses for cluster names are forwarded to the `kube-dns` Service, and misses for other names can be forwarded to the upstream resolver.
- The `force_tcp` option in the cache's Corefile makes the cache use TCP towards its upstream, which avoids UDP conntrack issues on the path from the node cache to CoreDNS.

```text
Pod stub
   | UDP to 169.254.20.10:53
   v
node iptables (raw: NOTRACK, no conntrack entry)
   |
   v
NodeLocal DNSCache on the same node
   |-- cache hit  -> reply
   |-- cluster.local miss -> kube-dns ClusterIP (TCP if force_tcp)
   |-- external miss      -> upstream resolver
```

A simplified excerpt of the cache configuration:

```text
cluster.local:53 {
    errors
    cache {
        success 9984 30
        denial 9984 5
    }
    reload
    loop
    bind 169.254.20.10
    forward . 10.96.0.10 {
        force_tcp
    }
    prometheus :9253
}
.:53 {
    errors
    cache 30
    reload
    loop
    bind 169.254.20.10
    forward . /etc/resolv.conf
    prometheus :9253
}
```

The trade-offs are operational: a DaemonSet runs on every node, the node must support the link-local address and the required iptables or IPVS setup, and debugging now involves an additional component on the node.

### 6.4 eBPF and Cilium socket-level load balancing

Cilium can replace kube-proxy with an eBPF-based implementation. For socket-level load balancing, Cilium attaches eBPF programs to cgroup hooks so that the translation from Service address to backend address happens when the socket connects, instead of per packet in the netfilter path. For connected UDP sockets, the destination can be translated at connect time, so packets are sent directly to a backend. This can avoid per-packet DNAT and the conntrack state that comes with it. The earlier post on [eBPF internals](/blog/149-ebpf-internals-verifier-xdp/en) describes how such programs are verified and attached.

Cilium also provides DNS-aware network policies, where a DNS proxy observes queries and learns which addresses correspond to allowed names. That feature is about policy enforcement rather than lookup latency, but it means DNS traffic may pass through an additional component that operators should be aware of when diagnosing DNS problems.

### 6.5 Comparison

| Strategy | What it fixes | Scope | Main trade-off |
| --- | --- | --- | --- |
| Trailing-dot FQDN | Search-path amplification for specific external names | Per hostname | Must be applied everywhere the name is used |
| `ndots:2` | Search-path amplification for names with two or more dots | Per Pod | Short internal names with two or more dots are tried as absolute first |
| `single-request-reopen` | Same-socket parallel A/AAAA queries that trigger the conntrack race | Per Pod, glibc clients | Sequential queries add one round trip; no effect on clients that ignore the option |
| `timeout` / `attempts` | Length of the penalty after a lost packet | Per Pod, glibc clients | Short timeouts can cause premature retries |
| `use-vc` | UDP conntrack race, by using TCP | Per Pod, glibc clients | TCP connection overhead per lookup |
| NodeLocal DNSCache | Conntrack on the Pod-to-cache path, CoreDNS and upstream load | Per node | Extra DaemonSet and node configuration |
| Cilium socket-level LB | Per-packet DNAT and related conntrack state for Service traffic | Cluster networking | Requires Cilium as the CNI and kube-proxy replacement |

These measures can be combined. A common combination is NodeLocal DNSCache at the node level plus a per-workload `ndots` adjustment for applications that perform many external lookups.

## 7. Observability, diagnostics and a production checklist

### 7.1 CoreDNS Prometheus metrics

CoreDNS exposes metrics on the port configured by the `prometheus` plugin, `:9153` by default in the Kubernetes configuration. Useful metrics include:

- `coredns_dns_requests_total`: total queries received, labelled by server, zone, view, proto, family and type.
- `coredns_dns_responses_total`: total responses, labelled by response code such as `NOERROR`, `NXDOMAIN` or `SERVFAIL`.
- `coredns_dns_request_duration_seconds`: histogram of request durations.
- `coredns_cache_hits_total` and `coredns_cache_misses_total`: cache hits and misses, labelled by type (`success` or `denial`).
- `coredns_forward_requests_total` and `coredns_forward_responses_total`: queries sent to and responses received from upstreams.
- `coredns_forward_healthcheck_broken_total`: times the forward plugin detected that all upstreams were unhealthy.
- `coredns_panics_total`: panics in CoreDNS.

A high ratio of NXDOMAIN responses compared with successful responses is a hint that search-path amplification is significant. A rising share of forwarded requests and upstream latency in the duration histogram points to upstream resolvers or their limits.

### 7.2 Kernel counters

On the node, conntrack statistics and limits can be inspected with:

```bash
# per-CPU conntrack counters, including insert_failed and drop
conntrack -S

# current number of tracked entries and the table limit
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max

# UDP conntrack timeouts
cat /proc/sys/net/netfilter/nf_conntrack_udp_timeout
cat /proc/sys/net/netfilter/nf_conntrack_udp_timeout_stream

# kernel messages about a full conntrack table
dmesg | grep -i conntrack
```

If `insert_failed` increases while applications report delays of about 5 seconds, the conntrack race is a likely contributor.

### 7.3 Practical diagnostics

```bash
# resolver configuration inside a Pod
kubectl exec payments-api -- cat /etc/resolv.conf

# compare an external name with and without the trailing dot
dig api.stripe.com
dig api.stripe.com.

# ask the cluster DNS Service directly and show query time
dig @10.96.0.10 api.stripe.com A
dig @10.96.0.10 api.stripe.com AAAA

# check CoreDNS Pods and logs
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100

# check the CoreDNS configuration
kubectl -n kube-system get configmap coredns -o yaml

# NodeLocal DNSCache, if installed
kubectl -n kube-system get daemonset node-local-dns
```

To see the search-path sequence itself, a packet capture on the Pod's interface or a DNS query log from CoreDNS shows each candidate name. `dig` output includes the query time, which makes a delay close to 5 seconds easy to spot.

### 7.4 Production checklist

- Record the `/etc/resolv.conf` of each workload and note the base image's C library and version.
- Count DNS queries per external lookup; a large share of NXDOMAIN responses from the cluster zone suggests search-path amplification.
- Prefer fully qualified names with a trailing dot for external dependencies where configuration allows it.
- Consider `ndots` per workload, and check that short internal names still resolve as expected.
- Check kernel versions and whether conntrack clash-resolution fixes are present.
- Monitor `conntrack -S` counters, `nf_conntrack_count` relative to `nf_conntrack_max`, and kernel logs.
- Watch CoreDNS latency histograms, response codes, cache hit ratios and forward metrics.
- Consider NodeLocal DNSCache on nodes with high DNS query rates or conntrack pressure.
- Keep TCP on port 53 allowed by network policies, so truncated responses can fall back to TCP.
- Keep in mind per-interface limits of cloud VPC resolvers when estimating DNS capacity per node.

## Summary

- Applications use a stub resolver that sends recursive queries to the resolver in `/etc/resolv.conf`; in Kubernetes this is the `kube-dns` Service backed by CoreDNS, which answers cluster names and forwards the rest.
- EDNS0 (RFC 6891) advertises larger UDP payload sizes, and responses that do not fit set the TC bit so the client retries over TCP, which RFC 7766 requires implementations to support.
- glibc sends A and AAAA queries in parallel from the same socket by default, waits 5 seconds by default before retrying, and tries nameservers in order; musl queries all nameservers in parallel, reads `ndots`, `attempts` and `timeout`, but treats `timeout` as a total budget and skips the search list entirely for names with at least `ndots` dots.
- With the Pod default `ndots:5`, an external name such as `api.stripe.com` is first combined with each search domain, which produces several NXDOMAIN responses before the absolute lookup, multiplied by A and AAAA queries.
- When parallel A and AAAA packets from the same socket are DNATed to different CoreDNS backends before the first conntrack entry is inserted, one insert can fail and the packet is dropped; glibc then waits for its timeout, producing delays of about 5 seconds.
- CoreDNS runs plugins in the fixed order defined at build time; the `kubernetes` plugin answers from informer caches, and `autopath` has pitfalls that keep it out of the default configuration.
- RFC 2308 negative caching uses the SOA MINIMUM value to cap negative TTLs; the CoreDNS `cache` plugin separates `success` and `denial` caching and supports `prefetch`, and cloud VPC resolvers impose per-interface limits such as 1024 packets per second per ENI on AWS.
- Mitigations include trailing-dot FQDNs, Pod `dnsConfig` options, NodeLocal DNSCache with `NOTRACK` and `force_tcp`, and eBPF socket-level load balancing; each has a different scope and trade-off.
- CoreDNS Prometheus metrics, conntrack counters and simple tools such as `dig` and `kubectl` are usually enough to identify which layer causes DNS latency.

## References

- RFC 1034, [Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- RFC 1035, [Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- RFC 2308, [Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308)
- RFC 6891, [Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891)
- RFC 7766, [DNS Transport over TCP - Implementation Requirements](https://www.rfc-editor.org/rfc/rfc7766)
- Linux manual page, [resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- Linux manual page, [getaddrinfo(3)](https://man7.org/linux/man-pages/man3/getaddrinfo.3.html)
- musl libc, [musl releases and changelog](https://musl.libc.org/releases.html)
- musl libc, resolver source: `src/network/resolvconf.c`, `src/network/lookup_name.c`, `src/network/res_msend.c`
- Kubernetes documentation, [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- Kubernetes documentation, [Using NodeLocal DNSCache in Kubernetes clusters](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/)
- Kubernetes, [NodeLocal DNSCache manifest](https://github.com/kubernetes/kubernetes/blob/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml)
- Kubernetes documentation, [Customizing DNS Service](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/)
- Kubernetes, [Issue #56903: DNS intermittent delays of 5s](https://github.com/kubernetes/kubernetes/issues/56903)
- CoreDNS, [Plugins](https://coredns.io/plugins/)
- CoreDNS, [kubernetes plugin](https://coredns.io/plugins/kubernetes/)
- CoreDNS, [cache plugin](https://coredns.io/plugins/cache/)
- CoreDNS, [forward plugin](https://coredns.io/plugins/forward/)
- CoreDNS, [autopath plugin](https://coredns.io/plugins/autopath/)
- CoreDNS, [Metrics](https://coredns.io/plugins/metrics/)
- Netfilter project, [Conntrack-tools](https://conntrack-tools.netfilter.org/)
- Linux kernel, [nf_conntrack_sysctl documentation](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- Amazon Web Services, Route 53 documentation, "Route 53 VPC Resolver availability and scaling"
- Cilium documentation, [Kube-Proxy Replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- Cilium documentation, [DNS-Based Policies](https://docs.cilium.io/en/stable/security/dns/)
- Earlier posts: [Kubernetes Service Networking](/blog/133-kubernetes-service-networking/en), [eBPF Internals](/blog/149-ebpf-internals-verifier-xdp/en), [Kubernetes Gateway API](/blog/165-kubernetes-gateway-api/en)
