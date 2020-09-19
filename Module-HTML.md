**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)

### Description

This module enables file resolution via `src` attributes. This module will override `modules/html/module-raw.ts`.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "html": {
    "enabled": true,
    "priority": 1,
    "path": "modules/html/module-resolver.ts",
    "devDependencies": {
      "file-loader": "^6.1.0",
      "extract-loader": "^5.1.0",
      "html-loader": "^1.3.0"
    }
  },
```

### Options

```ts
type Options = {}
```