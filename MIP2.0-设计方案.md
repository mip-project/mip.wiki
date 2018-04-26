# mip 组件化方案

mip 组件化方案就是 vue 2.x 的方案，我们对 vue 做一些适应于 MIP 解决方案的改造处理，组件化方案主要包含以下几个部分：

- 双向数据绑定
- 生命周期
- 模版
- slot 机制 + 兼容 mip 1.0 的默认 slot 机制
- props 机制
- 事件机制
- 封装基础组件
- 根据 CDN 缓存内容进行组件反解机制

其中，模版语法，生命周期、双向数据绑定原理等内容都和 vue 保持一致。

我们重点需要关注几点内容：

## 组件数据传入的机制

当在 html 页面中以自定义元素的方式引用组件的时候，需要考虑到直出数据的传入问题，在这里有两种方式：

### props 传值的方式

```html
<mip-img :src="'https://xxx.xxx.com/xxx.jpg'" :width="100" :height="100" />
<mip-img src="https://xxx.xxx.com/xxx.jpg" width="100" height="100" />
```

### `<script>` 的方式

```html
<mip-a>
    <script type="application/json">
        {
            // 这里的 json 数据都是服务端直出的
            "name": "xxx"
        }
    </script>
    <div class="div1">balabala</div>
</mip-a>
```

## 兼容 MIP 1.0 的默认 slot 机制

比如现在浏览器的 mip 页面中的 `<mip-b>` 标签的结构是如下所示：

```html
<mip-b>
    <div class="div1"></div>
    <span class="span1"></span>
</mip-b>
```

那么在 mip 页面中真正的 `<mip-b>` 自定义标签的 HTML 则是（在 runtime 运行之前，需要先对这类的 mip 标签做一次适配工作）如下：

```html
<mip-b>
    <div slot="after">
        <div class="div1"></div>
        <span class="span1"></span>
    </div>
</mip-b>
```

对应的 `<mip-b>` 的组件 vue 模版如下：

```html
<!-- mip-b.vue -->
<template>
    <mip-b>
        <slot name="before"></slot>
        <div class="content">这里是组件默认的内容</div>
        <slot name="after"></slot>
    </mip-b>
</template>
<script>
    // ...
</script>
```

所有的组件默认都有两个 `slot`, before 和 after。

## HTML 模版语法机制

在 html 的使用自定义标签中，不允许直接出现 vue 的模版语法，如果出现了，都当成正常 HTML 内容处理:

```html
<mip-b>
    <script type="application/json">
        {
            "name": "xxx"
        }
    </script>
    <div class="div1">{{ name }}</div>
</mip-b>
```

这段 html 只会渲染成 `{{ name }}`，而不是 `xxx`。

### mip-template

如果需要在浏览器端的自定义标签中支持模版语法，需要借助 `mip-template` 标签，可以直接写 vue 模版语法，使用方式如下:

```html
<mip-template>
    <script type="application/json">
        {
            "name": "xxx"
        }
    </script>
    <div class="div1">{{ name }}</div>
</mip-template>
```

这种方式适用于只是纯展现的场景，不适合有交互的情况。并且必须使用 `mip-template` 标签。

### 兼容 1.0 的 `<template>` 标签

为了兼容 mip 1.0 的展现场景，由于 1.0 版本中的 `<template type="mip-mustache">` 标签是基于 [mustache](https://github.com/janl/mustache.js/) 实现的，所以我们可以直接使用 mip 的 [`mip-mustache` 组件](https://c.mipcdn.com/static/v1/mip-mustache/mip-mustache.js)，`<template type="mip-mustache">` 只会在其他组件中被使用，例如被 `mip-list` 组件使用：

```html
<mip-list>
    <script type="application/json">
        {
            "items": [
                {
                    "name": "jerry",
                    "age": 21
                }, {
                    "name": "tom",
                    "age": 22
                }, {
                    "name": "green",
                    "age": 23
                }
            ]
        }
    </script>
    <template type="mip-mustache">
        <div>
            <li>name: {{name}}</li>
            <li>alias: {{age}}</li>
        </div>
    </template>
</mip-list>
```

默认 `<template type="mip-mustache">` 标签为一个匿名的 `slot`，如有多个，需要标明具名的 `slot`。

## 支持 HTML 事件处理

```html
<div on="tap:mip-list:more">点击加载更多</div>
```

为了兼容 1.0，需要提供这样的一种语法糖，用来在 HTML 标签中可以绑定事件，并使用组件的事件处理函数或者调用 MIP 自身的通用事件处理函数。

## 兼容 1.0 的 `<mip-data>` 标签 和 `m-bind` 属性相关

这部分可以完全直接使用 mip 1.0 关于 [mip-bind](https://c.mipcdn.com/static/v1/mip-bind/mip-bind.js) 的逻辑，相当于除了 2.0 组件化方案外，另外再提供一种双向绑定的机制。

```html
<!-- 变更样式 -->
<style mip-custom>
    [data-clicked=true] {
        background: pink;
    }
</style>
<mip-data>
    <script type="application/json">
        {
            "clicked": false
        }
    </script>
</mip-data>
<span m-bind:data-clicked="clicked" on="tap:MIP.setData({clicked:!m.clicked})">来点我呀！</span>
```

了解 mip 1.0 这块的内容后，发现 1.0 的 `<mip-data>` 标签 和 `mip-bind` 属性相关只是适合做纯展现和简单交互的工作，复杂的工作还是要依赖 2.0 组件化机制。

## 新增 asyncData/syncData 生命周期支持

asyncData 生命周期中主要是处理异步请求数据，这部分的数据对应的内容不会在非浏览器环境下（通常指的是 spider）执行。
syncData 和 created 生命周期一致，处理需要直出（props 或者组件内的 `<script>` 中的）的数据以及对应内容，这个在非浏览器环境中也会执行。

**需要对当前执行环境进行判断**

## 支持 spider 环境的「SSR」

当在 spider 环境执行 MIP 2.0 runtime 的时候，为了 SEO 和性能需要，要确保能够渲染出一份内容直接存储到 MIP CDN，然后在搜索结果页中可以被展现。

原理是：在 spider 环境下，不会执行 `asyncData` 的生命周期，只会执行 `syncData` 的生命周期，这样开发者可以决定哪些内容是可以直接被搜索引擎索引并缓存的。

这里面需要注意的是，需要确保每个依赖的组件都会被渲染完成，类似 VUE 的 SSR 功能，也就是 MIP 2.0 组件在 spider 环境中渲染出来的内容类似如下:

```html
<!-- 一堆 html -->
<mip-a data-a-88c22c74>
    <p data-a-23nm3484>MIP</p>
    <span data-a-3ynmjf633>一个吊炸天的东西</span>
</mip-a>
<!-- 一堆 html -->
```

## 组件反解机制

当在搜索结果页中展现了 MIP CDN 的内容之后，其实有两个问题：

- 如何能保证这些内容能够正确的绑定上事件？
- 如何能保证在后续的交互中，能够正确的通过数据驱动来达到 view 的变化？

这时候，需要有个步骤将 MIP CDN 中在搜索结果页展现的内容进行组件反解，在 MIP CDN 中的页面中是以下形式：

```html
<!-- 一堆 html -->
<mip-a data-a-88c22c74>
    <p data-a-23nm3484>MIP</p>
    <span data-a-3ynmjf633>一个吊炸天的东西</span>
</mip-a>
<!-- 一堆 html -->
```

而对应的 MIP 组件模块应该是如下：

```html
<!-- mip-a.vue -->
<template>
    <mip-a>
        <p @click="clickMe">{{ name }}</p>
        <span v-if="flag">{{ desc1 }}</span>
        <span v-else>{{ desc2 }}</span>
    </mip-a>
</template>
<script>
export default {
    // ...
    syncData() {
        let data = {
            "name": "MIP",
            "flag": true,
            "desc1": "一个吊炸天的东西",
            "desc2": "一个垃圾东西"
        };
        this.data = data;
    },

    method: {
        clickMe() {
            // ...
        }
    }
}
</script>
```

组件反解解决方案：

**参照 VUE SSR 方案进行 MIP CDN 内容到 MIP 组件 client 端渲染的反解绑定事件的操作（这里需要深入了解一下 VUE SSR 机制）。**

## 提供组件安全沙盒环境

MIP 2.0 组件需要控在制组件中使用危险的全局变量的操作，比如 `window`, `document` 等，MIP 需要提供一个模块来专门提供给组件自动注入并使用（借助于 loader 来解决）。

```html
<template></template>
<script>
/* -------------- loader 注入内容 ---------------- */
import sandbox from './sandbox';
let window = sandbox.window;
let setTimeout = sandbox.setTimeout;
// ...
/* ---------------------------------------------- */

setTimeout(() => {
    // ...
});

</script>
```

`sandbox` 具体的实现细节需要由 MIP runtime 给出 sandbox 模块。

## 封装基础组件

- transition
- mip-image
- mip-text
- ...

## MIP 插件化

实现和 Vue 一样的插件化机制。

## 组件化方案的产出

产出为 `umd` 模块

# mip-router 设计方案

mip-router 用来处理多个 MIP 页面间的跳转，主要功能包括：

* 将多个单独的页面融合为一个 SPA
* 为每个页面提供当前路由信息，如当前 URL、参数、域名、hash 等等
* 页面切换时的过场动画
* 页面后退时保存滚动位置
* AppShell 的支持
* 不论是 CDN 域名（搜索结果页打开）还是站长域名（直接打开）都应当支持以上功能

mip-router 其实是一段 JS。鉴于 MIP 2.0 必然依赖 mip-router 和 mip，因此 ** mip-router 的代码就直接包含在 mip.js 内部，不再额外独立成单独的文件了**。

## SPA 融合方案

mip-router 的核心之一是将多个单独的 MIP 页面融合为 SPA。实现方案如下：

### 准备工作

mip-router 要求页面以一定的结构使用两个标签 `<mip-content>` 和 `<mip-shell>`。

`<mip-content>` 一般位于 `<body>` 的一个子节点，用以标识哪一段是页面的主体内容，区别于其他内容（如 AppShell，script 引用等等）。

`<mip-shell>` 和 AppShell 的实现有关，将在后面详述。

举例来说，一个可能的页面结构是：

```html
<html>
    <head>
        <!-- meta & link & title & mip-custom style -->
    </head>
    <body>
        <mip-shell id="title" :title="titleText"></mip-shell>
        <mip-content>
            <mip-product-list :data="list"></mip-product-list>
            <mip-img :src="logoSrc"></mip-img>
        </mip-content>
        <script src="https://c.mipcdn.com/static/v2/mip.js"></script>
        <script src="https://c.mipcdn.com/static/v2/mip-product-list/mip-product-list.js"></script>
    </body>
</html>
```

`<mip-content>` **只能存在一个**，`<mip-shell>` 可以存在多个。如果页面不包含 `<mip-content>`，则 `<body>` 下的所有除 `<script>` 之外的节点全部认为属于 `<mip-content>` 下。

### 首次打开时

1. mip-router 创建一个空数组，并把当前 URL 记录到其中
2. 页面头部的 `<style mip-custom>` 和尾部的几个 `<script>` 标签保留，维持原状。
3. mip-router 获取当前页面 `<mip-shell>` 和 `<mip-content>` 里的内容，传递给 Mip 构造函数（由 mip-core 提供）
4. mip-core 将**这段内容**解析成组件树
    **注意：根据目前的架构，这段内容可能是站长拼接的原始模板，也可能是由 spider 执行过模板替换和 `syncData` 方法之后的模板，我们称之为中间模板**
5. mip-router 调用实例的 `mount` 方法进行挂载。挂载点可以设置在原 `<mip-content>`，则将内部的原始模板清空；也可以在其平级创建一个新的挂载点，同时将 `<mip-content>` 节点删除。

### 后续跳转页面

如果跳转到站外，则使用 `<a>` 标签，和普通站点一样跳转。

如果跳转到站内，则使用 `<router-link>` 标签，mip-router 的操作步骤如下：

1. mip-router 把目标页面的 URL 记录到数组中
2. mip-router 获取目标页面头部的 `<style mip-custom>` 的内容，替换当前页面的同名标签
3. mip-router 获取目标页面 `<body>` 底部的 `<script>` 标签，和当前页面的同名标签进行比较：相同的保留；不同的替换。
4. mip-router 获取目标页面 `<mip-shell>` 和 `<mip-content>` 里的内容，传递给 `compile` 函数（由 mip-core 提供）
5. mip-core 将这段内容解析成组件树（和首次打开相同）
6. mip-router 调用实例的 `mount` 方法进行挂载。这里为了过场动画（默认右向左滑动），需要在右侧重新建立一个容器作为新的挂载点
7. 记录原有页面的滚动位置，存在内存中（为了保留滚动位置）
8. 设置并执行过场动画
9. 销毁原有页面 **（未定）**

如果是前进/后退，基本过程类似，从数组中找到上一个页面的 URL，并执行跳转站内的逻辑。略有不同的点在于：
1. 后退时滑动方向相反
2. 如果目标页面被记录过滚动位置，则尝试滚动到该位置再进行过场动画。但考虑到类似 scroll loading 之类的组件存在，可能这个滚动需要尝试多次，甚至有失败的可能性。
3. 如果上述页面跳转时不销毁页面，那就只要考虑动画即可。但这样 HTML 会越来越大，不确定是否可行。或者考虑保留最多某个数量的页面，超过就销毁。

## AppShell 的支持

**AppShell 不是 mip-router 的一部分**，但是它的支持方案和 mip-router 息息相关。

### 第一版

考虑到排期压力，第一版规定**每个页面都有一个固定的 AppShell，即头部标题栏**。

因此在每个页面的 `<body>` 中，都应该拥有这样一个标签：

```html
<mip-shell id="title" :title="titleText"></mip-shell>
```

其中 `id` 属性是必填项，用以区分 AppShell。`:title="titleText"` 用以将标题内容绑定到一个变量上，仅为示例，以实际实现为准。

不论是首次打开还是切换页面，mip-router 会获取当前/目标页面的 `<mip-shell>` 的内容并传递给 mip-core 进行解析。挂载之后再将其移动到挂载点外的平级。**（这里应该有更好的做法，既渲染 shell 内容，又不至于让 shell 一开始被挂载到 content 的内部）**

由于 `<mip-shell>` 和挂载点平级，因此可以脱离过场动画之外。

### 完整方案（草案）

1. AppShell 是脱离在过场动画之外的，但前提是原页面和目标页面的 `<mip-shell>` 的 `id` 属性是相同的。如果不同，那么 AppShell 一样将被退场。
2. 考虑到 AppShell 位置的不确定性（可能头部，尾部，侧边栏等等），退场动画建议使用 fade。或者如果有办法确定位置，那么使用滑动也更好，如底部导航栏，可以由上往下退场。而确定位置的办法就可以添加一个属性，如 `<mip-shell position="bottom">`。
3. 可以考虑提供几个预设的 AppShell，毕竟作为站长真正有强烈的动力去开发自定义的 AppShell 的比例应该并不高

## 和 mip-core 的交互

1. mip-core 能够解析字符串格式的两种模板：原始模板和中间模板
2. mip-core 提供构造函数，用以首次打开时创建 mip 实例
3. mip-core 提供后续的编译函数 `compile`，用以后续跳转链接时传入新的模板。**注意这里并不创建新的实例，而是全局只有一个 mip 实例**
4. mip-core 提供一些方法让 mip-router 有办法给每个页面/组件提供 `router` 对象并实时更新，使它们能够获取当前 URL 信息

## 存疑

1. 页面切换后是否需要销毁原油页面？还是需要设置一个最大保存页面数量，超过就销毁。
2. mip-router 对 shell 的处理应该有更好的做法，既渲染 shell 内容，又不至于让 shell 挂在到 content 的内部。因为 Vue 就可以做到渲染 `<router-view>` 平级的 shell
