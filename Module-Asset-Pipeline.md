**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Example](#example)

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

### Example

```ts
// ...

  onAssetsUpdate(config) {
    const { pipeline } = config.assets

    // Change output
    pipeline.resolve.output("dist")

    // Typescript
    const scripts = pipeline.source.add("app/scripts")
    scripts.file.add("main.ts", {
      output: { ext: ".js" },
      cache: config.env.cache,
      tag: 'entry:js', // This is a Webpack entry
    })

    // Views
    const views = pipeline.source.add("app/views")
    views.file.ignore("**/_*.ejs") // Ignore partials
    views.file.add("**/*.ejs", {
      output: { ext: ".html" },
      cache: false,
      tag: 'entry:html' // This HTMLWebpackPlugin entry
    })

    // Stylus
    const styles = pipeline.source.add("app/styles")
    styles.file.add("common.styl", {
      output: { ext: ".css" },
      cache: config.env.cache,
      tag: 'entry:css' // This is a Webpack entry
    })

    // Assets
    const assets = pipeline.source.add("app/assets")
    assets.file.add("**/*", {
      output: { dir: "assets/#{output.dir}" },
      cache: config.env.cache ? {
        dir: "assets/#{output.dir}",
        name: "#{output.name}-#{output.hash}",
      } : false,
      tag: "asset",
    })
  },

// ...
```