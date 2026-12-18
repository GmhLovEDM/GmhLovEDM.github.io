---
title: "CSS Container Queries in Depth: Size Containment, container-type and container-name, @container Conditions, Style Queries on Custom Properties, Container Units, Scroll-State Queries and Component Layouts"
tag: css
description: "How container queries let a component adapt to the space it is placed in rather than to the viewport: why media queries cannot express component-level responsiveness; why size queries need containment, what inline-size containment does to intrinsic sizing, and the layout cycles it prevents; the container-type values normal, inline-size, size and scroll-state, container names and the container shorthand; how the browser selects the query container for an element from its flat tree ancestors, including pseudo-elements and Shadow DOM; the syntax of @container with size features, range syntax, and, or, not, comma-separated conditions and nesting; style queries on custom properties, plain versus range syntax, @property registration and boolean features; container query length units cqw, cqh, cqi, cqb, cqmin and cqmax, their fallback to the small viewport and guarded fallbacks; scroll-state queries for stuck, snapped and scrollable; transitions triggered by container changes; alternatives such as media queries, ResizeObserver and container units alone; measured results from headless Chrome for containment side effects, container selection, style queries, units, scroll state, transitions and a card component placed in three slots of one page; engineering patterns with Tailwind CSS container variants and a checklist"
date: "2026-12-18T12:31:15.000Z"
---

## Goal

A card component is rarely used in only one place. The same card may appear in a wide main column, in a narrow sidebar, and in a three-column grid, all on the same page and at the same viewport width. Media queries can only ask how wide the viewport is, so a card styled with media queries looks the same in all three places, unless the page adds modifier classes for every placement.

Container queries move the question from the viewport to an ancestor element. A component can say "when the space I am in is at least 480px wide, put the image beside the text", and the answer depends on where the component was placed. Later additions let a query also look at an ancestor's custom properties (style queries) and at scroll-related state (scroll-state queries), and container query length units make sizes proportional to the container.

The mechanism is simple to use but has rules that are easy to get wrong:

- an element cannot query its own size, only the size of an ancestor;
- making an element a size container changes how it is sized, which can collapse it to zero width in some layouts;
- the container that answers a query is not always the nearest container;
- relative units in a query are resolved against the container, not the root;
- style queries in current browsers only look at custom properties.

This post explains these rules, shows how to use them in components, and reports what headless Chrome actually did for each rule. Related background is in the earlier posts on [CSS cascade layers](/blog/187-css-cascade-layers-specificity-scope/en), [CSS Grid](/blog/3-css-grid-layout/en) and the [browser rendering pipeline](/blog/134-browser-rendering-pipeline/en).

This post covers:

1. The problem: viewport queries versus container queries.
2. Containment: why size queries need it.
3. Creating and naming query containers.
4. Selecting the query container.
5. The @container rule and size features.
6. Style queries.
7. Container query length units.
8. Scroll-state queries.
9. Changes, transitions and animations.
10. Alternatives and trade-offs.
11. Measured results in Chrome.
12. Engineering patterns.
13. Checklist.

## 1. The problem: viewport queries versus container queries

A media query evaluates against the user agent or the device: the viewport size, the preferred colour scheme, the pointer type. It is the right tool when the whole page layout changes, for example when a sidebar moves below the content on a small screen.

It is the wrong tool when a component's layout should depend on the space given to that component. Consider a page with a 1200px viewport. The main column might be 800px wide, the sidebar 300px, and each grid cell 260px. A media query such as (min-width: 900px) is true for all of them, so it cannot tell them apart. The traditional workarounds are:

- modifier classes such as card--wide and card--compact, which the page must add by hand and keep in sync with the layout;
- duplicating the component styles for each placement;
- JavaScript that measures elements with ResizeObserver and toggles classes.

Container queries replace these with a declarative rule. The component's wrapper is declared as a container, and the component's styles are conditioned on that container's size. The component then carries its own responsive behaviour wherever it is used.

## 2. Containment: why size queries need it

Normally, the size of a box and the styles of its descendants depend on each other in both directions. The container's width can depend on its content (shrink-to-fit sizing), and a descendant's style can depend on the container's width. If a descendant could change its style based on the container's width, and that style change changed the container's width, layout could loop forever.

CSS resolves this by requiring that a size query container's size in the queried axis does not depend on its contents. Declaring container-type: inline-size applies style containment and inline-size containment to the element and establishes an independent formatting context. Inline-size containment means that the inline-axis intrinsic sizes of the box are computed as if the element had no content. Declaring container-type: size applies size containment on both axes, so the block-axis intrinsic size is also computed as if there were no content.

The practical consequence is that a size container must get its size from the outside: from a definite width, from stretching in a grid or block layout, or from a flex layout that gives it space. If the container is sized by its content, containment removes the content's contribution, and the container can collapse. Section 11 measures this for inline-block, flex and grid layouts.

Style queries and scroll-state queries do not need size containment. Every element is a style query container by default, and scroll-state containers do not apply containment.

## 3. Creating and naming query containers

The container-type property decides which kinds of queries an element can answer:

| Value | Answers | Side effects |
| --- | --- | --- |
| normal (initial) | Style queries and name-only queries | None |
| inline-size | Size queries on the inline axis, plus style and name-only queries | Style and inline-size containment, independent formatting context |
| size | Size queries on both axes, plus style and name-only queries | Style and size containment, independent formatting context |
| scroll-state | Scroll-state queries, plus style and name-only queries | No containment |

There is no block-size value, because single-axis block-size containment is not available. To query height or block-size, the container must use size, which also contains the block axis and therefore needs a definite height from outside.

container-name gives a container one or more names, which are case-sensitive custom identifiers. The container shorthand sets the name, and optionally the type after a slash:

```css
.card-shell { container: card / inline-size; }
.page { container-type: size; container-name: page; }
.panel { container-name: panel wide; }
```

Two details matter in practice. First, the shorthand resets container-type to normal when the type is omitted, so container: other on an element that was an inline-size container turns it back into a style-only container. Second, a name alone does not make an element a size container; names filter which container is selected, and the type decides what can be queried.

## 4. Selecting the query container

For each element and each container condition, the browser selects a query container from the element's ancestor query containers. The selection uses the flat tree, so it crosses shadow boundaries: a slotted element can query a container inside the shadow tree, and a component inside a shadow tree can query a container in the light DOM.

The rules are:

- The selected container must be eligible for every feature in the condition. A size feature needs a size container that supports the relevant axis; a scroll-state feature needs a scroll-state container.
- Without a name, the nearest eligible ancestor container is selected.
- With a name, the nearest eligible ancestor container that has that name is selected, skipping nearer containers with other names or no name.
- If no eligible container exists, the query is unknown, and the styles inside do not apply.
- An element is not its own ancestor, so an element cannot query its own size or style.

Pseudo-elements follow the flat tree as well. ::before, ::after, ::marker and ::backdrop can query their originating element if it is a container, and ::slotted() selectors can query containers inside the shadow tree, including the slot itself.

## 5. The @container rule and size features

The @container rule is a conditional group rule. Its prelude is a comma-separated list of container conditions, and each condition is an optional name followed by an optional query:

```css
@container <container-condition># { ... }

@container card (inline-size > 30em) { ... }
@container (width < 280px) { ... }
@container sidebar { ... }               /* name-only */
```

Size features are width, height, inline-size, block-size, aspect-ratio and orientation. They query the container's content box. Conditions use the same comparison and range syntax as media queries, including the two-sided form:

```css
@container (300px < width <= 480px) { ... }
@container (orientation: landscape) { ... }
@container (aspect-ratio > 1) { ... }
```

Queries combine with and, or and not, as in @supports. A comma-separated list is an "or" in which each condition selects its own container:

```css
@container card (inline-size > 30em), style(--large: true) { ... }
```

The styles apply if an ancestor named card is wider than 30em, or if the nearest style container has --large: true. To require both conditions when they may refer to different containers, nest the queries:

```css
@container card (inline-size > 30em) {
  @container style(--large: true) { ... }
}
```

Relative units and custom properties in a size query are evaluated against the computed values of the query container. So (width > 40em) means 640px inside a container with 16px font size, but 960px inside a container with 24px font size. This differs from media queries, where em is relative to the initial font size.

Prefer inline-size and block-size over width and height in components that may be used in vertical writing modes. In vertical-rl, the inline axis is vertical, so inline-size refers to the container's height.

Size features on the block axis need a container with container-type: size. If the nearest inline-size container is asked about its height, it is not eligible for that axis, and the query looks further up for a size container.

## 6. Style queries

A style query asks about the computed style of an ancestor. The condition is written with the style() function:

```css
.theme-wrapper { --theme: dark; }

@container style(--theme: dark) {
  .card { background: #111; color: #eee; }
}
```

The specification allows style features on any property, but MDN notes that the only style feature currently supported in browsers is custom properties, with or without a value. In practice, style queries are a way to pass configuration down the tree through custom properties and react to it in descendants.

There are three forms:

- Plain syntax, style(--theme: dark): true when the computed value matches the given value.
- Boolean syntax, style(--flag): true when the computed value differs from the property's initial value. For an unregistered custom property the initial value is the guaranteed-invalid value, so any set value makes it true.
- Range syntax, style(--cols > 2) or style(0 < --n < 10): both sides are resolved, parsed as a number, percentage, length, angle, time, frequency or resolution, and compared numerically.

Plain and range syntax behave differently for unregistered custom properties. The computed value of an unregistered custom property is its token sequence as written, so with --n: calc(6/2), the plain query style(--n: 3) is false because the tokens differ, while the range query style(--n = 3) computes the expression and is true.

Registering a custom property with @property gives it a type, so equivalent values compare equal. A property registered as a <color> makes #ff0000 match red; an unregistered property compares tokens, so the two do not match.

A named style query, such as @container theme style(--theme: dark), selects the nearest ancestor container with that name. Because every element is a style container, names are the only way to skip intermediate ancestors that redefine the custom property.

To avoid cycles, the styles applied by a style query should not change the property being queried on the container.

## 7. Container query length units

Container query length units express a length as a percentage of a query container:

| Unit | Relative to |
| --- | --- |
| cqw | 1% of a query container's width |
| cqh | 1% of a query container's height |
| cqi | 1% of a query container's inline size |
| cqb | 1% of a query container's block size |
| cqmin | The smaller of cqi and cqb |
| cqmax | The larger of cqi and cqb |

Each unit is evaluated like a container size query on the relevant axis. The container for each axis is the nearest ancestor container that accepts size queries on that axis. cqw and cqi need an inline-size or size container; cqh and cqb need a size container. If no eligible container exists, the unit falls back to the small viewport size for that axis.

Consequences:

- A container unit used on the container element itself does not refer to that element. It refers to an ancestor container, or to the viewport if there is none.
- cqi and cqb on the same element can refer to different containers.
- Children inherit the computed value, not the container-relative expression.

A common use is fluid type inside a component:

```css
.card h3 { font-size: clamp(1rem, 0.8rem + 1.5cqi, 1.6rem); }
```

Because the fallback to the viewport is silent, the specification suggests guarding container-relative values with a container query that only matches when an eligible container exists, and defining a fallback outside it:

```css
h2 { font-size: 1.2em; }
@container (inline-size >= 0px) {
  h2 { font-size: calc(1.2em + 1cqi); }
}
```

## 8. Scroll-state queries

Scroll-state queries ask about state that depends on scrolling. The container must have container-type: scroll-state. Three features are defined:

- stuck: whether a sticky-positioned container is currently shifted to stay inside an edge, for example stuck: top.
- snapped: whether a snap target is snapped to its scroll snap container along an axis, for example snapped: x.
- scrollable: whether a scroll container has overflow that can be reached by scrolling in a given direction, for example scrollable: bottom.

```css
.sticky-header { container-type: scroll-state; position: sticky; top: 0; }
@container scroll-state(stuck: top) {
  .sticky-header .title { box-shadow: 0 2px 4px rgb(0 0 0 / 0.2); }
}

.carousel { overflow-x: auto; scroll-snap-type: x mandatory; display: flex; }
.slide { container-type: scroll-state; flex: 0 0 100%; scroll-snap-align: start; }
@container scroll-state(snapped: x) {
  .slide .caption { opacity: 1; }
}
```

Scroll state can cause layout cycles, because a style change caused by the state can change the state. The specification avoids this by snapshotting scroll state at specific points in the event loop and using the snapshot until the next update.

These queries replace scroll listeners that add classes such as is-stuck or is-active when a header sticks or a slide snaps.

## 9. Changes, transitions and animations

When a container query changes from false to true or back, the change is a style change event, even if it was caused by an animation or a transition on another element. A transition on a property inside the container therefore starts when the query starts or stops matching, just as it would if a class had been toggled. Changes in computed values caused by container query length units are also style change events.

This means container-driven layout changes can be animated with ordinary CSS transitions, without JavaScript.

## 10. Alternatives and trade-offs

| Approach | Responds to | Cost |
| --- | --- | --- |
| Media queries | Viewport or device | Cannot distinguish placements of the same component on one page |
| Modifier classes | Whatever the page author decides | Manual, must be kept in sync with layout |
| ResizeObserver plus classes | Element size | JavaScript, runs after layout, can cause extra style and layout passes |
| Container size queries | Ancestor container size | Requires containment; container must be sized from outside |
| Container units | Ancestor container size, continuously | Silent fallback to viewport when no container exists |
| Style queries | Ancestor custom properties | Currently limited to custom properties in browsers |

Media queries remain the right choice for page-level layout, and container queries for component-level layout. The two are often combined: media queries arrange the page regions, and each region becomes a container for the components inside it.

ResizeObserver is still useful when the reaction is not a style change, for example when a chart must be redrawn at a new size.

## 11. Measured results in Chrome

All checks below were run in headless Google Chrome 157.0.8103.78 on this machine, with a viewport of 1200x800. Results are computed values read with getComputedStyle, or element sizes read with getBoundingClientRect. Marker colours such as rgb(12, 0, 0) are used only to identify which rule applied.

### 11.1 Containment changes intrinsic sizing

A box containing one line of nowrap text, "A fairly long piece of text content here", was placed in different layouts.

| Layout | Without container-type | With container-type |
| --- | --- | --- |
| display: inline-block, inline-size | 266.83px wide | 0px wide |
| display: inline-block, size | 266.83px wide | 0px wide and 0px high |
| Grid item in repeat(3, 1fr) of 600px, inline-size | n/a | 200px wide |
| Single flex item in a 600px flex row, inline-size, default flex | n/a | 0px wide |
| Table cell in a 600px table, inline-size | n/a | 239.64px wide |

The inline-block collapsed because its shrink-to-fit width is based on its content, and inline-size containment computes that contribution as if the element had no content. The flex item collapsed for the same reason: its flex base size comes from its content. The grid item kept its width because the grid tracks are sized by the grid container, and the table cell kept a width because table layout distributed the table's width.

### 11.2 An element cannot query itself

An element with container-type: inline-size and a width of 300px had a rule @container (width > 200px) that set its own background. The background stayed transparent. The same held for a style query: an element with --k: 1 and a rule @container style(--k: 1) that set its own colour kept the default colour. A wrapper around the element is needed.

Elements without a principal box also cannot serve as size containers. With display: contents on the container, and with a non-replaced inline span as the container, a query (width >= 0px) did not apply to the child.

### 11.3 Names select a further ancestor

An 800px container named page contained a 300px container named widget, which contained the checked elements.

| Query | Result |
| --- | --- |
| @container page (width > 500px) | Applied: the named ancestor page is 800px |
| @container widget (width > 500px) | Not applied: widget is 300px |
| @container page (name only) | Applied |
| @container missing (width > 0px) | Not applied: no container with that name |

The shorthand container: card / inline-size computed to container-type inline-size and container-name card. Adding container: other afterwards computed to normal / other, because the omitted type is reset.

### 11.4 em in a query is relative to the container

Two containers were 700px wide, one with font-size 16px and one with 24px. The query @container (width > 40em) applied inside the first (40em = 640px) and not inside the second (40em = 960px).

The range query (300px < width <= 400px) applied to a child of a 400px container. not (width > 300px) applied inside a 250px container.

A size query using var(), @container (width > var(--bp)), did not apply in this Chrome version, whether --bp was unregistered or registered with @property as a <length>, although the same container matched @container (width > 300px) with --bp: 300px. The var() rules were kept in the stylesheet when read back through CSSOM, so they were parsed, but they did not match.

### 11.5 Axes and writing modes

A vertical-rl container 100px wide and 300px high was checked with three queries:

| Container type | (inline-size > 200px) | (width > 200px) | (block-size > 200px) |
| --- | --- | --- | --- |
| inline-size | Applied | Not applied | Not applied |
| size | Applied | Not applied | Not applied |

In vertical-rl the inline axis is vertical, so inline-size is the 300px height, and the block axis is horizontal, so block-size is the 100px width.

A 400px high container with container-type: inline-size did not answer (height > 200px); the same container with container-type: size did. A 300px by 200px size container matched (orientation: landscape) and (aspect-ratio > 1).

### 11.6 Container units

| Case | Result |
| --- | --- |
| 500px inline-size container with 20px horizontal padding, child font-size: 10cqi | 50px: 10% of the 500px content box |
| Same container, child width: 10cqw | 50px |
| font-size: 10cqi with no container ancestor | 120px: 10% of the 1200px viewport width |
| 800px outer container, 200px inner inline-size container, font-size: 5cqi on a child of the inner | 10px |
| Same, on a child of the outer but not the inner | 40px |
| padding: 5cqi and font-size: 4cqi on the 500px container element itself | 60px and 48px: relative to the viewport |
| 600x300 size container, 200px inner inline-size container, width and height 10cqb | 30px by 30px: cqb came from the outer size container |
| 400px high inline-size container, height: 10cqh | 80px: 10% of the 800px viewport height |
| Same with container-type: size | 40px |

The guarded fallback from section 7 worked as described: an h2 with font-size: 1.2em computed to 19.2px without a container ancestor, and the guarded rule calc(1.2em + 1cqi) computed to 23.2px inside a 400px container.

### 11.7 Style queries

| Case | Result |
| --- | --- |
| --theme: dark on parent, @container style(--theme: dark) | Applied |
| --cols: 3, style(--cols > 2) | Applied |
| @property --n as <integer>, --n: 5, style(--n > 3) | Applied |
| --flag set to an empty value, style(--flag) | Applied |
| --x: 0, style(--x) | Applied: 0 is still a set value |
| --x not set, style(--x) | Not applied |
| Parent display: flex, style(display: flex) | Not applied |
| Parent direction: rtl, style(direction: rtl) | Not applied |
| Parent color blue, style(color: blue) | Not applied |
| --n: calc(6/2), style(--n: 3) | Not applied |
| --n: calc(6/2), style(--n = 3) | Applied |
| --n: calc(6/2), style(--n: calc(6/2)) | Applied |
| Registered <color> --theme: #ff0000, style(--theme: red) | Applied |
| Registered <color> --theme: blue, style(--theme) | Applied |
| Registered <color> --theme not set (initial red), style(--theme: red) / style(--theme) | Applied / not applied |
| Unregistered --theme2: #ff0000, style(--theme2: red) | Not applied |
| Named: container-name theme with --theme: dark, inner element redefines --theme: light | Applied: the named container was selected |

The results agree with MDN: style queries on ordinary properties were parsed but did not match in this browser.

### 11.8 Name-only queries, comma lists and Shadow DOM

A name-only query @container sidebar applied to a descendant of an element with container-name: sidebar and no container-type, while @container sidebarx did not.

A comma-separated condition @container page (width > 600px), style(--never: 1) applied to an element inside a 200px inner container whose 700px ancestor was named page, because the first condition selected page.

Inside an open shadow root, a container query defined in the shadow tree applied to an element in the shadow tree, and a ::slotted(span) rule inside a container query applied to the slotted light DOM span. A container query written in a style element in the light DOM also applied to the slotted span based on the container inside the shadow tree, which shows that selection follows the flat tree.

### 11.9 Scroll-state queries

A sticky header inside a 200px high scroll container was a scroll-state container. Before scrolling, scroll-state(stuck: top) did not apply to its child; after setting scrollTop to 100, it applied.

A horizontal scroll-snap carousel had three slides, each a scroll-state container. Initially the first slide matched scroll-state(snapped: x) and the second did not. After scrolling to scrollLeft 300, the first no longer matched and the second did.

A scroll-state container with content overflowing below matched scroll-state(scrollable: bottom) both before and after scrolling, since content remained below in both cases.

### 11.10 Transitions

A flex row 400px wide contained an inline-size container and a sibling. The container's child had transition: background-color 1s. Widening the sibling from 100px to 300px shrank the container from 300px to 100px, which made @container (width <= 150px) start matching. After 500ms the child's background was the intermediate colour rgb(50, 0, 205), with one running animation, and after 1300ms it was rgb(0, 0, 255). The container query change started the transition.

### 11.11 One card in three slots

A card component was placed in three slots on the same page, 240px, 360px and 640px wide (content widths 238px, 358px and 638px after borders). The card wrapper was container: card / inline-size. The card used one column by default, two columns (200px 1fr) when the container was at least 480px wide, hid .meta below 280px, and set the title with clamp(1rem, 0.8rem + 1.5cqi, 1.6rem).

| Slot | Grid columns | Media width | Title font size | Meta |
| --- | --- | --- | --- | --- |
| 240px | 214px (one column) | 214px | 16.37px | Hidden |
| 360px | 334px (one column) | 334px | 18.17px | Shown |
| 640px | 200px 402px (two columns) | 200px | 22.37px | Shown |

The viewport was 1200px for all three, so a media query could not have produced three different layouts.

## 12. Engineering patterns

### 12.1 Separate the container from the component

Put container-type on a wrapper element, not on the component root, so that the component root can be styled by the query:

```html
<div class="card-shell">
  <article class="card">...</article>
</div>
```

```css
.card-shell { container: card / inline-size; }
.card { display: grid; gap: 12px; }
@container card (width >= 480px) {
  .card { grid-template-columns: 200px 1fr; }
}
```

The wrapper should be placed where it receives its width from the layout, for example as a block that fills its grid cell.

### 12.2 Name containers when they nest

If a component defines its own container and is also placed inside a page-level container, unnamed queries inside the component always refer to the nearest container. Name the containers that queries should target, and use those names in the queries, so that adding a wrapper later does not silently change which container is measured.

### 12.3 Use inline-size by default

Use container-type: inline-size unless the block axis must be queried. It leaves the height dependent on content, which avoids collapsing the height. Use size only for elements with a definite height, such as a fixed-height panel.

### 12.4 Watch for collapsed containers

Avoid making shrink-to-fit elements or content-sized flex items into size containers without giving them a width. If a container unexpectedly has zero width, check whether its width used to come from its content.

### 12.5 Tailwind CSS container variants

Tailwind CSS supports container queries in markup. The @container class marks an element as an inline-size container, and variants such as @md:flex-row apply from a container size upward. @max-md applies below a size, named containers use @container/main with @sm/main, and @container-size creates a size container for units such as cqb.

```html
<div class="@container">
  <div class="flex flex-col @md:flex-row">...</div>
</div>
```

### 12.6 Component libraries

A component library can ship components with their own wrapper containers, so consumers get responsive components without knowing about container queries. Document which element is the container, because consumers who override container-type or add wrappers with container names can change query results.

### 12.7 Fallbacks for older browsers

MDN marks @container as widely available across browsers since February 2023. For older browsers, write the base styles for the smallest layout, and use @supports (container-type: inline-size) to add larger layouts where needed. Browsers that do not support @container ignore the whole block.

## 13. Checklist

- The container is a wrapper around the component, not the component root.
- Size containers get their inline size from the layout, not from their content.
- container-type: inline-size is used unless block-axis queries or cqh/cqb are needed.
- Containers that queries target by name are named, especially when containers nest.
- The container shorthand is not used without a type on an element that should stay a size container.
- inline-size and block-size are preferred for components that may appear in vertical writing modes.
- em values in queries are checked against the container's font size.
- Container units have a fallback for the case where no container exists, or are guarded by a container query.
- Style queries use custom properties, with @property when equivalent values must match.
- Scroll listeners that only toggle classes on stuck, snapped or scrollable state are considered for replacement with scroll-state queries.
- Layouts are checked in every placement of the component, not only at different viewport widths.

## Summary

- Container queries condition styles on an ancestor query container instead of the viewport, so one component can adapt to each place it is used.
- Size queries need containment: inline-size applies inline-size containment, and size applies containment on both axes; in Chrome, a shrink-to-fit inline-block of 266.83px collapsed to 0px when made an inline-size container.
- The query container is the nearest eligible flat tree ancestor, optionally filtered by name; an element cannot query itself.
- Style queries currently work with custom properties in browsers; plain syntax compares tokens, while range syntax compares computed numbers.
- Container units are relative to the nearest eligible container on each axis and fall back to the small viewport size when none exists.
- Scroll-state queries expose stuck, snapped and scrollable state without scroll listeners.
- On one page with a 1200px viewport, the same card rendered in one column with hidden metadata in a 240px slot, one column with metadata in a 360px slot, and two columns in a 640px slot.

## References

- W3C, [CSS Conditional Rules Module Level 5](https://www.w3.org/TR/css-conditional-5/)
- W3C, [CSS Containment Module Level 3](https://www.w3.org/TR/css-contain-3/)
- MDN, [@container CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/@container)
- MDN, [container-type CSS property](https://developer.mozilla.org/en-US/docs/Web/CSS/container-type)
- MDN, [Using container size and style queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
- MDN, [Using container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- Tailwind CSS, [Responsive design: container queries](https://tailwindcss.com/docs/responsive-design)
