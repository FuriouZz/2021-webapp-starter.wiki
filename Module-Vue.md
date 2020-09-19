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
      "vue": "^3.0.0",
       "vue-router": "^4.0.0-beta.10"
    }
  }
```

### Options

```ts
type Options = {}
```