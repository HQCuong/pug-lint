---
title: Shopify Polaris와 함께 사용하기
description: "polaris-vue-elements로 만든 Shopify 앱의 Pug 템플릿을 lint하고 고치기: Polaris 웹 컴포넌트 래퍼, v-model, 이름 있는 슬롯, eslint --fix."
---

# Shopify Polaris와 함께 사용하기

Shopify 관리자 안에서 실행되는 Shopify 앱은 UI를
[Polaris 웹 컴포넌트](https://shopify.dev/docs/api/app-home/web-components)(`<s-button>`,
`<s-text-field>`, `<s-modal>`…)로 만듭니다. Vue 3에서는
[`polaris-vue-elements`](https://polaris-vue-elements.dev/ko/?ref=pug-lint)가 이를 타입이 지정된
컴포넌트(`SButton`, `STextField`, `SModal`)로 감싸 주며, 이 컴포넌트는 Pug 템플릿에서도 다른 Vue 컴포넌트와
똑같이 동작합니다. 이 플러그인은 별도 설정 없이 이를 lint하고 고칩니다.

## 설정 {#setup}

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

Polaris runtime 스크립트와 `s-*` 태그에 필요한 `isCustomElement` 옵션은
[polaris-vue-elements 시작하기](https://polaris-vue-elements.dev/ko/guide/getting-started?ref=pug-lint)를 따르세요.

## `eslint --fix` 전과 후 {#before-and-after-eslint-fix}

들여쓰기, 따옴표, 속성 블록이 제각각인 템플릿입니다.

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

`eslint --fix` 후입니다.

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

- [`vue-pug/indent`](/ko/rules/indent), [`vue-pug/attribute-quotes`](/ko/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/ko/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/ko/rules/no-multi-spaces),
  [`vue-pug/attribute-parens-spacing`](/ko/rules/attribute-parens-spacing)가 레이아웃을 고쳤습니다.
- [`vue-pug/prefer-shorthand`](/ko/rules/prefer-shorthand)가 `id="demo-modal"`을
  `#demo-modal`로 바꿨습니다. 버튼의 `command-for`는 여전히 모달을 엽니다.
- eslint-plugin-vue의 `vue/v-slot-style`과 `vue/attribute-hyphenation`이 슬롯을
  `#primary-action`으로, `commandFor`를 `command-for`로 바꿨습니다. 래퍼는 두 형식을 모두 받습니다.

고친 템플릿은 브라우저에서도 똑같이 렌더링됩니다. `v-model`이 갱신되고, 버튼이 모달을 열며,
Close 버튼은 모달의 `primary-action` 슬롯에 들어갑니다.

## 더 읽어 보기 {#further-reading}

- polaris-vue-elements 문서의
  [Pug 템플릿 사용하기](https://polaris-vue-elements.dev/ko/guide/pug?ref=pug-lint): HTML 예제를 Pug로 옮기는 방법.
- [Pug에서의 vue/* rule](./vue-rules): eslint-plugin-vue rule이 Pug 템플릿에서 어떻게 동작하는지.
