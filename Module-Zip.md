**This module is optional.**

- [Description](#description)
- [Setup](#setup)

### Description

This module enables you to make a zip of your bundle after compilation.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "zip": {
    "enabled": true,
    "path": "modules/zip",
    "devDependencies": {
      "jszip": "^3.5.0"
    }
  }
```

Options available:

```ts
type Options = {
  zip: {
    // Enable zip at the end of webpack compilation (Default: false)
    enabled: boolean,

    // File/directory pattern to exclude
    exclude?: string[],
  }
}
```
