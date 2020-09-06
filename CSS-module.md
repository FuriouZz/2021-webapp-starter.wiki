**This module is optional.**

- [Setup](#setup)

### Setup

This module enables you compile `.styl` files.

Go to `config/modules.ts` and add these lines:

```ts
  "css": {
    enabled: true,
    path: "modules/css",
    devDependencies: {
      "css-loader": "4.2.2",
      "extract-css-chunks-webpack-plugin": "^4.7.5"
    }
  },
```