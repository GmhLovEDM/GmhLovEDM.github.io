---
title: "Failure Detection in Depth: Heartbeats, Phi Accrual, SWIM and Lifeguard — How Distributed Systems Decide a Node Is Dead"
tag: architecture
description: Why no system can tell a slow node from a crashed one, and how real systems trade detection time against mistakes anyway — FLP and the Chandra–Toueg completeness/accuracy classes, ◇W and why consensus tolerates wrong suspicions, the Chen–Toueg–Aguilera quality-of-service metrics and gray failure; fixed heartbeat timeouts; the φ accrual detector and why Akka (normal distribution, 100 ms deviation floor, 3 s acceptable pause) and Cassandra (effectively exponential, phi_convict_threshold 8 ≈ 18.4 s, local pause guard) compute it so differently; SWIM ping, ping-req, suspicion, incarnation numbers, piggybacked dissemination and the e/(e−1) detection bound; HashiCorp Lifeguard's local health multiplier, dynamic suspicion timeouts and buddy system as implemented in memberlist; how Kubernetes node leases, etcd, ZooKeeper and Envoy outlier detection fit in; and three reproducible Python simulations
date: "2026-12-08T13:40:50.000Z"
---

## Goal

Every distributed system has a line of code that decides another machine is gone. Raft calls it an election timeout, Cassandra calls it conviction, Akka calls a member unreachable, Consul marks a node failed, Kubernetes sets a node's `Ready` condition to `Unknown`, and a load balancer ejects a host. Whatever triggers on that decision (a leader election, a hinted handoff, a rebalance, pods evicted, traffic shifted) is often more expensive than the failure it reacts to.

The decision is also impossible to get exactly right. A process that is slow cannot be told apart from one that has crashed, and that is a theorem, not an engineering gap. So a failure detector is really a policy for trading **detection time** against **mistakes**, and the interesting question is how good systems make that trade:

- why a fixed timeout is both too fast and too slow at the same time;
- how the **phi accrual** detector (Akka, Cassandra) turns heartbeats into a suspicion level, and why Akka and Cassandra compute it so differently;
- why all-to-all heartbeating does not scale and how **SWIM** gets constant per-member load with ping, ping-req, suspicion and gossip;
- why SWIM still accuses healthy nodes when the *accuser* is the sick one, and how HashiCorp's **Lifeguard** extensions in memberlist fix that;
- what all of this means for Kubernetes node leases, etcd, ZooKeeper sessions and Envoy outlier detection.

Three small Python programs run the numbers along the way. They use only the standard library; every table below is their real output on this box. This post sits next to the earlier ones on [Raft](/blog/131-raft-consensus-deep-dive/en), [distributed clocks](/blog/155-distributed-clocks-lamport-vector-hlc-truetime/en), [leaderless replication](/blog/163-leaderless-replication-quorums-hinted-handoff/en), [distributed locks and fencing tokens](/blog/168-distributed-locks-leases-fencing-tokens/en) and [retry storms](/blog/173-retry-storms-backoff-jitter-retry-budgets/en): those posts are about what to do once you believe a node is gone, this one is about how you come to believe it.

## 1. The theory: what a failure detector can and cannot promise

### Why "is it dead?" has no exact answer

Fischer, Lynch and Paterson proved in 1985 that no deterministic protocol can guarantee consensus in an asynchronous system if even one process may crash. The root of the proof is exactly our problem: with no bound on message delay or processing speed, a process that has not answered yet might answer in the next microsecond. Any rule that waits forever never detects a crash; any rule that stops waiting can be wrong.

Real networks are not fully asynchronous, but they are not synchronous either. A heartbeat can be late because of a full NIC queue, a TCP retransmission, a stop-the-world GC pause, a VM steal-time spike, a kernel stuck in direct reclaim or a container throttled by its CPU quota. From the outside all of these look the same as death for a while.

### Chandra and Toueg: completeness and accuracy

Chandra and Toueg (JACM 1996) turned this into a precise vocabulary that is still the right way to think about any detector. A failure detector is a local module that outputs a list of *suspected* processes, and it is judged by two kinds of property:

- **Completeness**: crashed processes are eventually suspected. *Strong* completeness means every correct process eventually suspects every crashed one permanently; *weak* completeness means at least one correct process does.
- **Accuracy**: correct processes are not suspected. *Strong* accuracy means never; *weak* accuracy means some correct process is never suspected; the *eventual* versions (◇) allow mistakes for an arbitrary but finite time.

The classes combine these: the perfect detector P (strong completeness, strong accuracy) is impossible in a partially synchronous system, but the *eventually perfect* ◇P and the *eventually weak* ◇W can be implemented once delays eventually stabilise. Chandra, Hadzilacos and Toueg then showed that ◇W is the weakest detector with which consensus is solvable. Three practical consequences follow:

1. **Mistakes are part of the contract.** Raft, Paxos and ZAB are safe under any number of wrong suspicions; wrong suspicions only cost liveness (an unnecessary election). If your system is *unsafe* when the detector is wrong, the bug is in the system, not the detector. That is the whole point of fencing tokens.
2. **Completeness is cheap, accuracy is expensive.** "Suspect after N seconds of silence" is trivially complete. All the engineering in this article goes into accuracy.
3. **"Eventually" hides the tuning.** An eventually accurate detector in practice is a timeout that grows after each mistake, or one that adapts to observed delays. Both appear below.

### Quality-of-service metrics

Chen, Toueg and Aguilera ("On the Quality of Service of Failure Detectors", IEEE Transactions on Computers, 2002) gave the metrics that matter for tuning:

| Metric | Meaning | What it costs you |
| --- | --- | --- |
| Detection time T_D | crash to permanent suspicion | unavailability before failover |
| Mistake recurrence time T_MR | time between two wrong suspicions | how often you fail over for nothing |
| Mistake duration T_M | how long a wrong suspicion lasts | how long a healthy node is treated as dead |
| Query accuracy probability P_A | chance that a random query gets the right answer | quality of routing decisions |

Every knob in every system below moves along the T_D versus T_MR curve. You cannot improve both with the same information; you can only get better information (more heartbeats, more observers, knowledge of your own health), which is what phi accrual, SWIM and Lifeguard each do.

### What counts as a failure

The theory assumes *crash-stop*: a process works correctly and then stops. Production failures are messier:

- **Crash-recovery**: the process restarts with the same identity and maybe stale state. Detectors need incarnation numbers or epochs to tell the old life from the new one.
- **Omission**: some messages are lost, in one direction only, or only on one path. A node can receive your heartbeats and still be unable to reach you.
- **Gray failure**: Huang et al. ("Gray Failure: The Achilles' Heel of Cloud-Scale Systems", HotOS 2017) describe components that are degraded in ways some observers see and others do not, their *differential observability*. The heartbeat thread is fine while the request path is stuck on a dead disk. Heartbeat-based detection is structurally blind to this, which is why passive signals from real traffic (section 6) complement it.

## 2. Heartbeats and the fixed timeout

The basic design is push heartbeats: process q sends "I am alive" every Δ, and observer p suspects q when nothing has arrived for a timeout T. Pull designs (p pings, q answers) are equivalent for detection and additionally measure the round trip.

With a fixed T the trade-off is blunt:

- Detection time is roughly T − (time since last heartbeat) ≈ T − Δ/2 on average, so lowering T is the only way to detect faster.
- Every pause longer than T, and every run of ⌈T/Δ⌉ − 1 consecutive lost heartbeats, is a false suspicion.

The right T is a property of the *path*, not of the code. 2 s is generous inside one rack and hopeless across a congested WAN link; 5 s is safe for a JVM with small heaps and a guaranteed false positive for one that takes 8 s full GCs. A fixed constant shipped in a config file is tuned for whatever environment its author had.

## 3. Phi accrual: suspicion as a continuous value

Hayashibara, Défago, Yared and Katayama ("The φ Accrual Failure Detector", SRDS 2004) made two changes. First, the detector outputs a *level* instead of a boolean, so different consumers can act at different thresholds. Second, the level is computed from the observed distribution of heartbeat inter-arrival times, so it adapts to the path.

The definition: keep a window of recent inter-arrival intervals; let T_last be the arrival time of the most recent heartbeat and P_later(t) the probability, under the fitted distribution, that the next heartbeat arrives more than t after the previous one. Then

```text
φ(t_now) = −log10( P_later(t_now − T_last) )
```

φ = 1 means a 10% chance that suspecting now is a mistake, φ = 2 means 1%, φ = 8 means 10^−8 *under the model*. The last two words are the catch, as the experiment shows.

### Akka: a normal distribution plus a pause allowance

Akka's `PhiAccrualFailureDetector` fits a normal distribution to the window (mean and standard deviation), approximates its CDF with the logistic function `1 / (1 + exp(−y·(1.5976 + 0.070566·y²)))`, and adds two safety terms. From `akka-cluster`'s `reference.conf`:

| Setting | Default | Role |
| --- | --- | --- |
| `heartbeat-interval` | 1 s | how often heartbeats are sent |
| `threshold` | 8.0 | φ at which a member becomes unreachable |
| window size | 1000 intervals | how much history the mean and deviation use |
| `min-std-deviation` | 100 ms | floor so a very regular link does not produce a needle-thin distribution |
| `acceptable-heartbeat-pause` | 3 s | added to the mean: tolerated GC pauses or lost heartbeats |
| `monitored-by-nr-of-members` | 9 | each member is watched by this many others, not by everyone |

The `acceptable-heartbeat-pause` is the important one: the distribution's mean is shifted to `mean + 3 s`, so a crash is detected at roughly `1 s + 3 s + z·σ`. Without it, a normal fit on a calm link has σ of a few milliseconds and convicts after a single lost heartbeat.

### Cassandra: an exponential distribution

Cassandra's `FailureDetector` (`org.apache.cassandra.gms`) keeps a window of 1000 inter-arrival times per endpoint, but only uses their mean. Its `phi()` returns `t / mean`, and the conviction check multiplies by `PHI_FACTOR = 1 / ln 10`:

```java
// org.apache.cassandra.gms.FailureDetector (trunk), abridged
private final double PHI_FACTOR = 1.0 / Math.log(10.0); // 0.434...
...
double phi = hbWnd.phi(now);                 // (now - tLast) / mean
if (PHI_FACTOR * phi > getPhiConvictThreshold())
    // convict: mark the endpoint down
```

That is exactly φ for an exponential distribution, where P_later(t) = e^(−t/mean) and −log10 of it is t / (mean · ln 10). The default `phi_convict_threshold` is 8, so with gossip every second the conviction time is 8 × ln 10 × 1 s ≈ 18.4 s. The exponential distribution has a heavy tail compared to the normal one, so it is far more tolerant and far slower. The source also carries two production lessons:

- inter-arrival times longer than a cap (by default the initial value, twice the gossip interval) are not recorded, so a long partition does not teach the detector to tolerate long partitions;
- if the *local* node itself was paused for more than `cassandra.max_local_pause_in_ms` (default 5000 ms), it refuses to convict anyone, because the silence was its own fault. Lifeguard generalises this idea.

### Experiment 1: fixed timeouts versus two kinds of phi

`phi_sim.py` simulates one day of 1 Hz heartbeats under four network profiles and evaluates six detectors. Because φ only grows while no heartbeat arrives, each detector boils down to a threshold time t* computed from its current window: a gap longer than t* is a false suspicion, and a crash at a random point after the last heartbeat is detected t* minus that offset later.

```python
from statistics import NormalDist
import math

STD_NORMAL = NormalDist()

def fixed(timeout):
    return lambda w: timeout

def phi_normal(threshold, min_std, acceptable_pause):
    # phi(t) = -log10(1 - CDF(t)), CDF = Normal(mean + pause, std)
    z = -STD_NORMAL.inv_cdf(10.0 ** -threshold)
    return lambda w: w.mean() + acceptable_pause + max(w.std(), min_std) * z

def phi_exponential(threshold):
    # Cassandra: phi = (t / mean) / ln(10)  ->  t* = threshold * ln(10) * mean
    return lambda w: threshold * math.log(10.0) * w.mean()

for prev, cur in zip(arrivals, arrivals[1:]):
    limit = detector(window)          # elapsed time at which phi crosses threshold
    if cur - prev > limit:
        false_suspicions += 1
    detect.append(max(limit - rng.uniform(0, INTERVAL), 0.0))
    window.add(cur - prev)
```

Profiles: *calm LAN* (5 ms mean jitter, 0.1% loss), *noisy* (50 ms jitter, 1% loss, a 0.5–2.5 s pause every ten minutes on average), *WAN jitter* (400 ms mean jitter, 2% loss) and *rare long pauses* (calm network, one 4–8 s pause per hour on average). The output, false suspicions per day and detection latency after a crash:

```text
== profile: calm LAN, 86314 heartbeats over 24 h ==
detector                           false suspicions/day  mean detect (s)  p99 detect (s)
fixed 2 s                                            46             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                           93             0.66            1.24
phi normal, th 8, std>=100ms                         86             1.06            1.55
phi normal, Akka defaults                             0             4.06            4.55
phi exponential, th 8                                 0            17.94           18.43

== profile: noisy, 85488 heartbeats over 24 h ==
fixed 2 s                                           570             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                          900             1.34            1.99
phi normal, th 8, std>=100ms                        899             1.34            1.98
phi normal, Akka defaults                             0             4.34            4.98
phi exponential, th 8                                 0            18.12           18.66

== profile: WAN jitter, 84723 heartbeats over 24 h ==
fixed 2 s                                          3010             1.50            1.99
fixed 5 s                                             0             4.50            4.99
phi normal, th 8, no floor                            3             3.26            3.81
phi normal, th 8, std>=100ms                          3             3.26            3.82
phi normal, Akka defaults                             0             6.26            6.82
phi exponential, th 8                                 0            18.28           18.85

== profile: rare long pauses, 86311 heartbeats over 24 h ==
fixed 2 s                                            69             1.50            1.99
fixed 5 s                                            23             4.50            4.99
phi normal, th 8, no floor                           96             0.91            2.52
phi normal, th 8, std>=100ms                         93             1.22            2.51
phi normal, Akka defaults                            23             4.22            5.51
phi exponential, th 8                                 0            17.94           18.44
```

What the numbers say:

- **"φ = 8 means one mistake in 10^8" is false whenever the model is wrong.** On the calm LAN a pure normal fit produced 93 false suspicions per day, about one per lost heartbeat. Heartbeat gaps are not normally distributed: they are a narrow peak at Δ plus a discrete bump at 2Δ (one loss) and a long tail (pauses). A normal fit sees only the peak. The 100 ms floor barely helps; the `acceptable-heartbeat-pause` term is what actually makes Akka's detector usable, and with it the detector behaves much like a well-chosen fixed timeout of about 4 s.
- **Adaptation pays off when the path changes.** On the WAN profile the 2 s fixed timeout raised 3010 false suspicions while the normal-φ detectors, which learned σ ≈ 0.4 s, raised 3 and detected crashes in about 3.3 s. Akka's defaults stretched to 6.3 s on the same path without any configuration change. A fixed timeout would need to be re-tuned per environment; φ does it per peer.
- **Nothing adapts to an event it has not seen.** Rare 4–8 s pauses fooled every detector whose threshold sits below 8 s: 23 false suspicions per day for both the 5 s timeout and Akka's defaults. Only Cassandra's exponential φ survived, at the price of 18 s detection everywhere. If your process can pause for 8 s, either budget for it in the timeout or remove the pause; no statistics will save you.
- **The exponential fit is the conservative end of the curve.** It never produced a false suspicion in any profile and was the slowest in all of them. That is a sensible choice for a database whose reaction to a convicted node (hints, read repair, stream rebuilds) is expensive.

Two practical notes. A heartbeat window of 1000 intervals at 1 Hz remembers about 17 minutes, so φ reacts to a changed path within minutes, not instantly. And φ is a per-pair statistic: each observer computes its own value, so two members can disagree about a third, which is why the decision to *remove* a member should not be any single observer's.

## 4. SWIM: failure detection that scales

All-to-all heartbeating costs O(n²) messages per interval for the cluster and O(n) per member. With 1000 members at 1 Hz, every node handles a thousand heartbeats a second just to know who is alive. Gossip-style heartbeating (van Renesse, Minsky and Hayden, "A Gossip-Style Failure Detection Service", Middleware 1998) reduced the message count by gossiping heartbeat counters, but each message still carries state for the whole membership and detection time grows with cluster size.

SWIM (Das, Gupta and Motivala, "SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol", DSN 2002) separates the problem into a **failure detector** and a **dissemination** component and makes both cost a constant amount per member per protocol period.

### The probe

Every protocol period T' (memberlist's LAN default: 1 s), member M_i:

1. picks a target M_j and sends `ping`;
2. if no `ack` arrives within a probe timeout (memberlist: 500 ms), it sends `ping-req(M_j)` to k other members (memberlist `IndirectChecks`: 3), each of which pings M_j and relays any ack back;
3. if no direct or indirect ack has arrived by the end of the period, M_i marks M_j as **suspect**.

The indirect probe is the key accuracy mechanism. A single lossy link between M_i and M_j, or one congested path, no longer causes a false accusation: k other paths must fail as well. In memberlist the helpers also send a `nack` if *they* cannot reach the target, which tells M_i that the helpers themselves are alive and responsive.

### Suspicion, incarnations and refutation

Marking a member dead straight away would turn every slow ack into a removal. SWIM's suspicion sub-protocol adds a grace period:

- a `suspect {M_j, incarnation}` message is disseminated; members that receive it start a suspicion timer;
- if M_j hears that it is suspected, it increments its **incarnation number** and disseminates `alive {M_j, incarnation+1}`, which overrides the suspicion everywhere;
- if the timer expires without a refutation, M_j is declared `dead` (memberlist calls it `confirm`/dead), and dead overrides alive for that incarnation.

The precedence rules ("alive with a higher incarnation beats suspect", "suspect beats alive of the same incarnation", "dead beats everything") form a small lattice, which is why membership converges even when messages are reordered. Only M_j may increment its own incarnation, so a stale node cannot resurrect itself by accident; a restarted process typically rejoins with a fresh incarnation.

### Dissemination by piggybacking

SWIM sends no separate gossip messages: membership updates (joins, suspicions, refutations, deaths) are piggybacked on the ping, ping-req and ack traffic that is flowing anyway. Each update is retransmitted a bounded number of times, proportional to log n, which is enough for epidemic spread to reach every member with high probability in O(log n) periods. memberlist adds a separate gossip timer (200 ms, 3 random nodes per round on LAN) and a periodic full-state TCP push/pull sync (30 s) to repair anything that epidemic spread missed.

### Round-robin targets and detection time

If each of the n − 1 surviving members picks a uniformly random target each period, the chance that nobody probes a crashed member in a given period is (1 − 1/(n−1))^(n−1), which tends to 1/e. The expected number of periods until the first probe is therefore 1/(1 − 1/e) = e/(e − 1) ≈ 1.58, independent of n. `swim_sim.py` checks this by simulation:

```text
== 1. periods until some member first probes a crashed member ==
n=   10  mean=1.528 periods  worst seen=10  e/(e-1)=1.582
n=  100  mean=1.586 periods  worst seen=13  e/(e-1)=1.582
n= 1000  mean=1.592 periods  worst seen=9  e/(e-1)=1.582
```

The mean matches, but the tail is unbounded: in one run nobody probed the dead member for 13 periods. SWIM therefore probes in **randomised round-robin** order: each member walks a shuffled list of all members, appending new joiners at random positions. That gives a worst-case bound (the paper's *time-bounded strong completeness*: within 2n − 1 periods, every faulty member is detected by every non-faulty member that has it in its list) without giving up the constant expected time. memberlist does exactly this, reshuffling its node list after each pass.

Total detection time is then *first probe + probe timeout + suspicion timeout + dissemination*, and in practice the suspicion timeout dominates.

## 5. Lifeguard: when the accuser is the sick one

SWIM assumes that if M_i does not receive an ack in time, something is wrong between M_i and the target. HashiCorp's engineers saw a different pattern in Consul clusters: a member starved of CPU (a noisy neighbour, a throttled container, a swapped-out process) could not process incoming acks in time, so it suspected *healthy* members, and because it was equally slow to process refutations, its suspicion timers sometimes expired and it declared them dead. One sick node made healthy nodes flap. Dadgar, Phillips and Currey describe the fix in "Lifeguard: Local Health Awareness for More Accurate Failure Detection" (arXiv 1707.00788, 2017); it is implemented in [memberlist](https://github.com/hashicorp/memberlist), the library under Serf, Consul and Nomad.

Lifeguard is three extensions.

### Local Health Multiplier (LHM)

Each member keeps a small integer "awareness" score, from 0 up to `AwarenessMaxMultiplier − 1` (default max 8). Evidence that *I* am the problem raises it:

- a probe fails and I also did not receive the `nack`s that the helpers should have sent if the target were really unreachable (in memberlist the penalty is the number of missing nacks);
- I have to refute a suspicion about myself;

and successful probes lower it. The score scales the probe deadline: memberlist computes `ProbeInterval × (score + 1)`, so a member that suspects it is slow probes less often and waits up to 8 s for acks before accusing anyone.

### Dynamic suspicion timeout

Instead of a fixed suspicion timer, a suspicion starts at a maximum and shrinks as independent members confirm it. memberlist's code (`state.go`, `suspicion.go`, `util.go`):

```go
// util.go
func suspicionTimeout(suspicionMult, n int, interval time.Duration) time.Duration {
	nodeScale := math.Max(1.0, math.Log10(math.Max(1.0, float64(n))))
	return time.Duration(suspicionMult) * time.Duration(nodeScale*1000) * interval / 1000
}

// state.go, suspectNode: k = SuspicionMult - 2 confirmations wanted
min := suspicionTimeout(m.config.SuspicionMult, n, m.config.ProbeInterval)
max := time.Duration(m.config.SuspicionMaxTimeoutMult) * min

// suspicion.go
func remainingSuspicionTime(n, k int32, elapsed time.Duration, min, max time.Duration) time.Duration {
	frac := math.Log(float64(n)+1.0) / math.Log(float64(k)+1.0)
	raw := max.Seconds() - frac*(max.Seconds()-min.Seconds())
	...
}
```

With the LAN defaults (`SuspicionMult` 4, `SuspicionMaxTimeoutMult` 6, `ProbeInterval` 1 s), our script reproduces the timeouts:

```text
== 2. memberlist LAN suspicion timeouts (SuspicionMult=4, MaxTimeoutMult=6, 1 s) ==
n=     5  min=  4.0s  max=  24.0s  | 0 conf ->  24.0s, 1 conf ->  11.4s, 2 conf ->   4.0s
n=    10  min=  4.0s  max=  24.0s  | 0 conf ->  24.0s, 1 conf ->  11.4s, 2 conf ->   4.0s
n=   100  min=  8.0s  max=  48.0s  | 0 conf ->  48.0s, 1 conf ->  22.8s, 2 conf ->   8.0s
n=  1000  min= 12.0s  max=  72.0s  | 0 conf ->  72.0s, 1 conf ->  34.1s, 2 conf ->  12.0s
n= 10000  min= 16.0s  max=  96.0s  | 0 conf ->  96.0s, 1 conf ->  45.5s, 2 conf ->  16.0s
```

(The comment in `config.go` says the maximum is 120 s for 10k nodes; the code's base-10 logarithm gives 96 s.) The point of the curve: a lone accuser, typically a sick member, has to wait the full 48 s in a 100-node cluster, giving the target plenty of time to refute; when two independent members agree, a real failure is confirmed in 8 s. Lifeguard's paper reports that false positives and true-failure detection time can be reduced *at the same time*, because the system now distinguishes corroborated from uncorroborated suspicions instead of treating them all the same.

### Buddy system

When a member probes a target it currently suspects, memberlist piggybacks the `suspect` message onto the ping itself (`state.go`: "if this node looks like it's suspect or dead, also tack on a suspect message so that it has a chance to refute"). The target learns about the accusation directly instead of waiting for gossip to reach it, and refutes sooner.

### Experiment 2: one starved member, with and without LHM

`swim_sim.py` also models the Lifeguard scenario in a deliberately simplified form: member D probes healthy targets for one hour, and every message D receives waits in its run queue for 20 ms plus an exponentially distributed delay. A probe succeeds if D processes the direct ack within 500 ms, or any of three relayed acks within the probe deadline. With LHM the deadline is `1 s × (score + 1)`, a failure adds 3 (the missing nacks) and a success subtracts 1, as in memberlist. It counts the suspicions D raises against healthy peers.

```python
def starved_member(mean_delay, hours, lifeguard, rng,
                   probe_timeout=0.5, probe_interval=1.0, indirect=3, max_mult=8):
    def processed_after():
        return 0.02 + rng.expovariate(1.0 / mean_delay)

    score, now, end = 0, 0.0, hours * 3600.0
    probes = suspicions = 0
    while now < end:
        probes += 1
        deadline = probe_interval * (score + 1 if lifeguard else 1)
        direct = 0.001 + processed_after()          # target is healthy
        ok = direct <= probe_timeout
        if not ok:
            relayed = [probe_timeout + 0.002 + processed_after() for _ in range(indirect)]
            ok = min([direct] + relayed) <= deadline
        if ok:
            score = max(score - 1, 0)
        else:
            suspicions += 1
            score = min(score + indirect, max_mult - 1)   # no nacks processed either
        now += max(deadline, probe_interval)
    return probes, suspicions
```

```text
== 3. healthy peers suspected per hour by one starved member ==
  mean run-queue delay  SWIM probes  SWIM susp/h  LHM probes  LHM susp/h
                0.05 s         3600            0        3600           0
                0.20 s         3600            0        3600           0
                0.50 s         3600           29        3450          25
                1.00 s         3600          323        2549         176
                2.00 s         3600         1089        1818         287
```

Plain SWIM's false accusations grow quickly with the accuser's slowness: with a 2 s mean delay it accused a healthy peer on 30% of its probes. With LHM the same member accused 74% fewer peers (287 versus 1089) and also probed less, which takes load off a node that is already struggling. The model leaves out refutation and dynamic suspicion, which in the real protocol stop most of the remaining accusations from becoming deaths: an uncorroborated suspicion waits for the maximum timeout, and the healthy target refutes it. Treat the absolute numbers as illustrative; the shape (local health turns "I can't hear you" into "maybe it's me") is the lesson.

## 6. How real systems detect failure

| System | Mechanism | Defaults worth knowing | What happens on suspicion |
| --- | --- | --- | --- |
| Akka Cluster | φ accrual over heartbeats, normal distribution, each member watched by 9 others | 1 s heartbeat, threshold 8, 3 s acceptable pause | member marked *unreachable*; removal is a separate *downing* decision (for example the Split Brain Resolver) |
| Cassandra | gossip heartbeats, exponential φ | `phi_convict_threshold` 8 (≈ 18.4 s at 1 s gossip), local pause guard 5 s | endpoint marked down locally; coordinators stop routing to it and store hints |
| Consul / Serf / Nomad | memberlist: SWIM + Lifeguard | 1 s probe, 500 ms probe timeout, 3 indirect checks, suspicion 4·log10(n) s up to 6× | node marked failed, gossip spreads it; Consul health checks are a separate layer |
| Raft (etcd) | leader heartbeats, randomised election timeout | etcd: 100 ms heartbeat, 1000 ms election timeout | followers start an election; safety comes from terms, not the timeout |
| ZooKeeper | client session heartbeats to the ensemble | session timeout bounded to 2–20 × `tickTime` | session expires, ephemeral nodes deleted (the basis of ZooKeeper locks) |
| Kubernetes nodes | kubelet renews a `Lease` object in `kube-node-lease`; every heartbeat updates `spec.renewTime` | node controller's monitor grace period, then taint-based eviction after the pods' toleration seconds | `Ready` becomes `Unknown`, `node.kubernetes.io/unreachable` taint, pods evicted later |
| Envoy | active health checks plus passive *outlier detection* on real responses | ejection after 5 consecutive 5xx, base ejection 30 s, at most 10% of hosts ejected | host ejected from the load-balancing set for a growing period |

A few patterns stand out:

- **Suspicion and action are different steps.** Akka separates *unreachable* from *down*; Kubernetes separates `Unknown` from eviction with taints and tolerations; Cassandra's conviction is local and cheap while removing a node from the ring is an operator action. The fast, cheap reaction can be triggered by a single observer; the slow, expensive one should require agreement or time.
- **Passive signals catch gray failures.** Envoy's outlier detection watches the actual request path, so it ejects a host whose health endpoint is fine but whose real responses are failing, exactly the differential-observability case. Its `max_ejection_percent` cap is the passive equivalent of "a sick observer must not remove half the cluster".
- **Leases turn detection into a time contract.** A Kubernetes node lease, a ZooKeeper session and an etcd lease all invert the question: the holder must renew before a deadline, and everybody agrees on what happens when it does not. That is still a timeout, and it is only safe with fencing, because a paused holder does not know its lease expired (see the [fencing token post](/blog/168-distributed-locks-leases-fencing-tokens/en)).

## 7. Engineering playbook

1. **Measure your pause budget first.** Collect p99.9 and maximum GC pauses, CPU throttling periods (`cpu.stat` `nr_throttled` and `throttled_usec` in cgroup v2), steal time and heartbeat delivery delays. A detection timeout below the longest pause you routinely see is a false-positive generator, as Experiment 1's long-pause profile shows.
2. **Send heartbeats from a thread that shares the fate of the service.** A heartbeat thread that keeps running while the request threads are deadlocked creates gray failures. Conversely, a heartbeat thread starved by the same CPU quota as request processing gives an honest signal. Make the choice deliberately.
3. **Prefer adaptive detectors across heterogeneous paths, but bound them.** φ accrual is worth it when one cluster spans racks, zones or regions. Keep a floor (min deviation, acceptable pause) and a ceiling (Cassandra's max interval) so the model can neither become hair-triggered nor learn to tolerate an outage.
4. **Get more observers, not just a smaller timeout.** Indirect probes, a quorum of monitors (Akka's 9 observers), or confirmation counts (Lifeguard) improve accuracy without slowing detection. A single observer's opinion should never trigger an irreversible action.
5. **Teach every node to doubt itself.** If a node was paused, throttled or saw many of its own probes fail, it should stop accusing others: Cassandra's local pause guard and Lifeguard's LHM are the two production examples.
6. **Damp flapping.** Use incarnation numbers or epochs so a refuted suspicion cannot reappear from stale gossip; add hysteresis between "suspect" and "healthy" states; grow ejection times for repeat offenders, as Envoy does.
7. **Make the action safe under mistakes.** Fencing tokens for storage, terms and epochs for leaders, idempotent handoff for work queues. Consensus algorithms show the pattern: the detector only affects liveness.
8. **Watch the detector.** Export φ values or suspicion counts per peer, refutations per node and ejections; alert on a node that accuses many peers (it is probably the sick one) and on a node that is accused by many (it is probably really dead).

## Summary

- Telling a slow process from a crashed one is impossible in general (FLP). Failure detectors are judged by completeness and accuracy (Chandra and Toueg); completeness is easy, accuracy is the engineering, and consensus only needs eventual accuracy (◇W).
- A fixed timeout sets detection time and mistake rate with a single number that is right for only one environment.
- φ accrual outputs a suspicion level derived from observed heartbeat gaps. Akka fits a normal distribution and adds a 3 s acceptable pause; Cassandra effectively uses an exponential distribution, which at threshold 8 and 1 s gossip means about 18.4 s. In the simulation, a raw normal fit flapped on every lost heartbeat, adaptation removed thousands of false suspicions on a jittery path, and nothing survived pauses longer than its threshold except the very conservative exponential fit.
- SWIM achieves constant per-member load with ping, ping-req via k helpers, suspicion with incarnation-number refutation, and piggybacked infection-style dissemination; the expected first detection is e/(e − 1) ≈ 1.58 periods for any n, with round-robin probing bounding the worst case.
- Lifeguard makes SWIM aware that the accuser may be the faulty one: a local health multiplier stretches probe deadlines, suspicion timeouts shrink only with independent confirmations (48 s down to 8 s for 100 nodes in memberlist), and suspects are told directly so they refute sooner.
- In production, separate cheap suspicion from expensive action, combine heartbeats with passive signals from real traffic, and make every action safe when the detector is wrong.

## References

- Michael J. Fischer, Nancy A. Lynch and Michael S. Paterson, [Impossibility of Distributed Consensus with One Faulty Process](https://dl.acm.org/doi/10.1145/3149.214121), JACM 1985
- Tushar Deepak Chandra and Sam Toueg, [Unreliable Failure Detectors for Reliable Distributed Systems](https://dl.acm.org/doi/10.1145/226643.226647), JACM 1996; Tushar Deepak Chandra, Vassos Hadzilacos and Sam Toueg, [The Weakest Failure Detector for Solving Consensus](https://dl.acm.org/doi/10.1145/234533.234549), JACM 1996
- Wei Chen, Sam Toueg and Marcos Kawazoe Aguilera, [On the Quality of Service of Failure Detectors](https://doi.org/10.1109/12.980014), IEEE Transactions on Computers, 2002
- Naohiro Hayashibara, Xavier Défago, Rami Yared and Takuya Katayama, [The φ Accrual Failure Detector](https://doi.org/10.1109/RELDIS.2004.1353004), SRDS 2004
- Robbert van Renesse, Yaron Minsky and Mark Hayden, "A Gossip-Style Failure Detection Service", Middleware 1998
- Abhinandan Das, Indranil Gupta and Ashish Motivala, [SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol](https://doi.org/10.1109/DSN.2002.1028914), DSN 2002
- Armon Dadgar, James Phillips and Jon Currey, [Lifeguard: Local Health Awareness for More Accurate Failure Detection](https://arxiv.org/abs/1707.00788), 2017
- Peng Huang, Chuanxiong Guo, Lidong Zhou, Jacob R. Lorch, Yingnong Dang, Murali Chintalapati and Randolph Yao, "Gray Failure: The Achilles' Heel of Cloud-Scale Systems", HotOS 2017
- HashiCorp [memberlist](https://github.com/hashicorp/memberlist) source: `config.go`, `state.go`, `suspicion.go`, `awareness.go`, `util.go`
- Akka: [Phi Accrual Failure Detector](https://doc.akka.io/docs/akka/current/typed/failure-detector.html), `akka-cluster` `reference.conf`, `PhiAccrualFailureDetector.scala`
- Apache Cassandra: [`FailureDetector.java`](https://github.com/apache/cassandra/blob/trunk/src/java/org/apache/cassandra/gms/FailureDetector.java), `cassandra.yaml` (`phi_convict_threshold`)
- Kubernetes: [Node heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats), [Leases](https://kubernetes.io/docs/concepts/architecture/leases/)
- etcd: [Tuning](https://etcd.io/docs/v3.5/tuning/) (heartbeat interval and election timeout); ZooKeeper: [Programmer's Guide, sessions](https://zookeeper.apache.org/doc/r3.9.3/zookeeperProgrammers.html#ch_zkSessions)
- Envoy: [Outlier detection](https://www.envoyproxy.io/docs/envoy/v1.32.0/intro/arch_overview/upstream/outlier), `outlier_detection.proto`
