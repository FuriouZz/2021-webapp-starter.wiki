**This module is added by default to the starter.**

With this module, you can compile your `js/ts` into `.js`.
Moreover, it exposes the Transformer API to create your own transformation.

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

The example below shows how we convert `asset_url` and `asset_path` call into an URL from the manifest of the `asset-pipeline`.

```ts
// This code
const flags_url = asset_url("flags.png")

// become this one
const flags_url = "./assets/flags.png"

// or this one if an host is given
const flags_url = "http://my.cdn.com/assets/flags.png"
```

This transform replace `asset_path()` and `asset_url()` calls to a `require()` one. With `require()`, Webpack resolve the path and emit the file if it exists otherwise it throws an error.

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

Has `asset_url` and `asset_path` does not exist, Typescript consider these calls as an error.
Thanks to `file-generator` module and `page-data` module, we generate these typings to fix the issue.

`scripts/generated/assets.d.ts`
```ts
import { PAGE } from "./PAGE.ts"

declare global {
  export function asset_path(key: keyof typeof PAGE["assets"]): string
  export function asset_url(key: keyof typeof PAGE["assets"]): string
}
```

Thanks to this typings and VSCode autocompletion, you can have the list of all the asset available.

`![]( data:image/png;base64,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)`