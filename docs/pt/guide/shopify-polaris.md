---
description: "Lint e correção de templates Pug em um app Shopify criado com o polaris-vue-elements: wrappers dos web components do Polaris, v-model, slots nomeados e eslint --fix."
title: Uso com o Shopify Polaris
---

# Uso com o Shopify Polaris

Os apps Shopify que rodam dentro do admin da Shopify criam sua UI com os
[web components do Polaris](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…). No Vue 3, o
[`polaris-vue-elements`](https://polaris-vue-elements.dev/pt/?ref=pug-lint) os envolve como
componentes tipados (`SButton`, `STextField`, `SModal`), e eles funcionam em templates Pug como
qualquer outro componente Vue. Este plugin faz lint e corrige esses templates sem nenhuma
configuração extra.

## Configuração {#setup}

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

Para o script de runtime do Polaris e a opção `isCustomElement` de que as tags `s-*` precisam, siga
os [Primeiros passos do polaris-vue-elements](https://polaris-vue-elements.dev/pt/guide/getting-started?ref=pug-lint).

## Antes e depois do `eslint --fix` {#before-and-after-eslint-fix}

Um template com indentação, aspas e blocos de atributos inconsistentes:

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

Depois do `eslint --fix`:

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

- [`vue-pug/indent`](/pt/rules/indent), [`vue-pug/attribute-quotes`](/pt/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/pt/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/pt/rules/no-multi-spaces) e
  [`vue-pug/attribute-parens-spacing`](/pt/rules/attribute-parens-spacing) corrigiram o layout.
- [`vue-pug/prefer-shorthand`](/pt/rules/prefer-shorthand) transformou `id="demo-modal"` em
  `#demo-modal`; o `command-for` do botão continua abrindo o modal.
- As regras `vue/v-slot-style` e `vue/attribute-hyphenation` do eslint-plugin-vue reescreveram o slot
  para `#primary-action` e `commandFor` para `command-for`, que os wrappers também aceitam.

O template corrigido é renderizado igual no navegador: o `v-model` atualiza, o botão abre o modal e
o botão Close vai para o slot `primary-action` do modal.

## Leitura adicional {#further-reading}

- [Usando templates Pug](https://polaris-vue-elements.dev/pt/guide/pug?ref=pug-lint) na documentação
  do polaris-vue-elements: como traduzir seus exemplos em HTML para Pug.
- [Regras vue/* no Pug](./vue-rules): como as regras do eslint-plugin-vue se comportam em templates Pug.
