---
title: "深入 CSS 级联层：来源、重要性、特异性、@layer 排序、revert-layer、@scope 邻近度与 Shadow DOM 上下文"
tag: css
description: "逐步拆解浏览器如何决定哪条声明胜出：从 CSS 级联排序顺序讲起，依次经过来源与重要性、封装上下文、元素附带样式、级联层、特异性与出现顺序；特异性如何计算，:is()、:where() 与 :not() 如何改变它；如何用 @layer 块、@layer 语句和 @import layer() 声明级联层，为什么首次出现的位置决定层的顺序，嵌套层与匿名层如何表现，以及为什么未分层样式构成一个隐式的最终层；为什么 !important 会同时反转来源顺序和层顺序，使得第一个层中的 important 声明能胜过未分层的 important 声明；用 revert、revert-layer 与 unset 回滚；@scope 中的作用域邻近度，以及为什么作用域根不增加特异性；Shadow DOM 封装上下文如何与层相互作用；不支持级联层的旧浏览器会发生什么；在 Chrome 中对每条规则的实测结果，包括一个 Tailwind CSS v4 页面中未分层的遗留 CSS 与第三方 CSS 悄悄覆盖工具类的场景；以及迁移模式和实践清单"
date: "2026-12-12T12:33:41.000Z"
---

## 目标

任何稍具规模的样式表，迟早都会出现一条"本该生效却没生效"的规则。常见的反应是把选择器写得更长、加上 ID，或者动用 `!important`。这些办法每次都能解决眼前的问题，却让下一次冲突更难处理，因为它抬高了一场竞争的门槛，而这场竞争实际上由多个按固定顺序比较的条件决定，特异性只是其中之一。

CSS 级联与继承第 5 级引入的级联层（cascade layers），在这个顺序中加入了一个显式条件。借助它，你可以直接声明"组件样式胜过库样式，工具类胜过组件样式"，而不必反复调整选择器；它还改变了 `!important` 的含义，这一点常常让只熟悉旧规则的人感到意外。

本文内容包括：

1. 逐项讲解级联排序顺序。
2. 特异性：如何计算，以及 `:is()`、`:where()` 和 `:not()` 对它的影响。
3. 声明级联层：块、语句、`@import`、嵌套与匿名层。
4. 层的排序，包括隐式的未分层层。
5. `!important` 与层顺序的反转。
6. 回滚：`revert`、`revert-layer` 与 `unset`。
7. `@scope` 与作用域邻近度。
8. 封装上下文：Shadow DOM 与层。
9. 旧浏览器与优雅降级。
10. Chrome 中的实测结果，包括一个 Tailwind CSS v4 集成场景。
11. 工程模式、迁移方法与检查清单。

## 1. 级联排序顺序

对于每个元素的每个属性，浏览器会收集所有适用的声明并对它们排序，排在最前面的声明胜出。CSS 级联与继承第 5 级定义了这些条件（按优先级从高到低），第 6 级又插入了作用域邻近度。合并之后，顺序如下：

| 步骤 | 条件 | 谁胜出 |
| --- | --- | --- |
| 1 | 来源与重要性 | 见下方来源列表 |
| 2 | 封装上下文 | 普通声明：外层上下文。important 声明：内层上下文 |
| 3 | 元素附带样式 | 同一来源、同一重要性下，`style` 属性胜过基于选择器的规则 |
| 4 | 级联层 | 普通声明：较后的层。important 声明：较前的层。未分层样式构成隐式的最终层 |
| 5 | 特异性 | 特异性更高的选择器 |
| 6 | 作用域邻近度（第 6 级） | 作用域根离元素更近的那条有作用域的规则 |
| 7 | 出现顺序 | 文档顺序中最后出现的声明 |

关键在于，只有前一步打平时才会比较下一步。两条位于不同层的声明之间，特异性永远不起作用；两条特异性不同的声明之间，源码顺序永远不起作用。

来源与重要性的顺序，从高到低为：

1. 过渡（transition）声明
2. important 的用户代理声明
3. important 的用户声明
4. important 的作者声明
5. 动画（animation）声明
6. 普通的作者声明
7. 普通的用户声明
8. 普通的用户代理声明

由此可以得出两个结论。第一，作者的 `!important` 能胜过用户代理样式和普通作者样式，但会输给 important 的用户样式和过渡。第二，普通声明中作者胜过用户，而 important 声明中用户胜过作者。正是这种反转让用户样式表能够强制执行更大字号之类的无障碍偏好；第 5 节会看到，层也有同样的反转。

大多数应用代码完全位于普通作者来源中，因此日常冲突实际由元素附带样式、层、特异性和出现顺序这几步决定。

## 2. 特异性

特异性是一个三元组 (A, B, C)，从左到右依次比较：

- **A**：ID 选择器。
- **B**：类选择器、属性选择器和伪类。
- **C**：类型选择器和伪元素。

通配选择器、组合器和选择器中不参与计算的部分都不增加特异性。行内 `style` 属性根本不计入特异性，它在更早的元素附带样式一步中处理。

```css
#nav .item a:hover      /* (1, 2, 1) */
.card[data-open] > p    /* (0, 2, 1) */
ul li::marker           /* (0, 0, 3) */
```

选择器第 4 级加入了一些会改变计数方式的函数式伪类：

- `:is()` 和 `:not()` 取其参数中特异性最高者的特异性。
- `:where()` 的特异性恒为零，其内部的所有内容也一样。
- `:has()` 与 `:is()` 一样，取其参数中特异性最高者的特异性。

这使 `:where()` 成为编写"容易被覆盖的默认值"的标准工具。像 `:where(ul, ol) { padding-inline-start: 0; }` 这样的重置规则能匹配列表，但只要一个类型选择器就能覆盖它。

陷阱在于特异性作用于整个选择器。为了"保险"而加上一个外层 ID，会让这条规则中每个声明的 A 都变大，下一次覆盖就必须达到或超过它。年复一年，样式表中的选择器会越来越长，最后 `!important` 成了唯一的出路。级联层则在另一个步骤上解决问题，也就是在比较特异性之前。

## 3. 声明级联层

级联层是同一来源、同一封装上下文内的一组命名声明。把规则放进层有三种方式。

**块形式**，规则直接写在里面：

```css
@layer reset {
  :where(ul, ol) { padding: 0; list-style: none; }
}
```

**语句形式**，只声明名称而不附带规则，提前固定顺序：

```css
@layer reset, vendor, base, components, utilities;
```

**导入形式**，把整个被导入的样式表放进一个层：

```css
@import url("vendor-widget.css") layer(vendor);
@import url("legacy.css") layer;
```

单独的 `layer` 关键字会创建一个匿名层。重复使用同一个名称，是把规则追加到同一个层中；它不会创建新层，也不会改变该层的位置。

层可以嵌套。嵌套层用点号书写，`framework.theme` 与顶层的 `theme` 是两个不同的层：

```css
@layer framework {
  @layer theme { /* framework.theme */ }
}
@layer framework.theme { /* 与上面是同一个层 */ }
@layer theme { /* 另一个顶层的层 */ }
```

**匿名层**由 `@layer { ... }` 或 `@import ... layer;` 创建。每个匿名层都是唯一的，之后无法被引用，因此外部无法再向其中添加规则。规范指出，库可以利用这一点隐藏内部子层：把内部文件包在未命名的层里，再把外层导入到名为 `base` 的层中，使用者可以定位 `base`，却无法触及其中的未命名层。

位置规则也很重要。`@import` 必须位于除 `@charset` 和 `@layer` 语句之外的所有其他规则之前。像 `@layer reset, vendor;` 这样的语句可以出现在 `@import` 之前，这样就能把导入的文件排在某些规则稍后才出现的层之后。

## 4. 层的排序

层的顺序由每个名称**首次**出现的位置决定，而不是由规则写在哪里决定。嵌套层归入其父层之内。在任何一层中，不属于嵌套子层的规则会构成一个隐式子层，排在嵌套子层之后。不属于任何层的声明属于一个隐式的最终层，排在所有显式层之后。

对普通声明而言，较后的层胜出。因此，如果这些名称按以下顺序首次声明，普通作者样式的实际优先级为：

```text
reset  <  vendor  <  base  <  components  <  utilities  <  未分层
```

由于隐式的未分层层排在最后，**任何未分层的普通声明都能胜过所有分层的普通声明**，与特异性无关。这是采用级联层时最常见的意外：一个把自己所有规则都放进层里的样式表，可能被页面上任何一处小小的未分层规则覆盖，包括第三方组件的 CSS。

条件组规则中的层声明，只有在条件成立时才计入顺序，这适用于 `@media` 和 `@supports` 这类对整个文档生效的条件。因此，如果某个新层名第一次出现在媒体查询中，层顺序就可能取决于视口。稳妥的做法是在入口样式表顶部用一条语句声明完整的顺序。

层的作用范围限于其来源和封装上下文。文档中的 `components` 层与某个 shadow root 内的 `components` 层互不相干。

规范还把层顺序应用于 `@keyframes` 和 `@font-face` 这类定义名称的规则：当两个定义同名时，位于优先级更高的层中的那个胜出。

## 5. `!important` 与反转的层顺序

对 important 声明来说，层的比较是反转的：**较早**的层胜出，而隐式的未分层层因为排在最后，在 important 作者声明中优先级**最低**。

因此，对 `!important` 作者样式而言，优先级变为：

```text
未分层 !important  <  utilities !important  <  components !important  <  ...  <  reset !important
```

规范用与来源的类比来解释这种反转：正如 important 的用户样式胜过 important 的作者样式，较低层中的 important 样式也胜过较高层中的 important 样式，这样 `!important` 才能保持"覆盖"的含义。

实际影响如下：

- 库可以在它较早的层中放置 important 声明，页面无法用未分层的 `!important` 覆盖它，只能借助更早层中的 important 声明，或者更高的来源。
- 反过来，如果你自己的代码在某个层中用 `!important` 去压过工具类，其他地方未分层的 `!important` 也压不过它；但普通规则永远胜不过同一来源的任何 `!important`。
- 元素附带样式在层之前比较，因此 important 的 `style` 属性仍然胜过层中的 important 规则。

## 6. 回滚：`revert`、`revert-layer` 与 `unset`

当你想撤销先前的样式时，CSS 全局关键字决定会发生什么：

| 关键字 | 效果 |
| --- | --- |
| `initial` | 属性的初始值 |
| `inherit` | 父元素的计算值 |
| `unset` | 继承属性取 `inherit`，否则取 `initial` |
| `revert` | 回滚到上一个来源，如同该属性不存在任何作者规则 |
| `revert-layer` | 回滚到同一来源中的上一个级联层 |

`revert-layer` 是面向层的撤销手段。`components` 层中的组件可以写 `padding: revert-layer`，从而采用 `base` 或 `vendor` 层所决定的值，而不需要知道具体数值。如果更低的层中没有该属性的声明，回滚会继续到上一个来源。

`unset` 和 `revert` 不能互换。对标题而言，`font-size: unset` 得到从父元素继承的字号，而 `font-size: revert` 恢复用户代理的标题字号。第 10 节给出了实测差异。

## 7. `@scope` 与作用域邻近度

级联层决定规则组之间的优先级。第 6 级定义的 `@scope` 则限定规则**在哪里**生效，并加入一个基于距离的决胜条件。

```css
@scope (.card) {
  img { border-radius: 8px; }   /* .card 内部的图片 */
  :scope { padding: 1rem; }     /* .card 元素本身 */
}

@scope (.article) to (figure) {
  img { border: 2px solid; }    /* .article 中的图片，但不包括 figure 内部的 */
}
```

作用域根是上边界，包含自身；可选的作用域限制是下边界，不包含自身。两者之间的区域常被称为"甜甜圈作用域"。

有两个级联效应值得注意：

- **作用域根不增加特异性。** `@scope (#hero) { img { ... } }` 中 `img` 的特异性就是 `img` 本身的 (0, 0, 1)。相比之下，`#hero img` 是 (1, 0, 1)。
- **作用域邻近度**在特异性之后、出现顺序之前比较。在两条特异性相同的有作用域规则之间，作用域根离元素更近的那条胜出。规范把无作用域的规则视为邻近度为无穷大，因此只有在特异性打平时，有作用域的规则才会胜过无作用域的规则。

根据 MDN，`@scope` 在 2026 年 3 月达到 Baseline"新近可用"状态，因此对部署范围很广的产品来说仍需要降级方案；而级联层自 2022 年 3 月起就已在各大浏览器中可用。

## 8. 封装上下文：Shadow DOM 与层

Shadow DOM 引入了封装上下文。当两条声明来自不同上下文时，外层上下文的普通声明胜出，内层上下文的 important 声明胜出。规范的注释说明了其意图：内层的普通样式充当默认值，外部页面可以覆盖；而内层的 important 样式可以强制执行某些要求。

层存在于上下文之内。文档的层顺序不影响 shadow tree 内部的层顺序，shadow tree 也可以定义自己的 `@layer` 语句。

自定义属性和 `::part()` 是向 shadow tree 内部施加样式的既定通道；层不会跨越这道边界。对基于 Web Components 构建的设计系统而言，这意味着页面通过外层级联控制组件之间的优先级，而每个组件控制自己内部的层。

## 9. 旧浏览器与优雅降级

不支持 `@layer` 的浏览器会忽略整个块，包括其中的规则，因为带块的未知 at 规则会被跳过。因此，如果把整个设计系统包进层里，在这类浏览器中它将完全没有样式。如果必须支持旧浏览器，可以把关键样式保留在层外，或者在构建时把层展开；展开后要检查结果，因为展开无法还原层的所有交互，尤其是涉及 `!important` 时。由于级联层自 2022 年起已广泛可用，许多产品现在可以把它当作基础能力。

## 10. Chrome 中的实测结果

以下所有检查都在本机的无头模式 Google Chrome 157.0.8103.78 中运行。每个场景都是一个小型 HTML 页面，结果是通过 `getComputedStyle` 读取的计算值。颜色写成 `rgb(...)` 值，仅用于标识哪条声明胜出，因此正文中的"偏红"和"另一种颜色"分别代表不同的标记颜色。

### 10.1 层胜过特异性，语句顺序胜过源码顺序

| 场景 | CSS | 计算结果 | 胜出者 |
| --- | --- | --- | --- |
| A | 未分层的 `p.a` 设为 `rgb(1, 0, 0)`；`@layer low { #A.a { ... rgb(2, 0, 0) } }` | `rgb(1, 0, 0)` | 未分层规则，尽管特异性是 (0, 1, 1) 对 (1, 1, 0) |
| B | 先写 `@layer second` 规则，然后 `@layer first, second;`，再写 `@layer first` 规则 | `rgb(0, 1, 0)` | `first`，因为 `second` 先出现 |
| B2 | 先写 `@layer first2, second2;`，再写两者的规则 | `second2` 的颜色 | 语句中较后的层 |

场景 B 比较微妙。语句 `@layer first, second;` 出现在 `@layer second` 块**之后**，但 `first` 此前从未出现过，而 `second` 已经出现过。首次出现决定顺序，所以顺序是先 `second` 后 `first`，`first` 胜出。像 B2 那样在顶部声明顺序就能避免这种情况。

### 10.2 重要性、嵌套、行内样式与回滚

| 场景 | CSS | 计算结果 | 胜出者 |
| --- | --- | --- | --- |
| C | `first` 和 `second` 都设置 `!important`，未分层规则也设置 `!important` | `first` 的颜色 | 最早的层 |
| D | `@layer first` 设置 `!important`；未分层的 `#D.d.d` 设置 `!important` | 分层规则的颜色 | 分层的 `!important`，尽管特异性更低 |
| E | 在 `@layer fw` 内有嵌套的 `@layer theme` 和一条直接规则；之后 `fw.theme` 又加上了 ID 选择器 | `fw` 中直接规则的颜色 | `fw` 的隐式子层 |
| F | `@layer second { #F { ... } }`，元素带有 `style="color: ..."` | 行内颜色 | style 属性 |
| H | `@layer second { #H { ... !important } }`，元素带有 `style="color: ... !important"` | 行内颜色 | important 的 style 属性 |
| G | `first` 设置颜色，`second` 设置 `color: revert-layer` | `first` 的颜色 | 回滚了一层 |

### 10.3 特异性函数与默认值关键字

| 场景 | 结果 |
| --- | --- |
| `:where(#nav, .menu) a { color: 偏红 }`，其后是 `a { color: 另一种颜色 }` | 普通的 `a` 规则胜出：`:where()` 没有增加任何特异性 |
| `:is(#nav, .menu) a.b` 对 `#nav a.b.c` | `#nav a.b.c` 胜出，(1, 2, 1) 对 (1, 1, 1) |
| 在 `@layer app` 中把 `h2` 设为 40px 字号 / 50px 外边距 | 40px / 50px |
| 同一层中 `h2.r { font-size: revert; margin-top: revert; }` | 24px / 19.92px，即用户代理的值 |
| 同一层中 `h2.u { font-size: unset; margin-top: unset; }` | 16px / 0px，继承的字号与初始外边距 |
| `@layer app { h2.l { font-size: revert-layer; ... } }`，`reset` 中没有任何设置 | 24px / 19.92px，越过各层回滚到用户代理 |

### 10.4 `@scope`

| 场景 | 结果 |
| --- | --- |
| `#panel` 包含 `#card`；`@scope (#card) { p { 偏红 } }` 与 `@scope (#panel) { p { 另一种颜色 } }` | `#card` 内的 `p` 采用 `#card` 的颜色：作用域根更近 |
| `@scope (#panel) { .t { ... } }` 对无作用域的 `p.t.t` | `p.t.t` 胜出：特异性先于作用域邻近度比较 |
| `@scope (#article) to (figure) { img { ... } }` | `figure` 之外的图片被加上样式，`figure` 之内的图片没有 |

### 10.5 Shadow DOM 上下文

被分配到插槽的 light DOM 元素同时受到两侧样式的作用：

| 场景 | 结果 |
| --- | --- |
| 外部普通的 `#h1 span.x` 对内部普通的 `::slotted(span.x)` | 外部胜出 |
| 外部 `!important` 的 `#h2 span.x` 对内部 `!important` 的 `::slotted(span.x)` | 内部胜出 |

### 10.6 关键帧名称遵循层顺序

在 `@layer base, theme;` 之下，`base` 和 `theme` 中各有一个名为 `spin` 的关键帧定义，某元素的 `animation-name` 为 `spin`。正在运行的动画报告的不透明度关键帧为 `1` 和 `0.25`，这正是 `theme` 中定义的值。

### 10.7 Tailwind CSS v4 与遗留 CSS、第三方 CSS

使用 CLI 从 `@import "tailwindcss";` 构建了 Tailwind CSS v4.3.5。生成的文件以 `@layer theme, base, components, utilities;` 开头，与 Tailwind 文档一致：Preflight 被注入到 `base` 层。

页面按顺序加载：包含 `button { padding: 20px; }` 的第三方 `vendor.css`、生成的 Tailwind 样式表，以及包含 `button { padding: 4px; }` 的一小段遗留应用样式。按钮为 `<button class="bg-red-500 px-8">`，当 `px-8` 胜出时计算结果为 32px。

| 设置 | 计算得到的左内边距 | 解释 |
| --- | --- | --- |
| 遗留的 `button { padding: 4px }` 未分层，第三方也未分层 | 4px | 未分层的遗留规则胜过分层的 `px-8` 工具类 |
| 遗留的 `button` 规则移入 `@layer components`，第三方仍未分层 | 20px | 第三方未分层，胜过所有层；`px-8` 同样落败 |
| 遗留规则在 `components` 中，第三方通过 `@import url("vendor.css") layer(vendor)` 导入，顺序为 `vendor, theme, base, components, utilities` | 32px | 三个来源都已分层，`utilities` 胜出 |

在三种设置中，`bg-red-500` 背景都生效了，因为没有其他规则设置背景。这种失效是逐个属性发生的，所以看上去常常像是"有些工具类不起作用"。

## 11. 工程模式

### 11.1 应用的分层规划

```css
/* 入口样式表：一次性声明完整顺序 */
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

由上述规则可以得出：在其他任何东西创建层之前，用一条语句声明顺序。用 `@import ... layer(vendor)` 把第三方 CSS 放进层里，避免它意外覆盖你的组件；如果出于性能原因必须用 `<link>` 加载，那么除非你能控制它，否则它会保持未分层状态。组件选择器尽量保持扁平，能用一个类就用一个类；把 `overrides` 层或未分层样式留给少量有意为之的例外。

### 11.2 工具类框架

由于工具类位于一个层中，任何未分层规则都能胜过它们。在 Tailwind v4 项目中添加手写 CSS 时，把组件类放进 `@layer components`，这样工具类仍然可以覆盖它们，这也是 Tailwind 文档中推荐的自定义样式写法。反过来，遗留 CSS 覆盖工具类的问题，可以通过把遗留 CSS 移入更早的层来解决，如 10.7 节所示。

### 11.3 设计系统与使用者

设计系统可以用命名层发布样式，例如 `ds.base` 和 `ds.components`。使用者声明自己的顺序，就能把覆盖样式排在设计系统之后，而无需提高特异性。如果设计系统希望内部结构保持私有，可以用匿名层包裹内部实现。

### 11.4 迁移

先盘点 CSS 的各个来源（重置、第三方库、基础样式、组件、工具类、覆盖样式），并确定它们之间的优先级顺序。在顶部加入顺序语句，然后逐个把来源移入层中，从重置和第三方 CSS 开始；每移动一次都要检查页面，因为其他地方未分层的规则会开始胜出。最后移除那些只为赢得顺序之争而存在的特异性技巧和 `!important`，并把分层规划写成文档，让新代码落入正确的层。

### 11.5 覆盖手段对比

| 手段 | 控制对象 | 主要代价 |
| --- | --- | --- |
| 更长的选择器 | 特异性 | 选择器不断增长，与标记结构耦合 |
| 源码顺序 | 最后的决胜条件 | 打包和加载顺序脆弱 |
| `!important` | 重要性 | 不断升级；与层的交互是反转的 |
| `:where()` | 让特异性保持为零 | 只对默认值有帮助 |
| 级联层 | 规则组之间的优先级 | 未分层 CSS 胜过所有层；顺序需要规划 |
| `@scope` | 规则生效的位置、邻近度 | 浏览器支持较新 |

## 12. 检查清单

- 层顺序在入口样式表顶部用一条语句一次性声明。
- 没有新的层名首次出现在媒体查询中。
- 第三方 CSS 被导入到命名层中，或者有意接受其未分层状态。
- 工具类框架项目中的手写组件 CSS 位于组件层中。
- 组件选择器保持扁平；不使用 ID 来写样式。
- 审查层内的 `!important` 时考虑了反转的顺序。
- 使用 `revert-layer` 回滚到上一层，而不是硬编码数值。
- 浏览器支持策略覆盖级联层，并在需要时为 `@scope` 准备降级方案。
- Shadow DOM 组件通过自定义属性和 `::part()` 暴露样式接口，而不是依赖共享的层名。

## 总结

- 级联依次比较来源与重要性、封装上下文、元素附带样式、层、特异性、作用域邻近度和出现顺序。
- 层按名称首次出现的位置排序；未分层样式构成隐式的最终层，胜过所有分层的普通声明。
- `!important` 会反转层顺序，因此较早层中的 important 声明能胜过未分层的 important 声明。
- 在 Chrome 中，未分层的 `p.a` 胜过了分层的 `#A.a`，分层的 `!important` 胜过了特异性更高的未分层 `!important`；在 Tailwind CSS v4 页面上，未分层的 `button { padding: 4px }` 把 `px-8` 按钮的内边距变成了 4px，直到所有来源都被放进层中才恢复。
- 级联层、`:where()` 和 `@scope` 各自消除了一种抬高特异性的理由。

## 参考资料

- W3C，[CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/)
- W3C，[CSS Cascading and Inheritance Level 6](https://www.w3.org/TR/css-cascade-6/)
- W3C，[Selectors Level 4](https://www.w3.org/TR/selectors-4/)
- MDN，[@layer CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
- MDN，[:where() CSS pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:where)
- MDN，[@scope CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@scope)
- Tailwind CSS，[Preflight](https://tailwindcss.com/docs/preflight)
- Tailwind CSS，[Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles)
