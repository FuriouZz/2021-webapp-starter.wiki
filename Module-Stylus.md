**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [More information](#more-information)

### Description

This module enables you compile `.styl` files.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "stylus": {
    "enabled": true,
    "path": "modules/stylus",
    "devDependencies": {
      "@types/stylus": "^0.48.33",
      "stylus": "^0.54.8",
      "stylus-loader": "^3.0.2",
      "css-loader": "4.2.2",
      "extract-css-chunks-webpack-plugin": "^4.7.5"
    }
  }
```

### More information

This module share the same options as [CSS module](Module-CSS) but under the `stylus` configuration name.

For more information, read the [CSS module documentation](Module-CSS).