**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Create an entrypoint](#create-an-entrypoint)
- [Transformer example](#transformer-example)

### Description

With this module, you can compile your `js/ts` into `.js`.
Moreover, it exposes the Transformer API to create your own transformation.

### Options

```ts
type Options = {
  typescript: {
    /**
     * "default" - Only use ts-loader (default value)
     * "transpile" - Transpile typescript code, but does not type check. This option speed up build time
     * "fast" - Transpile typescript code and use fork-ts-checker-webpack-plugin for type-checking
     */
    build: "default" | "transpile" | "fast",

    // You have a access to the Transformer API and create your own node like "asset_path()" or "asset_url()" transformation.
    visitors: Visitor[]
  }
}

type Visitor = (node: ts.Node, factory: ts.NodeFactory) => ts.Node | undefined
```

### Create an entrypoint

```ts
export default CreateWebpackConfig({

  onAssetsUpdate(config) {

    const styles = pipeline.source.add("app/scripts")
    views.file.add("main.ts", {
      cache: false,
      tag: "entry:js"
    })

  }

})
```

### Transformer example

The example below shows how we convert `asset_url()` and `asset_path()` call into an URL from the manifest of the `asset-pipeline`.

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

  onModulesUpdate({ typescript, ejs, assets }) {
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