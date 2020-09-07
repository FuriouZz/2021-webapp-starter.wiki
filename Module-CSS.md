**This module is optional.**

- [Description](#description)
- [Setup](#setup)

### Description

This module enables you compile `.styl` files.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "css": {
    "enabled": true,
    "path": "modules/css",
    "devDependencies": {
      "css-loader": "4.2.2",
      "extract-css-chunks-webpack-plugin": "^4.7.5"
    }
  }
```