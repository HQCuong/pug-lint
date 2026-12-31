# eslint-plugin-pug-vue

## 0.2.2

### Patch Changes

- e86b599: Regenerate the eslint-plugin-vue compatibility table against eslint-plugin-vue 10.14.0, which adds `vue/no-dollar-el` (untested on Pug templates).

## 0.2.1

### Patch Changes

- 598a92a: Regenerate the eslint-plugin-vue compatibility table against eslint-plugin-vue 10.13.0, which adds `vue/no-deprecated-html-elements` (untested on Pug templates).

## 0.2.0

### Minor Changes

- 80931b9: Drop Node.js 20 support. Both packages now require Node.js `^22.13.0 || >=24`.

### Patch Changes

- Updated dependencies [80931b9]
  - pug-lint-parser@0.2.0

## 0.1.1

### Patch Changes

- 0538d5d: Keep parsing and the fix guard linear on long runs of spaces, tabs or dashes. A code line with a very long run of blanks made `fingerprint` (and so every fix check) quadratic: 80,000 tabs took about 4 seconds.
- Updated dependencies [0538d5d]
  - pug-lint-parser@0.1.1

## 0.1.0

### Minor Changes

- 4987adc: First release.

### Patch Changes

- Updated dependencies [4987adc]
  - pug-lint-parser@0.1.0
