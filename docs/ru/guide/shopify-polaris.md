---
description: "Линтинг и автоисправление шаблонов Pug в приложении Shopify на polaris-vue-elements: обёртки веб-компонентов Polaris, v-model, именованные слоты и eslint --fix."
title: "Использование с Shopify Polaris"
---

# Использование с Shopify Polaris {#using-with-shopify-polaris}

Приложения Shopify, работающие внутри админ-панели Shopify, строят свой интерфейс на
[веб-компонентах Polaris](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…). В Vue 3
[`polaris-vue-elements`](https://polaris-vue-elements.dev/ru/?ref=pug-lint) оборачивает их в типизированные
компоненты (`SButton`, `STextField`, `SModal`), и в шаблонах Pug они работают как любые другие
компоненты Vue. Этот плагин линтит и исправляет такие шаблоны без дополнительной настройки.

## Настройка {#setup}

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

О скрипте среды выполнения Polaris и опции `isCustomElement`, которая нужна тегам `s-*`, читайте в
разделе [«Начало работы» polaris-vue-elements](https://polaris-vue-elements.dev/ru/guide/getting-started?ref=pug-lint).

## До и после `eslint --fix` {#before-and-after-eslint-fix}

Шаблон с непоследовательными отступами, кавычками и блоками атрибутов:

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

После `eslint --fix`:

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

- [`vue-pug/indent`](/ru/rules/indent), [`vue-pug/attribute-quotes`](/ru/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/ru/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/ru/rules/no-multi-spaces) и
  [`vue-pug/attribute-parens-spacing`](/ru/rules/attribute-parens-spacing) исправили оформление.
- [`vue-pug/prefer-shorthand`](/ru/rules/prefer-shorthand) превратило `id="demo-modal"` в
  `#demo-modal`; `command-for` у кнопки по-прежнему открывает модальное окно.
- Правила eslint-plugin-vue `vue/v-slot-style` и `vue/attribute-hyphenation` переписали слот в
  `#primary-action`, а `commandFor` в `command-for`, что обёртки тоже принимают.

Исправленный шаблон в браузере отображается так же: `v-model` обновляется, кнопка открывает
модальное окно, а кнопка Close попадает в слот `primary-action` модального окна.

## Дополнительные материалы {#further-reading}

- [Использование шаблонов Pug](https://polaris-vue-elements.dev/ru/guide/pug?ref=pug-lint) в документации
  polaris-vue-elements: как переводить её HTML-примеры в Pug.
- [Правила vue/* для Pug](./vue-rules): как правила eslint-plugin-vue ведут себя на шаблонах Pug.
