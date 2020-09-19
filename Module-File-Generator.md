**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Example](#example)

### Description

This module generate files. By default the `output` is `scripts/generated`.
Files are generated before Webpack compilation.

### Options

```ts
type Options = {
  generate: {
    output: string,
    files: FileData[]
  }
}

type FileData = {
  filename: string,
  content: () => Promise<string> | string
}
```

### Example

Here an example of how we declare `asset_path` and `asset_url` function globally.

```ts
// ...

  onModulesUpdate(config) {
    config.generate.files.push({
      filename: "assets.d.ts",
      content() {
        let content = ""
        content += `import { PAGE } from "./${basename(config.pageData.filename, extname(config.pageData.filename))}"\n`
        content += `declare global {\n`
        content += `  export function asset_path(key: keyof typeof PAGE["assets"]): string\n`
        content += `  export function asset_url(key: keyof typeof PAGE["assets"]): string\n`
        content += `  export function asset_filter(key: string): string\n`
        content += `}\n`
        return content
      }
    })
  }

// ...
```
