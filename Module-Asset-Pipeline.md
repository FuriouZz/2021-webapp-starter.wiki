**This module is added by default.**

- [Description](#description)
- [Options](#options)

### Description

TODO

See documentation [Asset-pipeline](https://github.com/wk-js/asset-pipeline/tree/v3)

### Options

```ts
type Options = {
  assets: {
    pipeline: Pipeline,
    appSource: Source,
    rules: {
      file: RuleSetConditions,
      raw: RuleSetConditions,
    }
  }
}

type RuleSetConditions = string | RegExp | ((path: string) => boolean)
```