**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)

### Description

This module enables you compile `.vue` files.

### Setup

Go to `config/modules.ts` and add these lines:

```ts
  "vue": {
    enabled: true,
    path: "modules/vue",
    dependencies: {
      "vue": "2.6.12",
    },
    devDependencies: {
      "vue-loader": "15.9.3",
      "vue-template-compiler": "2.6.12"
    },
  },
```

### Options

```ts
type Options = {
  vue: {
    shadowMode: boolean,
    productionMode: boolean
  }
}
```