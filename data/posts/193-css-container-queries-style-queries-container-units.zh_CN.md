---
title: "深入 CSS 容器查询：尺寸包含、container-type 与 container-name、@container 条件、基于自定义属性的样式查询、容器单位、滚动状态查询与组件布局"
tag: css
description: "容器查询如何让组件根据自身所在空间而非视口来调整样式：为什么媒体查询无法表达组件级的响应式；尺寸查询为什么需要包含，inline-size 包含如何影响固有尺寸，以及它阻止了怎样的布局循环；container-type 的 normal、inline-size、size 与 scroll-state 取值，容器名称与 container 简写；浏览器如何从元素的扁平树祖先中选择查询容器，包括伪元素与 Shadow DOM；@container 的语法，包括尺寸特性、范围语法、and、or、not、逗号分隔的条件与嵌套；基于自定义属性的样式查询，普通语法与范围语法的区别，@property 注册与布尔特性；容器查询长度单位 cqw、cqh、cqi、cqb、cqmin 与 cqmax，它们在没有容器时回退到小视口尺寸，以及带保护条件的回退写法；用于 stuck、snapped 与 scrollable 的滚动状态查询；由容器变化触发的过渡；媒体查询、ResizeObserver 与单独使用容器单位等替代方案；在无头 Chrome 中对包含的副作用、容器选择、样式查询、单位、滚动状态、过渡，以及同一页面中放入三个槽位的卡片组件所做的实测；结合 Tailwind CSS 容器变体的工程模式与一份实践清单"
date: "2026-12-18T12:31:15.000Z"
---

## 目标

一个卡片组件很少只出现在一个地方。同一张卡片可能出现在较宽的主栏、较窄的侧边栏，以及三列网格中，而且都在同一个页面、同一个视口宽度下。媒体查询只能询问视口有多宽，因此用媒体查询设置样式的卡片在这三个位置看起来是一样的，除非页面为每个位置手动添加修饰类。

容器查询把问题从视口转移到了祖先元素上。组件可以声明"当我所在的空间至少有 480px 宽时，把图片放到文字旁边"，而答案取决于组件被放在了哪里。后来的扩展让查询还可以查看祖先的自定义属性（样式查询）以及与滚动相关的状态（滚动状态查询），容器查询长度单位则让尺寸可以与容器成比例。

这套机制用起来简单，但有一些容易出错的规则：

- 元素不能查询自身的尺寸，只能查询祖先的尺寸；
- 把元素变成尺寸容器会改变它的尺寸计算方式，在某些布局中可能让它塌缩为零宽度；
- 回答查询的容器不一定是最近的那个容器；
- 查询中的相对单位相对于容器解析，而不是相对于根元素；
- 当前浏览器中的样式查询只能查看自定义属性。

本文解释这些规则，说明如何在组件中使用它们，并报告无头 Chrome 对每条规则的实际表现。相关背景可参考之前的文章 [CSS 级联层](/blog/187-css-cascade-layers-specificity-scope/zh_CN)、[CSS Grid](/blog/3-css-grid-layout/zh_CN) 与 [浏览器渲染流水线](/blog/134-browser-rendering-pipeline/zh_CN)。

本文内容：

1. 问题：视口查询与容器查询。
2. 包含：尺寸查询为什么需要它。
3. 创建与命名查询容器。
4. 选择查询容器。
5. @container 规则与尺寸特性。
6. 样式查询。
7. 容器查询长度单位。
8. 滚动状态查询。
9. 变化、过渡与动画。
10. 替代方案与权衡。
11. Chrome 中的实测结果。
12. 工程模式。
13. 实践清单。

## 1. 问题：视口查询与容器查询

媒体查询针对用户代理或设备进行求值：视口尺寸、偏好的配色方案、指针类型。当整个页面布局发生变化时，例如在小屏幕上侧边栏移到内容下方，它是合适的工具。

当组件的布局应当取决于分配给该组件的空间时，媒体查询就不合适了。设想一个视口为 1200px 的页面：主栏可能宽 800px，侧边栏宽 300px，每个网格单元宽 260px。(min-width: 900px) 这样的媒体查询对它们都为真，因此无法区分它们。传统的解决办法有：

- 使用 card--wide、card--compact 之类的修饰类，页面必须手动添加它们，并与布局保持同步；
- 为每个位置复制一份组件样式；
- 用 JavaScript 通过 ResizeObserver 测量元素并切换类名。

容器查询用声明式规则取代了这些做法。组件的包裹元素被声明为容器，组件的样式则以该容器的尺寸为条件。这样，无论组件被用在哪里，它都自带响应式行为。

## 2. 包含：尺寸查询为什么需要它

通常，盒子的尺寸与其后代的样式在两个方向上相互依赖。容器的宽度可能取决于其内容（收缩适应尺寸计算），而后代的样式可能取决于容器的宽度。如果后代能根据容器宽度改变样式，而这种样式变化又改变了容器宽度，布局就可能无限循环。

CSS 的解决方式是要求尺寸查询容器在被查询的轴上的尺寸不依赖于其内容。声明 container-type: inline-size 会对元素应用样式包含和 inline-size 包含，并建立独立的格式化上下文。inline-size 包含意味着盒子在行内轴上的固有尺寸会按照元素没有内容来计算。声明 container-type: size 会在两个轴上应用尺寸包含，因此块轴上的固有尺寸同样会按照没有内容来计算。

实际后果是，尺寸容器必须从外部获得尺寸：来自确定的宽度、在网格或块布局中的拉伸，或者由 flex 布局分配的空间。如果容器由内容决定尺寸，包含会去掉内容的贡献，容器就可能塌缩。第 11 节对 inline-block、flex 和网格布局测量了这一点。

样式查询和滚动状态查询不需要尺寸包含。默认情况下每个元素都是样式查询容器，滚动状态容器也不应用包含。

## 3. 创建与命名查询容器

container-type 属性决定元素能回答哪类查询：

| 取值 | 可回答的查询 | 副作用 |
| --- | --- | --- |
| normal（初始值） | 样式查询与仅名称查询 | 无 |
| inline-size | 行内轴上的尺寸查询，以及样式查询与仅名称查询 | 样式包含与 inline-size 包含，独立格式化上下文 |
| size | 两个轴上的尺寸查询，以及样式查询与仅名称查询 | 样式包含与尺寸包含，独立格式化上下文 |
| scroll-state | 滚动状态查询，以及样式查询与仅名称查询 | 无包含 |

没有 block-size 取值，因为目前无法只在块轴上做单轴尺寸包含。要查询 height 或 block-size，容器必须使用 size，而这也会包含块轴，因此需要从外部获得确定的高度。

container-name 为一个容器指定一个或多个名称，名称是区分大小写的自定义标识符。container 简写设置名称，并可在斜杠后设置类型：

```css
.card-shell { container: card / inline-size; }
.page { container-type: size; container-name: page; }
.panel { container-name: panel wide; }
```

实践中有两个细节需要注意。第一，省略类型时，简写会把 container-type 重置为 normal，因此对原本是 inline-size 容器的元素写 container: other，会让它重新变成只能用于样式查询的容器。第二，仅有名称不会让元素成为尺寸容器；名称用于筛选选中哪个容器，类型决定能查询什么。

## 4. 选择查询容器

对于每个元素和每个容器条件，浏览器从该元素的祖先查询容器中选择一个查询容器。选择基于扁平树，因此会跨越 shadow 边界：被插槽分配的元素可以查询 shadow 树内部的容器，shadow 树内部的组件也可以查询 light DOM 中的容器。

规则如下：

- 被选中的容器必须能回答条件中的每一个特性。尺寸特性需要支持相应轴的尺寸容器；滚动状态特性需要滚动状态容器。
- 没有名称时，选择最近的符合条件的祖先容器。
- 有名称时，选择最近的、拥有该名称且符合条件的祖先容器，跳过名称不同或没有名称的更近容器。
- 如果不存在符合条件的容器，查询结果为 unknown，其中的样式不会生效。
- 元素不是自身的祖先，因此元素不能查询自身的尺寸或样式。

伪元素同样遵循扁平树。如果 ::before、::after、::marker 与 ::backdrop 的源元素是容器，它们可以查询该源元素；::slotted() 选择器可以查询 shadow 树内部的容器，包括 slot 本身。

## 5. @container 规则与尺寸特性

@container 规则是条件组规则。它的前导部分是以逗号分隔的容器条件列表，每个条件由可选的名称和可选的查询组成：

```css
@container <container-condition># { ... }

@container card (inline-size > 30em) { ... }
@container (width < 280px) { ... }
@container sidebar { ... }               /* name-only */
```

尺寸特性包括 width、height、inline-size、block-size、aspect-ratio 与 orientation。它们查询容器的内容盒。条件使用与媒体查询相同的比较和范围语法，包括双侧形式：

```css
@container (300px < width <= 480px) { ... }
@container (orientation: landscape) { ... }
@container (aspect-ratio > 1) { ... }
```

查询可以像 @supports 一样用 and、or 与 not 组合。逗号分隔的列表是一种"或"，其中每个条件各自选择自己的容器：

```css
@container card (inline-size > 30em), style(--large: true) { ... }
```

如果名为 card 的祖先宽于 30em，或者最近的样式容器具有 --large: true，样式就会生效。当两个条件可能指向不同容器而又要求同时满足时，需要嵌套查询：

```css
@container card (inline-size > 30em) {
  @container style(--large: true) { ... }
}
```

尺寸查询中的相对单位和自定义属性，按照查询容器的计算值求值。因此，在字号为 16px 的容器中，(width > 40em) 表示 640px；而在字号为 24px 的容器中，它表示 960px。这与媒体查询不同，媒体查询中的 em 相对于初始字号。

对于可能在竖排书写模式下使用的组件，优先使用 inline-size 与 block-size，而不是 width 与 height。在 vertical-rl 中，行内轴是竖直方向，因此 inline-size 指的是容器的高度。

块轴上的尺寸特性需要 container-type: size 的容器。如果向最近的 inline-size 容器询问它的高度，它在该轴上不符合条件，查询会继续向上寻找尺寸容器。

## 6. 样式查询

样式查询询问祖先的计算样式。条件用 style() 函数书写：

```css
.theme-wrapper { --theme: dark; }

@container style(--theme: dark) {
  .card { background: #111; color: #eee; }
}
```

规范允许对任意属性使用样式特性，但 MDN 指出，目前浏览器支持的样式特性只有自定义属性，可以带值也可以不带值。实践中，样式查询是一种通过自定义属性把配置沿树向下传递，并让后代对此作出反应的方式。

样式查询有三种形式：

- 普通语法 style(--theme: dark)：当计算值与给定值匹配时为真。
- 布尔语法 style(--flag)：当计算值不同于该属性的初始值时为真。对于未注册的自定义属性，初始值是保证无效值，因此只要设置了任何值就为真。
- 范围语法 style(--cols > 2) 或 style(0 < --n < 10)：两侧分别被解析，解析为数字、百分比、长度、角度、时间、频率或分辨率，然后进行数值比较。

对于未注册的自定义属性，普通语法与范围语法的行为不同。未注册自定义属性的计算值是它书写时的记号序列，因此当 --n: calc(6/2) 时，普通查询 style(--n: 3) 因为记号不同而为假，而范围查询 style(--n = 3) 会计算表达式，结果为真。

用 @property 注册自定义属性会赋予它类型，因此等价的值会比较为相等。注册为 <color> 的属性会让 #ff0000 与 red 匹配；未注册的属性比较的是记号，因此两者不匹配。

带名称的样式查询，例如 @container theme style(--theme: dark)，会选择最近的、具有该名称的祖先容器。由于每个元素都是样式容器，名称是跳过重新定义了该自定义属性的中间祖先的唯一方式。

为避免循环，样式查询所应用的样式不应改变容器上被查询的属性。

## 7. 容器查询长度单位

容器查询长度单位把长度表示为查询容器的百分比：

| 单位 | 相对于 |
| --- | --- |
| cqw | 查询容器宽度的 1% |
| cqh | 查询容器高度的 1% |
| cqi | 查询容器行内尺寸的 1% |
| cqb | 查询容器块尺寸的 1% |
| cqmin | cqi 与 cqb 中较小的一个 |
| cqmax | cqi 与 cqb 中较大的一个 |

每个单位都像在相应轴上的容器尺寸查询一样求值。每个轴的容器是最近的、在该轴上接受尺寸查询的祖先容器。cqw 与 cqi 需要 inline-size 或 size 容器；cqh 与 cqb 需要 size 容器。如果不存在符合条件的容器，该单位回退到该轴上的小视口尺寸。

由此可得：

- 在容器元素自身上使用的容器单位并不指向该元素，而是指向祖先容器；如果没有祖先容器，则指向视口。
- 同一元素上的 cqi 与 cqb 可能指向不同的容器。
- 子元素继承的是计算值，而不是容器相对的表达式。

常见用法是组件内部的流式字号：

```css
.card h3 { font-size: clamp(1rem, 0.8rem + 1.5cqi, 1.6rem); }
```

由于回退到视口是静默发生的，规范建议用一个只有在存在符合条件的容器时才匹配的容器查询来保护容器相对的值，并在其外部定义回退值：

```css
h2 { font-size: 1.2em; }
@container (inline-size >= 0px) {
  h2 { font-size: calc(1.2em + 1cqi); }
}
```

## 8. 滚动状态查询

滚动状态查询询问依赖于滚动的状态。容器必须设置 container-type: scroll-state。规范定义了三个特性：

- stuck：sticky 定位的容器当前是否为了停留在某个边缘内而发生了位移，例如 stuck: top。
- snapped：吸附目标是否沿某个轴吸附到了它的滚动吸附容器上，例如 snapped: x。
- scrollable：滚动容器在某个方向上是否有可以通过滚动到达的溢出内容，例如 scrollable: bottom。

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

滚动状态可能导致布局循环，因为由状态引起的样式变化可能反过来改变状态。规范通过在事件循环的特定时点对滚动状态做快照，并在下一次更新之前一直使用该快照，来避免这种循环。

这些查询可以取代在标题吸顶或幻灯片吸附时添加 is-stuck、is-active 之类类名的滚动监听器。

## 9. 变化、过渡与动画

当容器查询从假变为真或从真变为假时，这一变化属于样式变化事件，即使它是由另一个元素上的动画或过渡引起的。因此，当查询开始或停止匹配时，容器内部属性上的过渡会启动，就像切换了类名一样。由容器查询长度单位引起的计算值变化同样属于样式变化事件。

这意味着由容器驱动的布局变化可以用普通的 CSS 过渡来实现动画，而不需要 JavaScript。

## 10. 替代方案与权衡

| 方案 | 响应对象 | 代价 |
| --- | --- | --- |
| 媒体查询 | 视口或设备 | 无法区分同一组件在一个页面中的不同位置 |
| 修饰类 | 页面作者所决定的任何条件 | 需要手动维护，必须与布局保持同步 |
| ResizeObserver 加类名 | 元素尺寸 | 需要 JavaScript，在布局之后运行，可能引起额外的样式与布局计算 |
| 容器尺寸查询 | 祖先容器的尺寸 | 需要包含；容器必须从外部获得尺寸 |
| 容器单位 | 祖先容器的尺寸，连续变化 | 没有容器时会静默回退到视口 |
| 样式查询 | 祖先的自定义属性 | 目前浏览器中仅限于自定义属性 |

媒体查询仍然适合页面级布局，容器查询适合组件级布局。两者经常结合使用：媒体查询安排页面区域，每个区域再成为其中组件的容器。

当反应不是样式变化时，ResizeObserver 仍然有用，例如图表需要按新尺寸重新绘制时。

## 11. Chrome 中的实测结果

以下所有检查都在本机的无头 Google Chrome 157.0.8103.78 中运行，视口为 1200x800。结果是通过 getComputedStyle 读取的计算值，或通过 getBoundingClientRect 读取的元素尺寸。rgb(12, 0, 0) 之类的标记颜色仅用于识别是哪条规则生效。

### 11.1 包含改变固有尺寸

一个包含一行 nowrap 文本 "A fairly long piece of text content here" 的盒子被放在不同的布局中。

| 布局 | 未设置 container-type | 设置 container-type |
| --- | --- | --- |
| display: inline-block，inline-size | 宽 266.83px | 宽 0px |
| display: inline-block，size | 宽 266.83px | 宽 0px，高 0px |
| 600px 的 repeat(3, 1fr) 中的网格项，inline-size | 不适用 | 宽 200px |
| 600px flex 行中的单个 flex 项，inline-size，默认 flex | 不适用 | 宽 0px |
| 600px 表格中的单元格，inline-size | 不适用 | 宽 239.64px |

inline-block 塌缩，是因为它的收缩适应宽度基于内容，而 inline-size 包含会把这部分贡献按照元素没有内容来计算。flex 项塌缩的原因相同：它的 flex 基准尺寸来自内容。网格项保持了宽度，因为网格轨道由网格容器决定尺寸；表格单元格保持了宽度，因为表格布局分配了表格的宽度。

### 11.2 元素不能查询自身

一个设置了 container-type: inline-size、宽度为 300px 的元素，有一条 @container (width > 200px) 规则设置它自身的背景。背景保持透明。样式查询也是如此：一个设置了 --k: 1 的元素，有一条 @container style(--k: 1) 规则设置它自身的颜色，结果保持默认颜色。需要在元素外面包一层包裹元素。

没有主盒的元素也不能作为尺寸容器。当容器设置 display: contents，以及当容器是非替换的行内 span 时，(width >= 0px) 查询没有对子元素生效。

### 11.3 名称可以选择更远的祖先

一个宽 800px、名为 page 的容器中包含一个宽 300px、名为 widget 的容器，被检查的元素位于后者内部。

| 查询 | 结果 |
| --- | --- |
| @container page (width > 500px) | 生效：名为 page 的祖先宽 800px |
| @container widget (width > 500px) | 未生效：widget 宽 300px |
| @container page（仅名称） | 生效 |
| @container missing (width > 0px) | 未生效：没有该名称的容器 |

简写 container: card / inline-size 的计算值为 container-type inline-size、container-name card。之后再加 container: other，计算值变为 normal / other，因为省略的类型被重置了。

### 11.4 查询中的 em 相对于容器

两个容器都宽 700px，一个字号为 16px，另一个为 24px。查询 @container (width > 40em) 在第一个容器内生效（40em = 640px），在第二个容器内未生效（40em = 960px）。

范围查询 (300px < width <= 400px) 对 400px 容器的子元素生效。not (width > 300px) 在 250px 容器内生效。

使用 var() 的尺寸查询 @container (width > var(--bp)) 在这个 Chrome 版本中没有生效，无论 --bp 是未注册的，还是通过 @property 注册为 <length> 的；而在 --bp: 300px 时，同一容器匹配了 @container (width > 300px)。通过 CSSOM 读回样式表时，这些 var() 规则仍然存在，说明它们已被解析，但没有匹配。

### 11.5 轴与书写模式

对一个宽 100px、高 300px 的 vertical-rl 容器检查了三个查询：

| 容器类型 | (inline-size > 200px) | (width > 200px) | (block-size > 200px) |
| --- | --- | --- | --- |
| inline-size | 生效 | 未生效 | 未生效 |
| size | 生效 | 未生效 | 未生效 |

在 vertical-rl 中，行内轴是竖直方向，因此 inline-size 是 300px 的高度；块轴是水平方向，因此 block-size 是 100px 的宽度。

一个高 400px、container-type: inline-size 的容器没有回答 (height > 200px)；同一容器改为 container-type: size 后则回答了。一个 300px 乘 200px 的 size 容器匹配了 (orientation: landscape) 与 (aspect-ratio > 1)。

### 11.6 容器单位

| 场景 | 结果 |
| --- | --- |
| 500px 的 inline-size 容器，左右内边距各 20px，子元素 font-size: 10cqi | 50px：500px 内容盒的 10% |
| 同一容器，子元素 width: 10cqw | 50px |
| 没有容器祖先时的 font-size: 10cqi | 120px：1200px 视口宽度的 10% |
| 800px 外层容器，200px 内层 inline-size 容器，内层子元素 font-size: 5cqi | 10px |
| 同上，但元素是外层的子元素而不在内层中 | 40px |
| 在 500px 容器元素自身上设置 padding: 5cqi 与 font-size: 4cqi | 60px 与 48px：相对于视口 |
| 600x300 的 size 容器，200px 内层 inline-size 容器，宽高均为 10cqb | 30px 乘 30px：cqb 来自外层 size 容器 |
| 高 400px 的 inline-size 容器，height: 10cqh | 80px：800px 视口高度的 10% |
| 同上，但为 container-type: size | 40px |

第 7 节的带保护条件的回退写法表现如所述：设置了 font-size: 1.2em 的 h2 在没有容器祖先时计算为 19.2px，而受保护的规则 calc(1.2em + 1cqi) 在 400px 容器内计算为 23.2px。

### 11.7 样式查询

| 场景 | 结果 |
| --- | --- |
| 父元素 --theme: dark，@container style(--theme: dark) | 生效 |
| --cols: 3，style(--cols > 2) | 生效 |
| 用 @property 把 --n 注册为 <integer>，--n: 5，style(--n > 3) | 生效 |
| --flag 设置为空值，style(--flag) | 生效 |
| --x: 0，style(--x) | 生效：0 仍然是已设置的值 |
| 未设置 --x，style(--x) | 未生效 |
| 父元素 display: flex，style(display: flex) | 未生效 |
| 父元素 direction: rtl，style(direction: rtl) | 未生效 |
| 父元素 color 为 blue，style(color: blue) | 未生效 |
| --n: calc(6/2)，style(--n: 3) | 未生效 |
| --n: calc(6/2)，style(--n = 3) | 生效 |
| --n: calc(6/2)，style(--n: calc(6/2)) | 生效 |
| 注册为 <color> 的 --theme: #ff0000，style(--theme: red) | 生效 |
| 注册为 <color> 的 --theme: blue，style(--theme) | 生效 |
| 注册为 <color> 的 --theme 未设置（初始值 red），style(--theme: red) / style(--theme) | 生效 / 未生效 |
| 未注册的 --theme2: #ff0000，style(--theme2: red) | 未生效 |
| 带名称：container-name theme 且 --theme: dark，内层元素重新定义 --theme: light | 生效：选中了带名称的容器 |

这些结果与 MDN 一致：在这个浏览器中，针对普通属性的样式查询被解析了，但没有匹配。

### 11.8 仅名称查询、逗号列表与 Shadow DOM

仅名称查询 @container sidebar 对设置了 container-name: sidebar、没有设置 container-type 的元素的后代生效，而 @container sidebarx 未生效。

逗号分隔的条件 @container page (width > 600px), style(--never: 1) 对一个位于 200px 内层容器中的元素生效，该内层容器的 700px 祖先名为 page，因为第一个条件选择了 page。

在一个 open 模式的 shadow root 中，shadow 树内定义的容器查询对 shadow 树中的元素生效，容器查询内的 ::slotted(span) 规则对被插槽分配的 light DOM span 生效。写在 light DOM 的 style 元素中的容器查询，也根据 shadow 树内部的容器对被插槽分配的 span 生效，这说明容器选择遵循扁平树。

### 11.9 滚动状态查询

一个 200px 高的滚动容器内有一个 sticky 标题，该标题是滚动状态容器。滚动之前，scroll-state(stuck: top) 没有对它的子元素生效；把 scrollTop 设为 100 之后，它生效了。

一个横向滚动吸附轮播有三张幻灯片，每张都是滚动状态容器。初始时第一张幻灯片匹配 scroll-state(snapped: x)，第二张不匹配。滚动到 scrollLeft 为 300 之后，第一张不再匹配，第二张匹配了。

一个下方有溢出内容的滚动状态容器，在滚动前后都匹配 scroll-state(scrollable: bottom)，因为两种情况下下方都还有内容。

### 11.10 过渡

一个宽 400px 的 flex 行包含一个 inline-size 容器和一个兄弟元素。容器的子元素设置了 transition: background-color 1s。把兄弟元素从 100px 加宽到 300px，容器从 300px 缩小到 100px，从而使 @container (width <= 150px) 开始匹配。500ms 后，子元素的背景是中间颜色 rgb(50, 0, 205)，并且有一个正在运行的动画；1300ms 后变为 rgb(0, 0, 255)。容器查询的变化启动了过渡。

### 11.11 同一张卡片放在三个槽位中

一个卡片组件被放在同一页面的三个槽位中，槽位宽度分别为 240px、360px 和 640px（扣除边框后的内容宽度为 238px、358px 和 638px）。卡片包裹元素为 container: card / inline-size。卡片默认单列；当容器至少 480px 宽时变为两列（200px 1fr）；低于 280px 时隐藏 .meta；标题使用 clamp(1rem, 0.8rem + 1.5cqi, 1.6rem)。

| 槽位 | 网格列 | 图片宽度 | 标题字号 | 元信息 |
| --- | --- | --- | --- | --- |
| 240px | 214px（单列） | 214px | 16.37px | 隐藏 |
| 360px | 334px（单列） | 334px | 18.17px | 显示 |
| 640px | 200px 402px（两列） | 200px | 22.37px | 显示 |

三者的视口都是 1200px，因此媒体查询不可能产生三种不同的布局。

## 12. 工程模式

### 12.1 把容器与组件分开

把 container-type 放在包裹元素上，而不是组件根元素上，这样组件根元素才能被查询设置样式：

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

包裹元素应放在能从布局获得宽度的位置，例如作为填满所在网格单元的块级元素。

### 12.2 容器嵌套时命名容器

如果组件定义了自己的容器，同时又被放在页面级容器中，组件内部未命名的查询总是指向最近的容器。给查询应当指向的容器命名，并在查询中使用这些名称，这样以后添加包裹元素时，就不会悄悄改变被测量的容器。

### 12.3 默认使用 inline-size

除非必须查询块轴，否则使用 container-type: inline-size。它让高度仍然取决于内容，从而避免高度塌缩。只对具有确定高度的元素使用 size，例如固定高度的面板。

### 12.4 注意容器塌缩

避免在不给定宽度的情况下，把收缩适应的元素或由内容决定尺寸的 flex 项变成尺寸容器。如果容器意外地宽度为零，检查它的宽度以前是否来自内容。

### 12.5 Tailwind CSS 容器变体

Tailwind CSS 支持在标记中使用容器查询。@container 类把元素标记为 inline-size 容器，@md:flex-row 之类的变体从某个容器尺寸开始向上生效。@max-md 在小于某个尺寸时生效，命名容器使用 @container/main 配合 @sm/main，@container-size 则创建用于 cqb 等单位的 size 容器。

```html
<div class="@container">
  <div class="flex flex-col @md:flex-row">...</div>
</div>
```

### 12.6 组件库

组件库可以让组件自带包裹容器，这样使用者无需了解容器查询就能获得响应式组件。应当说明哪个元素是容器，因为使用者覆盖 container-type，或添加带容器名称的包裹元素，都可能改变查询结果。

### 12.7 旧浏览器的回退

MDN 将 @container 标记为自 2023 年 2 月起在各浏览器中广泛可用。对于更旧的浏览器，把基础样式写成最小布局，并在需要时用 @supports (container-type: inline-size) 添加更大的布局。不支持 @container 的浏览器会忽略整个块。

## 13. 实践清单

- 容器是组件外层的包裹元素，而不是组件根元素。
- 尺寸容器的行内尺寸来自布局，而不是来自内容。
- 除非需要块轴查询或 cqh/cqb，否则使用 container-type: inline-size。
- 查询按名称指向的容器都已命名，容器嵌套时尤其如此。
- 对于应当保持为尺寸容器的元素，不使用省略类型的 container 简写。
- 对可能出现在竖排书写模式中的组件，优先使用 inline-size 与 block-size。
- 查询中的 em 值已对照容器的字号检查过。
- 容器单位为不存在容器的情况准备了回退值，或用容器查询加以保护。
- 样式查询使用自定义属性，在需要匹配等价的值时使用 @property。
- 只用于在 stuck、snapped 或 scrollable 状态时切换类名的滚动监听器，已考虑用滚动状态查询替代。
- 在组件的每个放置位置都检查了布局，而不只是在不同视口宽度下检查。

## 总结

- 容器查询以祖先查询容器而不是视口为条件来设置样式，因此同一个组件能适应它被使用的每个位置。
- 尺寸查询需要包含：inline-size 应用 inline-size 包含，size 在两个轴上应用包含；在 Chrome 中，一个 266.83px 的收缩适应 inline-block 在成为 inline-size 容器后塌缩为 0px。
- 查询容器是最近的、符合条件的扁平树祖先，可以按名称筛选；元素不能查询自身。
- 目前浏览器中的样式查询适用于自定义属性；普通语法比较记号，范围语法比较计算后的数值。
- 容器单位相对于每个轴上最近的符合条件的容器，不存在这样的容器时回退到小视口尺寸。
- 滚动状态查询无需滚动监听器即可暴露 stuck、snapped 与 scrollable 状态。
- 在视口为 1200px 的同一页面上，同一张卡片在 240px 槽位中以单列显示并隐藏元信息，在 360px 槽位中以单列显示并显示元信息，在 640px 槽位中以两列显示。

## 参考资料

- W3C，[CSS Conditional Rules Module Level 5](https://www.w3.org/TR/css-conditional-5/)
- W3C，[CSS Containment Module Level 3](https://www.w3.org/TR/css-contain-3/)
- MDN，[@container CSS at-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/@container)
- MDN，[container-type CSS property](https://developer.mozilla.org/en-US/docs/Web/CSS/container-type)
- MDN，[Using container size and style queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
- MDN，[Using container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- Tailwind CSS，[Responsive design: container queries](https://tailwindcss.com/docs/responsive-design)
