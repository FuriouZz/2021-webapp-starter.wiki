**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Example](#example)
- [Helpers](#helpers)
  - [Typescript](#typescript)
  - [Stylus](#stylus)
  - [HTML](#html)

### Description

See documentation [Asset-pipeline](https://github.com/wk-js/asset-pipeline/)

### Options

```ts
type Options = {
  assets: {
    pipeline: Pipeline,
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
    pipeline.resolve.output.set("dist")

    // Enable cache
    pipeline.cache.enabled = !config.env.server

    // Typescript
    const scripts = pipeline.source.add("app/scripts")
    scripts.file.add("main.ts", {
      output: { ext: ".js" },
      tag: 'entry:js', // This is a Webpack entry
    })

    // Views
    const views = pipeline.source.add("app/views")
    views.file.ignore("**/_*.html.ejs") // Ignore partials
    views.file.add("**/*.html.ejs", {
      output: { ext: "" }, // Remove .ejs
      cache: false,
      tag: 'entry:html' // This HTMLWebpackPlugin entry
    })

    // Stylus
    const styles = pipeline.source.add("app/styles")
    styles.file.add("common.styl", {
      output: { ext: ".css" },
      tag: 'entry:css' // This is a Webpack entry
    })

    // Assets
    const assets = pipeline.source.add("app/assets")
    assets.file.add("**/*", {
      baseDir: "assets", // Keep assets base directory
      tag: "asset",
    })
  },

// ...
```

### Helpers

AssetPipeline adds a couple of useful helpers to handle your assets in your code.

`asset_url`, `asset_path`, `asset_filter` will be transformed into a `require` call.

Major benefits are:
* Only required file goes to the output directory
* Use manifest key instead of a relative path
* Auto-completion

#### Typescript

You can use `require()` with a path relative to your file or `asset_url()` helper.

**Source**
```ts
// With helper
const flags = asset_url("flags.png")

// Without helper
const flags = require("../assets/flags.png")
```

**Compiled**
```ts
// With helper
const flags = "/assets/flags.png"

// Without helper
const flags = "/assets/flags.png"

```

For multiple files, use `asset_filter` helper is added.

**Source**
```ts
// Take every assets starting with "emojis/"
const emojis = asset_filter("emojis/")
```

**Compiled**
```ts
const emojis = {
  "emojis/emoji0.png": "/assets/emojis/emoji0.png",
  "emojis/emoji1.png": "/assets/emojis/emoji1.png",
  "emojis/emoji2.png": "/assets/emojis/emoji2.png",
}
```

Thanks to `require()` Webpack perform the file resolution and `file-loader` emit files to the output directory.

#### Stylus

You can use `url()` with a path relative to your file or `asset_url()` helper.

**Source**
```styl
html {
  // With helper
  background-image: asset_url("flags.png");

  // Without helper
  background-image: url("../assets/flags.png");
}
```

**Compiled**
```styl
html {
  // With helper
  background-image: url("/assets/flags.png");

  // Without helper
  background-image: url("/assets/flags.png");
}
```

Thanks to `css-loader` Webpack perform the file resolution and `file-loader` emit files to the output directory.

#### HTML

You can use `src` or any html source attribute with a path relative to your file or `asset_url()` helper provided by [EJS module](Module-EJS#default-helpers).

**Source**
```ejs
<!-- With helper -->
<img src="<%= asset_url("flags") %>">

<!-- Without helper -->
<img src="../assets/flags.png">
```

**Compiled**
```ejs
<!-- With helper -->
<img src="/assets/flags.png">

<!-- Without helper -->
<img src="/assets/flags.png">
```

Thanks to `html-loader` Webpack perform the file resolution and `file-loader` emit files to the output directory.
