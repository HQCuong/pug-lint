---
title: Dùng cùng Shopify Polaris
description: "Lint và sửa template Pug trong ứng dụng Shopify xây bằng polaris-vue-elements: wrapper của Polaris web component, v-model, named slot và eslint --fix."
---

# Dùng cùng Shopify Polaris

Các ứng dụng Shopify chạy bên trong Shopify admin xây dựng giao diện bằng
[Polaris web component](https://shopify.dev/docs/api/app-home/web-components) (`<s-button>`,
`<s-text-field>`, `<s-modal>`…). Trong Vue 3,
[`polaris-vue-elements`](https://polaris-vue-elements.dev/vi/?ref=pug-lint) bọc chúng thành các
component có kiểu (`SButton`, `STextField`, `SModal`), và chúng dùng được trong template Pug như mọi
component Vue khác. Plugin này lint và sửa chúng mà không cần cấu hình thêm.

## Cài đặt {#setup}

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

Về script Polaris runtime và tuỳ chọn `isCustomElement` mà thẻ `s-*` cần, hãy làm theo
[phần Bắt đầu của polaris-vue-elements](https://polaris-vue-elements.dev/vi/guide/getting-started?ref=pug-lint).

## Trước và sau `eslint --fix` {#before-and-after-eslint-fix}

Một template có thụt lề, dấu nháy và khối attribute không nhất quán:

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

Sau `eslint --fix`:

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

- [`vue-pug/indent`](/vi/rules/indent), [`vue-pug/attribute-quotes`](/vi/rules/attribute-quotes),
  [`vue-pug/attribute-commas`](/vi/rules/attribute-commas),
  [`vue-pug/no-multi-spaces`](/vi/rules/no-multi-spaces) và
  [`vue-pug/attribute-parens-spacing`](/vi/rules/attribute-parens-spacing) đã sửa bố cục.
- [`vue-pug/prefer-shorthand`](/vi/rules/prefer-shorthand) đã biến `id="demo-modal"` thành
  `#demo-modal`; `command-for` của button vẫn mở được modal.
- `vue/v-slot-style` và `vue/attribute-hyphenation` của eslint-plugin-vue đã viết lại slot thành
  `#primary-action` và `commandFor` thành `command-for`, mà wrapper cũng chấp nhận.

Template sau khi sửa hiển thị giống hệt trong trình duyệt: `v-model` cập nhật, button mở modal,
và button Close nằm trong slot `primary-action` của modal.

## Đọc thêm {#further-reading}

- [Dùng template Pug](https://polaris-vue-elements.dev/vi/guide/pug?ref=pug-lint) trong tài liệu
  polaris-vue-elements: chuyển các ví dụ HTML sang Pug.
- [Rule vue/* trên Pug](./vue-rules): các rule của eslint-plugin-vue hoạt động thế nào trên template Pug.
