---
title: "Utilisation avec Shopify Polaris"
description: "Lint et correction des templates Pug dans une app Shopify construite avec polaris-vue-elements : wrappers des web components Polaris, v-model, slots nommés et eslint --fix."
---

# Utilisation avec Shopify Polaris

Les apps Shopify qui s'exécutent dans l'admin Shopify construisent leur interface avec les
[web components Polaris](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…). Dans Vue 3,
[`polaris-vue-elements`](https://polaris-vue-elements.dev/fr/?ref=pug-lint) les enveloppe dans des
composants typés (`SButton`, `STextField`, `SModal`), qui fonctionnent dans les templates Pug comme
n'importe quel autre composant Vue. Ce plugin les lint et les corrige sans configuration
supplémentaire.

## Installation {#setup}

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

Pour le script du runtime Polaris et l'option `isCustomElement` dont les balises `s-*` ont besoin,
suivez les [Premiers pas de polaris-vue-elements](https://polaris-vue-elements.dev/fr/guide/getting-started?ref=pug-lint).

## Avant et après `eslint --fix` {#before-and-after-eslint-fix}

Un template avec une indentation, des guillemets et des blocs d'attributs incohérents :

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

Après `eslint --fix` :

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

- [`vue-pug/indent`](/fr/rules/indent), [`vue-pug/attribute-quotes`](/fr/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/fr/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/fr/rules/no-multi-spaces) et
  [`vue-pug/attribute-parens-spacing`](/fr/rules/attribute-parens-spacing) ont corrigé la mise en
  forme.
- [`vue-pug/prefer-shorthand`](/fr/rules/prefer-shorthand) a transformé `id="demo-modal"` en
  `#demo-modal` ; le `command-for` du bouton ouvre toujours la modale.
- `vue/v-slot-style` et `vue/attribute-hyphenation` d'eslint-plugin-vue ont réécrit le slot en
  `#primary-action` et `commandFor` en `command-for`, que les wrappers acceptent aussi.

Le template corrigé s'affiche de la même façon dans le navigateur : `v-model` se met à jour, le
bouton ouvre la modale et le bouton Close arrive dans le slot `primary-action` de la modale.

## Pour aller plus loin {#further-reading}

- [Utiliser des templates Pug](https://polaris-vue-elements.dev/fr/guide/pug?ref=pug-lint) dans la
  documentation de polaris-vue-elements : traduire ses exemples HTML en Pug.
- [Règles vue/* sur Pug](./vue-rules) : comment les règles d'eslint-plugin-vue se comportent sur
  les templates Pug.
