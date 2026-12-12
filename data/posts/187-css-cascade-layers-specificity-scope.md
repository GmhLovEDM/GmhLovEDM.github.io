---
title: "CSS Cascade Layers in Depth: Origins, Importance, Specificity, @layer Ordering, revert-layer, @scope Proximity and Shadow DOM Contexts"
tag: css
description: "How the browser decides which declaration wins, step by step: the cascade sorting order from origins and importance through encapsulation context, element-attached styles, cascade layers, specificity and order of appearance; how specificity is counted and how :is(), :where() and :not() change it; how cascade layers are declared with @layer blocks, @layer statements and @import layer(), how first appearance fixes their order, how nested and anonymous layers behave, and why unlayered styles form an implicit final layer; why !important reverses both origin order and layer order, so an important declaration in the first layer beats an important unlayered one; rolling back with revert, revert-layer and unset; scope proximity in @scope and why the scope root adds no specificity; how Shadow DOM encapsulation contexts interact with layers; what happens in browsers that do not support layers; and measured results from Chrome for each rule, including a Tailwind CSS v4 page where unlayered legacy and third-party CSS silently override utilities, plus migration patterns and a practical checklist"
date: "2026-12-12T12:33:41.000Z"
---

## Goal

Every non-trivial stylesheet eventually produces a rule that "should" win and does not. The usual reaction is to make the selector longer, add an ID, or reach for `!important`. Each of those fixes works once and makes the next conflict harder, because it raises the stakes of a competition that is really decided by several criteria in a fixed order, of which specificity is only one.

Cascade layers, introduced in CSS Cascading and Inheritance Level 5, add an explicit criterion to that order. They let you say "component styles beat library styles, and utilities beat component styles" without tuning selectors, and they change what `!important` means in a way that surprises people who only know the old rules.

This article covers:

1. The cascade sorting order, criterion by criterion.
2. Specificity: how it is counted and what `:is()`, `:where()` and `:not()` do to it.
3. Declaring cascade layers: blocks, statements, `@import`, nesting and anonymous layers.
4. Layer ordering, including the implicit unlayered layer.
5. `!important` and the reversal of layer order.
6. Rolling back: `revert`, `revert-layer` and `unset`.
7. `@scope` and scope proximity.
8. Encapsulation contexts: Shadow DOM and layers.
9. Older browsers and graceful degradation.
10. Measured results in Chrome, including a Tailwind CSS v4 integration case.
11. Engineering patterns, migration and a checklist.

## 1. The cascade sorting order

For each element and each property, the browser collects every declaration that applies and sorts them. The declaration that sorts first wins. CSS Cascading and Inheritance Level 5 defines the criteria, in descending priority, and Level 6 inserts scope proximity. Combined, the order is:

| Step | Criterion | Who wins |
| --- | --- | --- |
| 1 | Origin and importance | See the origin list below |
| 2 | Encapsulation context | Normal declarations: outer context. Important declarations: inner context |
| 3 | Element-attached styles | A `style` attribute beats selector-based rules of the same origin and importance |
| 4 | Cascade layers | Normal: the later layer. Important: the earlier layer. Unlayered styles form an implicit final layer |
| 5 | Specificity | The more specific selector |
| 6 | Scope proximity (Level 6) | The scoped rule whose scoping root is nearer to the element |
| 7 | Order of appearance | The last declaration in document order |

The key point is that each step is only consulted when the previous steps tie. Specificity never matters between two declarations in different layers, and source order never matters between two declarations with different specificity.

The origin and importance order, from highest to lowest, is:

1. Transition declarations
2. Important user-agent declarations
3. Important user declarations
4. Important author declarations
5. Animation declarations
6. Normal author declarations
7. Normal user declarations
8. Normal user-agent declarations

Two consequences follow. First, author `!important` beats user-agent and normal author styles, but loses to important user styles and to transitions. Second, for normal declarations the author beats the user, while for important declarations the user beats the author. That inversion is what lets user style sheets enforce accessibility preferences such as larger text, and the same inversion reappears for layers in section 5.

Most application code lives entirely in the normal author origin, so the steps that decide everyday conflicts are element-attached styles, layers, specificity and order of appearance.

## 2. Specificity

Specificity is a triple (A, B, C), compared from left to right:

- **A**: ID selectors.
- **B**: class selectors, attribute selectors and pseudo-classes.
- **C**: type selectors and pseudo-elements.

Universal selectors, combinators and the nesting-neutral parts of a selector add nothing. Inline `style` attributes are not counted as specificity at all; they are handled earlier, at the element-attached step.

```css
#nav .item a:hover      /* (1, 2, 1) */
.card[data-open] > p    /* (0, 2, 1) */
ul li::marker           /* (0, 0, 3) */
```

Selectors Level 4 adds functional pseudo-classes that change the count:

- `:is()` and `:not()` take the specificity of their most specific argument.
- `:where()` always has zero specificity, including everything inside it.
- `:has()` takes the specificity of its most specific argument, like `:is()`.

This makes `:where()` the standard tool for writing defaults that are easy to override. A reset such as `:where(ul, ol) { padding-inline-start: 0; }` matches lists but can be overridden by a single type selector.

The trap is that specificity is global to the selector. Adding a wrapper ID "just to be safe" raises A for every declaration in that rule, and the next override has to match or exceed it. Over years, this produces stylesheets where selectors grow steadily longer and `!important` becomes the only escape. Layers attack the problem at a different step, before specificity is considered.

## 3. Declaring cascade layers

A cascade layer is a named group of declarations inside one origin and one encapsulation context. There are three ways to put rules into a layer.

**Block form**, with rules inline:

```css
@layer reset {
  :where(ul, ol) { padding: 0; list-style: none; }
}
```

**Statement form**, which declares names without rules and fixes their order up front:

```css
@layer reset, vendor, base, components, utilities;
```

**Import form**, which puts an entire imported stylesheet into a layer:

```css
@import url("vendor-widget.css") layer(vendor);
@import url("legacy.css") layer;
```

The bare `layer` keyword creates an anonymous layer. Reusing a name adds rules to the same layer; it does not create a new one, and it does not change the layer's position.

Layers can be nested. A nested layer is written with a dot, and `framework.theme` is a different layer from a top-level `theme`:

```css
@layer framework {
  @layer theme { /* framework.theme */ }
}
@layer framework.theme { /* same layer as above */ }
@layer theme { /* a different, top-level layer */ }
```

An **anonymous layer** is created by `@layer { ... }` or `@import ... layer;`. Each anonymous layer is unique and cannot be referenced later, so nobody outside can add rules to it. The specification notes that libraries can use this to hide internal sub-layers: wrap internal files in unnamed layers, import the wrapper into a named `base` layer, and consumers can address `base` but not the unnamed layers inside it.

Placement rules matter. `@import` must come before all other rules except `@charset` and `@layer` statements. A statement such as `@layer reset, vendor;` may appear before `@import`, which is how an imported file can be placed after a layer whose rules appear later in the file.

## 4. Layer ordering

Layers are ordered by the position where each name **first** appears, not by where its rules are written. Nested layers are grouped inside their parent. Within any layer, rules that are not in a nested sub-layer act as an implicit sub-layer that comes after the nested ones. Declarations that are not in any layer belong to an implicit final layer that comes after every explicit layer.

For normal declarations, the later layer wins. So the practical priority for normal author styles is:

```text
reset  <  vendor  <  base  <  components  <  utilities  <  unlayered
```

if those names are first declared in that order.

Because the implicit unlayered layer is last, **any unlayered normal declaration beats every layered normal declaration**, regardless of specificity. This is the single most common surprise when adopting layers: a stylesheet that puts all its own rules in layers can be overridden by any small unlayered rule elsewhere on the page, including a third-party widget's CSS.

Layer declarations inside conditional group rules only count when the condition holds, for conditions such as `@media` and `@supports` that are global to the document. Declaring a new layer name for the first time inside a media query can therefore make the layer order depend on the viewport. The safe habit is to declare the complete order in one statement at the top of the entry stylesheet.

Layers are scoped to their origin and their encapsulation context. A `components` layer in the document and a `components` layer inside a shadow root are unrelated.

The specification also applies layer order to name-defining rules such as `@keyframes` and `@font-face`: when two definitions share a name, the one in the higher-priority layer wins.

## 5. `!important` and reversed layer order

For important declarations, the layer comparison is reversed: the **earlier** layer wins, and the implicit unlayered layer, being last, has the **lowest** priority among important author declarations.

So for `!important` author styles the priority becomes:

```text
unlayered !important  <  utilities !important  <  components !important  <  ...  <  reset !important
```

The specification explains the reversal by analogy with origins: just as important user styles beat important author styles, important styles in a lower layer beat important styles in a higher layer, so that `!important` keeps its meaning of "override".

Practical consequences:

- A library can put an important declaration in its early layer and the page cannot override it with an unlayered `!important`, only with an important declaration in an even earlier layer, or from a higher origin.
- Conversely, if your own code uses `!important` inside a layer to beat a utility, an unlayered `!important` from somewhere else will not beat it, but a normal rule will never beat any `!important` of the same origin.
- Element-attached styles are compared before layers, so an important `style` attribute still beats important rules in layers.

## 6. Rolling back: `revert`, `revert-layer` and `unset`

CSS-wide keywords control what happens when you want to undo earlier styling:

| Keyword | Effect |
| --- | --- |
| `initial` | The property's initial value |
| `inherit` | The parent's computed value |
| `unset` | `inherit` for inherited properties, `initial` otherwise |
| `revert` | Roll back to the previous origin, as if no author rules existed for this property |
| `revert-layer` | Roll back to the previous cascade layer in the same origin |

`revert-layer` is the layer-aware undo. A component in the `components` layer can write `padding: revert-layer` to get whatever the `base` or `vendor` layer decided, without knowing the value. If there is no lower layer with a declaration, the rollback continues to the previous origin.

`unset` and `revert` are not interchangeable. On a heading, `font-size: unset` gives the inherited size from the parent, while `font-size: revert` restores the user-agent heading size. Section 10 shows the measured difference.

## 7. `@scope` and scope proximity

Cascade layers decide priority between groups of rules. `@scope`, defined in Level 6, limits **where** rules apply and adds a tie-breaker based on distance.

```css
@scope (.card) {
  img { border-radius: 8px; }   /* images inside .card */
  :scope { padding: 1rem; }     /* the .card element itself */
}

@scope (.article) to (figure) {
  img { border: 2px solid; }    /* images in .article, but not inside figure */
}
```

The scoping root is the upper bound and is inclusive; the optional scoping limit is the lower bound and is exclusive. The region between them is often called a donut scope.

Two cascade effects matter:

- **The scope root adds no specificity.** `@scope (#hero) { img { ... } }` gives `img` the specificity of `img`, (0, 0, 1). Compare this with `#hero img`, which is (1, 0, 1).
- **Scope proximity** is compared after specificity and before order of appearance. Between two scoped rules with equal specificity, the one whose scoping root is closer to the element wins. The specification treats unscoped rules as having infinite proximity, so a scoped rule wins over an unscoped rule only when specificity is tied.

`@scope` reached Baseline "newly available" status in March 2026 according to MDN, so for widely deployed products it still needs a fallback strategy, whereas cascade layers have been available across browsers since March 2022.

## 8. Encapsulation contexts: Shadow DOM and layers

Shadow DOM introduces encapsulation contexts. When two declarations come from different contexts, normal declarations from the outer context win, and important declarations from the inner context win. The specification's note describes the intent: inner normal styles act as defaults that the outer page can override, while inner important styles can enforce requirements.

Layers live inside a context. The layer order of the document does not affect the layer order inside a shadow tree, and a shadow tree can define its own `@layer` statement.

Custom properties and `::part()` are the designed channels for styling into a shadow tree; layers do not cross the boundary. For a design system built from Web Components, this means the page controls priority between components through the outer cascade, while each component controls its own internal layers.

## 9. Older browsers and graceful degradation

A browser that does not support `@layer` ignores the entire block, including the rules inside it, because unknown at-rules with blocks are skipped, so wrapping a whole design system in layers would leave it unstyled there. If old browsers must be supported, keep essential styles outside layers or flatten layers at build time, checking the result because flattening cannot reproduce every interaction, especially with `!important`. Since layers have been widely available since 2022, many products can treat them as baseline.

## 10. Measured results in Chrome

All checks below were run in headless Google Chrome 157.0.8103.78 on this machine. Each case is a small HTML page, and the result is the computed value read with `getComputedStyle`. Colours are written as `rgb(...)` values chosen only to identify the winning declaration, so "red-ish" and "other" in the text stand for distinct marker colours.

### 10.1 Layer beats specificity, statement order beats source order

| Case | CSS | Computed result | Winner |
| --- | --- | --- | --- |
| A | unlayered `p.a` sets red `rgb(1, 0, 0)`; `@layer low { #A.a { ... rgb(2, 0, 0) } }` | `rgb(1, 0, 0)` | unlayered, despite (0, 1, 1) versus (1, 1, 0) |
| B | `@layer second` rule first, then `@layer first, second;`, then `@layer first` rule | `rgb(0, 1, 0)` | `first`, because `second` appeared first |
| B2 | `@layer first2, second2;` first, then rules for both | colour of `second2` | later layer in the statement |

Case B is the subtle one. The statement `@layer first, second;` comes **after** the `@layer second` block, but `first` had not appeared before, while `second` had. First appearance decides, so the order is `second`, then `first`, and `first` wins. Declaring the order at the top, as in B2, avoids this.

### 10.2 Importance, nesting, inline styles and rollback

| Case | CSS | Computed result | Winner |
| --- | --- | --- | --- |
| C | `first` and `second` both set `!important`, unlayered also sets `!important` | colour of `first` | earliest layer |
| D | `@layer first` sets `!important`; unlayered `#D.d.d` sets `!important` | colour of the layered rule | layered `!important`, despite lower specificity |
| E | inside `@layer fw`, a nested `@layer theme` and a direct rule; `fw.theme` also gets an ID selector later | colour of the direct rule in `fw` | implicit sub-layer of `fw` |
| F | `@layer second { #F { ... } }`, element has `style="color: ..."` | inline colour | style attribute |
| H | `@layer second { #H { ... !important } }`, element has `style="color: ... !important"` | inline colour | important style attribute |
| G | `first` sets a colour, `second` sets `color: revert-layer` | colour of `first` | rolled back one layer |

### 10.3 Specificity functions and defaulting keywords

| Case | Result |
| --- | --- |
| `:where(#nav, .menu) a { color: red-ish }` followed by `a { color: other }` | the plain `a` rule wins: `:where()` added nothing |
| `:is(#nav, .menu) a.b` versus `#nav a.b.c` | `#nav a.b.c` wins, (1, 2, 1) over (1, 1, 1) |
| `h2` styled to 40px / 50px margin in `@layer app` | 40px / 50px |
| same layer, `h2.r { font-size: revert; margin-top: revert; }` | 24px / 19.92px, the user-agent values |
| same layer, `h2.u { font-size: unset; margin-top: unset; }` | 16px / 0px, inherited size and initial margin |
| `@layer app { h2.l { font-size: revert-layer; ... } }`, nothing set in `reset` | 24px / 19.92px, rolled back past the layers to the user agent |

### 10.4 `@scope`

| Case | Result |
| --- | --- |
| `#panel` contains `#card`; `@scope (#card) { p { red-ish } }` and `@scope (#panel) { p { other } }` | a `p` inside `#card` takes the `#card` colour: nearer scope root |
| `@scope (#panel) { .t { ... } }` versus unscoped `p.t.t` | `p.t.t` wins: specificity is compared before scope proximity |
| `@scope (#article) to (figure) { img { ... } }` | the image outside `figure` is styled, the image inside `figure` is not |

### 10.5 Shadow DOM context

Slotted light DOM elements were styled from both sides:

| Case | Result |
| --- | --- |
| outer `#h1 span.x` normal versus inner `::slotted(span.x)` normal | outer wins |
| outer `#h2 span.x` `!important` versus inner `::slotted(span.x)` `!important` | inner wins |

### 10.6 Keyframes names follow layer order

With `@layer base, theme;`, a `spin` keyframes definition in `base` and another in `theme`, and an element whose `animation-name` is `spin`, the running animation reported opacity keyframes `1` and `0.25`, which are the values from the `theme` definition.

### 10.7 Tailwind CSS v4 with legacy and third-party CSS

Tailwind CSS v4.3.5 was built with the CLI from `@import "tailwindcss";`. The generated file starts with `@layer theme, base, components, utilities;`, which matches the Tailwind documentation: Preflight is injected into the `base` layer.

The page loads, in order, a third-party `vendor.css` containing `button { padding: 20px; }`, the generated Tailwind stylesheet, and a small legacy application stylesheet containing `button { padding: 4px; }`. The button is `<button class="bg-red-500 px-8">`, and `px-8` computes to 32px when it wins.

| Setup | Computed left padding | Explanation |
| --- | --- | --- |
| Legacy `button { padding: 4px }` unlayered, vendor unlayered | 4px | unlayered legacy rule beats the layered `px-8` utility |
| Legacy `button` rule moved into `@layer components`, vendor still unlayered | 20px | vendor is unlayered and beats all layers; `px-8` loses too |
| Legacy in `components`, vendor imported with `@import url("vendor.css") layer(vendor)`, order `vendor, theme, base, components, utilities` | 32px | all three sources are layered, and `utilities` wins |

In all three setups the `bg-red-500` background applied, because no other rule set the background. The failure is property by property, which is why it often looks like "some utilities don't work".

## 11. Engineering patterns

### 11.1 A layer plan for an application

```css
/* entry stylesheet: declare the whole order once */
@layer reset, vendor, base, components, utilities, overrides;

@import url("normalize.css") layer(reset);
@import url("widget-library.css") layer(vendor);

@layer base {
  body { font-family: system-ui, sans-serif; }
}

@layer components {
  .btn { padding: 0.5rem 1rem; }
}

@layer utilities {
  .p-0 { padding: 0; }
}
```

Declare the order in one statement before anything else creates layers. Put third-party CSS into a layer with `@import ... layer(vendor)` so it cannot override your components by accident; if it must be loaded by `<link>` for performance reasons, it stays unlayered unless you control it. Keep component selectors flat, one class where possible, and reserve the `overrides` layer, or unlayered styles, for a small set of deliberate exceptions.

### 11.2 Utility frameworks

Because utilities sit in a layer, any unlayered rule beats them. When adding hand-written CSS to a Tailwind v4 project, put component classes in `@layer components` so utilities can still override them, the same layer Tailwind documents for adding component classes. The reverse problem, legacy CSS overriding utilities, is fixed by moving the legacy CSS into an earlier layer, as in section 10.7.

### 11.3 Design systems and consumers

A design system can ship its styles in named layers, for example `ds.base` and `ds.components`. Consumers declare their own order and can place their overrides after the design system without increasing specificity. If the design system wants to keep its internal structure private, it can wrap internals in anonymous layers.

### 11.4 Migration

Inventory the sources of CSS (resets, third-party libraries, base, components, utilities, overrides) and decide their priority order. Add the order statement at the top, then move sources into layers one at a time, starting with resets and third-party CSS, checking pages after each move because unlayered rules elsewhere will start winning. Finally remove specificity hacks and `!important` that only existed to win ordering battles, and document the layer plan so new code lands in the right layer.

### 11.5 Comparison of override tools

| Tool | Controls | Main cost |
| --- | --- | --- |
| Longer selectors | Specificity | Selector growth, coupling to markup |
| Source order | Last tie-breaker | Fragile bundling and load order |
| `!important` | Importance | Escalation; interacts with layers in reverse |
| `:where()` | Keeps specificity at zero | Only helps for defaults |
| Cascade layers | Priority between groups | Unlayered CSS wins over all layers; order must be planned |
| `@scope` | Where rules apply, proximity | Newer browser support |

## 12. Checklist

- The layer order is declared once, in a statement, at the top of the entry stylesheet.
- No new layer names are first introduced inside media queries.
- Third-party CSS is imported into a named layer, or its unlayered status is accepted deliberately.
- Hand-written component CSS in a utility-framework project lives in a components layer.
- Component selectors are flat; IDs are not used for styling.
- `!important` inside layers is reviewed with the reversed order in mind.
- `revert-layer` is used to undo to the previous layer instead of hard-coding values.
- Browser support policy covers cascade layers, and `@scope` has a fallback where needed.
- Shadow DOM components expose styling through custom properties and `::part()`, not through shared layer names.

## Summary

- The cascade compares origin and importance, encapsulation context, element-attached styles, layers, specificity, scope proximity and order of appearance, in that order.
- Layers are ordered by first appearance of their names; unlayered styles form an implicit final layer and beat all layered normal declarations.
- `!important` reverses layer order, so important declarations in early layers beat important unlayered declarations.
- In Chrome, an unlayered `p.a` beat a layered `#A.a`, a layered `!important` beat an unlayered `!important` with higher specificity, and on a Tailwind CSS v4 page an unlayered `button { padding: 4px }` reduced a `px-8` button to 4px until every source was placed in a layer.
- Layers, `:where()` and `@scope` each remove a different reason to inflate specificity.

## References

- W3C, [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/)
- W3C, [CSS Cascading and Inheritance Level 6](https://www.w3.org/TR/css-cascade-6/)
- W3C, [Selectors Level 4](https://www.w3.org/TR/selectors-4/)
- MDN, [@layer CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
- MDN, [:where() CSS pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:where)
- MDN, [@scope CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@scope)
- Tailwind CSS, [Preflight](https://tailwindcss.com/docs/preflight)
- Tailwind CSS, [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
