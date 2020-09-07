**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)

### Description

This module enables you compile `.vue` files.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "vue": {
    "enabled": true,
    "path": "modules/vue",
    "dependencies": {
      "vue": "2.6.12",
      "vue-router": "^3.4.3"
    },
    "devDependencies": {
      "vue-loader": "15.9.3",
      "vue-template-compiler": "2.6.12"
    }
  }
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