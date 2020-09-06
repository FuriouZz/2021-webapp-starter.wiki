**This module is added by default to the starter.**

This module generate files. By default the `output` is `scripts/generated`.

Options available:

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

Here an example of how we declare `asset_path` and `asset_url` function globally.

```ts
// ...

  modules(config) {
    config.generate.files.push({
      filename: "assets.d.ts",
      content() {
        let content = ""
        content += `import { PAGE } from "./${basename(config.pageData.filename, extname(config.pageData.filename))}"\n`
        content += `declare global {\n`
        content += `  export function asset_path(key: keyof typeof PAGE["assets"]): string\n`
        content += `  export function asset_url(key: keyof typeof PAGE["assets"]): string\n`
        content += `}\n`
        return content
      }
    })
  }

// ...
```
