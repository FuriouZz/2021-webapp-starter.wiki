**This module is optional.**

- [Setup](#setup)

### Setup

This module enables you to make a zip of your bundle after compilation.

Go to `config/modules.ts` and add these lines:

```ts
  "zip": {
    enabled: true,
    path: "modules/zip",
    devDependencies: {
      "jszip": "^3.5.0",
    }
  },
```

Options available:

```ts
type Options = {
  zip: {
    // Enable zip at the end of webpack compilation
    enabled: boolean,

    // File/directory pattern to exclude
    exclude?: string[],
  }
}
```
