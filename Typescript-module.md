This module enables you compile `js/ts` files. It exposes the Transformer API to create your own transformation.

Options available:

```ts
type Options = {
  typescript: {
    /**
     * "default" - Only use ts-loader (default value)
     * "transpile" - Transpile typescript code, but does not type check. This option speed up build time
     * "fast" - Transpile typescript code and use fork-ts-checker-webpack-plugin for type-checking
     */
    build: "default" | "transpile" | "fast",

    // You have a access to the transformer and create your own node like the string "@ejs:", "@asset_path:" or "@asset_url:"
    visitors: Visitor[]
  }
}

type Visitor = (node: ts.Node, factory: ts.NodeFactory) => ts.Node | undefined
```

Example from `asset-pipeline` module:

```ts
// ...

  modules({ typescript, ejs, assets }) {
    typescript.visitors.push((node, factory) => {
      if (ts.isCallExpression(node) && /asset_(url|path)/.test(node.expression.getText()) && node.arguments.length === 1) {
        const { pipeline } = assets
        const arg0 = node.arguments[0]

        // StringLiteral = "flags.png" | 'flags.png' (accepted)
        // NoSubstitutionTemplateLiteral = `flags.png` (accepted)
        // TemplateLiteral = `flags.${extension}` (rejected)
        // BinaryExpression = "flags" + extension | 'flags' + extension | `flags` + extension (rejected)
        const isStringLiteral = ts.isStringLiteral(arg0) || ts.isNoSubstitutionTemplateLiteral(arg0)
        if (!isStringLiteral) return node

        let path = (arg0 as ts.StringLiteral | ts.NoSubstitutionTemplateLiteral).text.trim()
        const fileName = node.getSourceFile().fileName

        // Check if the asset exist in asset-pipeline
        const asset = pipeline.manifest.get(path)

        // If the asset does not exist, return given path
        if (!asset) return ts.createStringLiteral(path)
        const source = pipeline.source.get(asset.source.uuid)

        // If the source does not exist, return given path
        if (!source) return ts.createStringLiteral(path)

        // Else replace asset_path()/asset_url() by require() and file-loader do the rest
        path = relative(dirname(fileName), source.fullpath.join(path).raw())
        const id = factory.createIdentifier("require")
        const lit = ts.createStringLiteral(path)
        return factory.createCallExpression(id, [], [lit])
      }

      return node
    })
  }

// ...
```

Now this code :

`main.ts`
```ts
const target = "@ejs: env.target";
```

will render this one

`main.js`
```ts
const target = "development";
```

## `asset-pipeline` module (default module)

Options available:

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

## `file-generator` module (default module)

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

Example from `asset-pipeline` module:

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
