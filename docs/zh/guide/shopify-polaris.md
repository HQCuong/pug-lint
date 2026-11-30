---
title: 与 Shopify Polaris 搭配使用
description: "检查并修复使用 polaris-vue-elements 构建的 Shopify 应用中的 Pug 模板：Polaris web component 封装、v-model、具名 slot 和 eslint --fix。"
---

# 与 Shopify Polaris 搭配使用

在 Shopify 后台中运行的 Shopify 应用使用
[Polaris web component](https://shopify.dev/docs/api/app-home/web-components)（`<s-button>`、
`<s-text-field>`、`<s-modal>`……）构建界面。在 Vue 3 中，
[`polaris-vue-elements`](https://polaris-vue-elements.dev/zh/?ref=pug-lint) 把它们封装成有类型的
组件（`SButton`、`STextField`、`SModal`），这些组件和其他 Vue 组件一样可以用在 Pug 模板中。
本插件无需额外配置即可检查并修复它们。

## 设置 {#setup}

```sh
npm install polaris-vue-elements
npm install --save-dev pug eslint eslint-plugin-vue vue-eslint-parser eslint-plugin-pug-vue
```

```js
// eslint.config.js
import pluginVue from 'eslint-plugin-vue'
import vuePug from 'eslint-plugin-pug-vue'

export default [
  ...pluginVue.configs['flat/recommended'],
  ...vuePug.configs.recommended,
]
```

关于 `s-*` 标签所需的 Polaris 运行时脚本和 `isCustomElement` 选项，请参考
[polaris-vue-elements 的快速开始](https://polaris-vue-elements.dev/zh/guide/getting-started?ref=pug-lint).

## `eslint --fix` 前后对比 {#before-and-after-eslint-fix}

一个缩进、引号和属性块都不一致的模板：

```pug
div
    STextField(v-model="name"   label='Name'  )
    SButton(commandFor="demo-modal",command="--show") Open
    s-button(variant="primary" @click="name = ''") Reset
    SModal(id="demo-modal" heading="Demo")
       SText Hello
       template(v-slot:primary-action)
         SButton(variant="primary" commandFor="demo-modal" command="--hide") Close
```

运行 `eslint --fix` 之后：

```pug
div
  STextField(v-model="name" label="Name")
  SButton(command-for="demo-modal" command="--show") Open
  s-button(variant="primary" @click="name = ''") Reset
  SModal#demo-modal(heading="Demo")
    SText Hello
    template(#primary-action)
      SButton(variant="primary" command-for="demo-modal" command="--hide") Close
```

- [`vue-pug/indent`](/zh/rules/indent), [`vue-pug/attribute-quotes`](/zh/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/zh/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/zh/rules/no-multi-spaces) 和
  [`vue-pug/attribute-parens-spacing`](/zh/rules/attribute-parens-spacing) 修复了排版。
- [`vue-pug/prefer-shorthand`](/zh/rules/prefer-shorthand) 把 `id="demo-modal"` 改成了
  `#demo-modal`；按钮的 `command-for` 仍然能打开 modal。
- eslint-plugin-vue 的 `vue/v-slot-style` 和 `vue/attribute-hyphenation` 把 slot 改写为
  `#primary-action`，把 `commandFor` 改写为 `command-for`，封装组件同样接受这种写法。

修复后的模板在浏览器中的表现完全一致：`v-model` 会更新，按钮能打开 modal，
Close 按钮位于 modal 的 `primary-action` slot 中。

## 延伸阅读 {#further-reading}

- [使用 Pug 模板](https://polaris-vue-elements.dev/zh/guide/pug?ref=pug-lint)，见
  polaris-vue-elements 文档：把其中的 HTML 示例转换为 Pug。
- [Pug 上的 vue/* rule](./vue-rules)：eslint-plugin-vue 的 rule 在 Pug 模板上的表现。
