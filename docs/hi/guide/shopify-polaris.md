---
description: "polaris-vue-elements से बने Shopify app में Pug templates को lint और fix करें: Polaris web component wrappers, v-model, named slots और eslint --fix।"
---

# Shopify Polaris के साथ उपयोग

Shopify admin के अंदर चलने वाले Shopify apps अपना UI
[Polaris web components](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…) से बनाते हैं। Vue 3 में
[`polaris-vue-elements`](https://polaris-vue-elements.dev/hi/?ref=pug-lint) इन्हें typed components
(`SButton`, `STextField`, `SModal`) के रूप में wrap करता है, और ये Pug templates में किसी भी अन्य Vue
component की तरह काम करते हैं। यह plugin बिना किसी अतिरिक्त configuration के इन्हें lint और fix करता है।

## Setup {#setup}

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

Polaris runtime script और `s-*` tags के लिए ज़रूरी `isCustomElement` option के लिए
[polaris-vue-elements की शुरुआत गाइड](https://polaris-vue-elements.dev/hi/guide/getting-started?ref=pug-lint) देखें।

## `eslint --fix` से पहले और बाद {#before-and-after-eslint-fix}

असंगत indentation, quotes और attribute blocks वाला एक template:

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

`eslint --fix` के बाद:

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

- [`vue-pug/indent`](/hi/rules/indent), [`vue-pug/attribute-quotes`](/hi/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/hi/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/hi/rules/no-multi-spaces) और
  [`vue-pug/attribute-parens-spacing`](/hi/rules/attribute-parens-spacing) ने layout ठीक किया।
- [`vue-pug/prefer-shorthand`](/hi/rules/prefer-shorthand) ने `id="demo-modal"` को `#demo-modal` में
  बदल दिया; button का `command-for` अब भी modal खोलता है।
- eslint-plugin-vue के `vue/v-slot-style` और `vue/attribute-hyphenation` ने slot को `#primary-action`
  और `commandFor` को `command-for` में बदल दिया, जिसे wrappers भी स्वीकार करते हैं।

ठीक किया गया template browser में उसी तरह render होता है: `v-model` अपडेट होता है, button modal खोलता
है, और Close button modal के `primary-action` slot में पहुँचता है।

## आगे पढ़ें {#further-reading}

- polaris-vue-elements docs में [Pug templates का इस्तेमाल](https://polaris-vue-elements.dev/hi/guide/pug?ref=pug-lint):
  उसके HTML उदाहरणों को Pug में बदलना।
- [Pug पर vue/* rules](./vue-rules): Pug templates पर eslint-plugin-vue के rules कैसे व्यवहार करते हैं।
