**This module is added by default.**

- [Setup](#setup)
- [Options](#options)

### Setup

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