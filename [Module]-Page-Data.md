**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Example](#example)

### Description

This module append data to `PAGE` variable. This module works with `file-generator` to create `scripts/generated/PAGE.ts`.

### Options

```ts
type Options = {
  pageData: {
    filename: string,
    datas: PageDataFunction[]
  }
}

type PageDataFunction = (data: Record<string, any>, config: WK.ProjectConfig) => Promise<void>
```

### Example

The example below shows how the manifest of the `asset-pipeline` is exposed.

```ts
// ...

  onModulesUpdate({ assets }) {
    config.pageData.datas.push(async (data) => {
      assets.pipeline.fetch(true)
      const entries = Object.entries(assets.pipeline.manifest.export("output_key"))
      const outputs: Record<string, { path: string, url: string }> = {}
      for (const [key, value] of entries) {
        outputs[key] = value.output
      }
      data["assets"] = outputs
    })
  }

// ...
```
