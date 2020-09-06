**This module is added by default.**

- [Description](#description)
- [Options](#options)

### Description

TODO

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