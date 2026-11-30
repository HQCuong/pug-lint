---
title: Shopify Polaris と併用する
description: "polaris-vue-elements で作った Shopify アプリの Pug テンプレートを lint・修正する方法: Polaris の Web コンポーネントのラッパー、v-model、名前付きスロット、eslint --fix。"
---

# Shopify Polaris と併用する

Shopify 管理画面の中で動く Shopify アプリは、UI を
[Polaris Web コンポーネント](https://shopify.dev/docs/api/app-home/web-components)（`<s-button>`、
`<s-text-field>`、`<s-modal>`…）で作ります。Vue 3 では
[`polaris-vue-elements`](https://polaris-vue-elements.dev/ja/?ref=pug-lint) がこれらを型付きコンポーネント
（`SButton`、`STextField`、`SModal`）としてラップしており、Pug テンプレートでも他の Vue コンポーネントと同じように使えます。
このプラグインは、追加の設定なしでそれらを lint し、修正します。

## セットアップ {#setup}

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

Polaris の runtime スクリプトと、`s-*` タグに必要な `isCustomElement` オプションについては、
[polaris-vue-elements のはじめに](https://polaris-vue-elements.dev/ja/guide/getting-started?ref=pug-lint)に従ってください。

## `eslint --fix` の前後 {#before-and-after-eslint-fix}

インデント、引用符、属性ブロックが不統一なテンプレートです。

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

`eslint --fix` の後です。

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

- [`vue-pug/indent`](/ja/rules/indent)、[`vue-pug/attribute-quotes`](/ja/rules/attribute-quotes)、
  [`vue-pug/attribute-commas`](/ja/rules/attribute-commas)、
  [`vue-pug/no-multi-spaces`](/ja/rules/no-multi-spaces)、
  [`vue-pug/attribute-parens-spacing`](/ja/rules/attribute-parens-spacing) がレイアウトを修正しました。
- [`vue-pug/prefer-shorthand`](/ja/rules/prefer-shorthand) が `id="demo-modal"` を
  `#demo-modal` に変えました。ボタンの `command-for` は、引き続きモーダルを開きます。
- eslint-plugin-vue の `vue/v-slot-style` と `vue/attribute-hyphenation` が、スロットを
  `#primary-action` に、`commandFor` を `command-for` に書き換えました。ラッパーはどちらの形式も受け付けます。

修正後のテンプレートは、ブラウザーでも同じように動作します。`v-model` は更新され、ボタンはモーダルを開き、
Close ボタンはモーダルの `primary-action` スロットに入ります。

## 関連情報 {#further-reading}

- polaris-vue-elements のドキュメントの
  [Pug テンプレートを使う](https://polaris-vue-elements.dev/ja/guide/pug?ref=pug-lint): HTML の例を Pug に置き換える方法。
- [Pug での vue/* rule](./vue-rules): eslint-plugin-vue の rule が Pug テンプレートでどう動作するか。
