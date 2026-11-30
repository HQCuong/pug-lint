---
title: Mit Shopify Polaris verwenden
description: "Pug-Templates in einer Shopify-App mit polaris-vue-elements linten und korrigieren: Wrapper für Polaris Web Components, v-model, benannte Slots und eslint --fix."
---

# Mit Shopify Polaris verwenden

Shopify-Apps, die im Shopify-Adminbereich laufen, bauen ihre Oberfläche mit
[Polaris Web Components](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…). In Vue 3 verpackt
[`polaris-vue-elements`](https://polaris-vue-elements.dev/de/?ref=pug-lint) sie als typisierte
Komponenten (`SButton`, `STextField`, `SModal`), und diese funktionieren in Pug-Templates wie jede
andere Vue-Komponente. Dieses Plugin lintet und korrigiert sie ohne zusätzliche Konfiguration.

## Einrichtung {#setup}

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

Für das Polaris-Runtime-Skript und die Option `isCustomElement`, die `s-*`-Tags brauchen, folgen
Sie dem
[Einstieg von polaris-vue-elements](https://polaris-vue-elements.dev/de/guide/getting-started?ref=pug-lint).

## Vor und nach `eslint --fix` {#before-and-after-eslint-fix}

Ein Template mit uneinheitlicher Einrückung, uneinheitlichen Anführungszeichen und Attributblöcken:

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

Nach `eslint --fix`:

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

- [`vue-pug/indent`](/de/rules/indent), [`vue-pug/attribute-quotes`](/de/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/de/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/de/rules/no-multi-spaces) und
  [`vue-pug/attribute-parens-spacing`](/de/rules/attribute-parens-spacing) haben das Layout
  korrigiert.
- [`vue-pug/prefer-shorthand`](/de/rules/prefer-shorthand) hat `id="demo-modal"` in
  `#demo-modal` umgewandelt; das `command-for` des Buttons öffnet das Modal weiterhin.
- `vue/v-slot-style` und `vue/attribute-hyphenation` von eslint-plugin-vue haben den Slot in
  `#primary-action` und `commandFor` in `command-for` umgeschrieben, was die Wrapper ebenfalls
  akzeptieren.

Das korrigierte Template wird im Browser gleich dargestellt: `v-model` aktualisiert sich, der
Button öffnet das Modal, und der Close-Button landet im Slot `primary-action` des Modals.

## Weiterführende Links {#further-reading}

- [Pug-Templates verwenden](https://polaris-vue-elements.dev/de/guide/pug?ref=pug-lint) in der
  Dokumentation von polaris-vue-elements: die HTML-Beispiele in Pug übertragen.
- [vue/\*-Regeln in Pug](./vue-rules): wie sich die Regeln von eslint-plugin-vue in Pug-Templates
  verhalten.
