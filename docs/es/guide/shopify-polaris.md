---
title: Uso con Shopify Polaris
description: "Analiza y corrige plantillas Pug en una app de Shopify creada con polaris-vue-elements: wrappers de los web components de Polaris, v-model, slots con nombre y eslint --fix."
---

# Uso con Shopify Polaris

Las apps de Shopify que se ejecutan dentro del panel de administración de Shopify crean su interfaz
con los [web components de Polaris](https://shopify.dev/docs/api/app-home/web-components)
(`<s-button>`, `<s-text-field>`, `<s-modal>`…). En Vue 3,
[`polaris-vue-elements`](https://polaris-vue-elements.dev/es/?ref=pug-lint) los envuelve como
componentes tipados (`SButton`, `STextField`, `SModal`), y funcionan en plantillas Pug como
cualquier otro componente de Vue. Este plugin los analiza y corrige sin configuración adicional.

## Configuración {#setup}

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

Para el script del runtime de Polaris y la opción `isCustomElement` que necesitan las etiquetas
`s-*`, sigue los
[Primeros pasos de polaris-vue-elements](https://polaris-vue-elements.dev/es/guide/getting-started?ref=pug-lint).

## Antes y después de `eslint --fix` {#before-and-after-eslint-fix}

Una plantilla con indentación, comillas y bloques de atributos inconsistentes:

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

Después de `eslint --fix`:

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

- [`vue-pug/indent`](/es/rules/indent), [`vue-pug/attribute-quotes`](/es/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/es/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/es/rules/no-multi-spaces) y
  [`vue-pug/attribute-parens-spacing`](/es/rules/attribute-parens-spacing) corrigieron el
  formato.
- [`vue-pug/prefer-shorthand`](/es/rules/prefer-shorthand) convirtió `id="demo-modal"` en
  `#demo-modal`; el `command-for` del botón sigue abriendo el modal.
- `vue/v-slot-style` y `vue/attribute-hyphenation` de eslint-plugin-vue reescribieron el slot como
  `#primary-action` y `commandFor` como `command-for`, que los wrappers también aceptan.

La plantilla corregida se renderiza igual en el navegador: `v-model` se actualiza, el botón abre el
modal y el botón Close queda en el slot `primary-action` del modal.

## Lecturas adicionales {#further-reading}

- [Usar plantillas Pug](https://polaris-vue-elements.dev/es/guide/pug?ref=pug-lint) en la
  documentación de polaris-vue-elements: cómo traducir sus ejemplos HTML a Pug.
- [Reglas vue/\* en Pug](./vue-rules): cómo se comportan las reglas de eslint-plugin-vue en las
  plantillas Pug.
