**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)
- [Example](#example)
- [CSS Modules](#css-modules)
- [Create an entrypoint](#create-an-entrypoint)

### Description

This module enables you compile `.styl` files.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "css": {
    "enabled": true,
    "path": "modules/css",
    "devDependencies": {
      "css-loader": "4.2.2",
      "extract-css-chunks-webpack-plugin": "^4.7.5"
    }
  }
```


### Options

```ts
type Options = {
  css: {
    modules: boolean | ModuleMode | ModuleOptions
  }
}

type ModuleMode = "local" | "global" | "pure"

type ModuleOptions = {
  compileType: "module" | "icss", // (Default: "module")
  mode: ModuleMode,
  auto: boolean,
  exportGlobals: boolean,
  localIdentName: string, // (eg.: "[path][name]__[local]--[hash:base64:5]")
  context: string,
  localIdentHashPrefix: string, // (eg.: "my-custom-hash")
  namedExport: boolean,
  exportLocalsConvention: "camelCase" | "asIs" | "camelCaseOnly" | "dashes" | "dashesOnly",
  exportOnlyLocals: boolean,
}
```

### Example

In this example, if you import a CSS file into your script, a css file will be automatically generated. If your script name is `main.ts`, the output is `main.css`.

**subtitle.css**

```css
.subtitle {
  color: red;
}
```

**main.ts**

```ts
import "./subtitle.css"

function main() {

}

main()
```

### CSS Modules

If you have enabled `css.modules = true` or set some options you can use [CSS Module feature](https://github.com/webpack-contrib/css-loader#modules) from css-loader.

**subtitle.css**

```css
:local(.subtitle) {
  color: red;
}
```

**main.ts**

```ts
import css from "./subtitle.css"

function main() {
  document.querySelector("h2").classList.add(css.subtitle)
}

main()
```

### Create an entrypoint

You can add css files as a Webpack entrypoint. You need to specify the tag `entry:css`.

```ts
export default CreateWebpackConfig({

  onAssetsUpdate(config) {

    const styles = pipeline.source.add("app/styles")
    styles.file.add("**/*.css", {
      cache: config.env.cache,
      tag: "entry:css"
    })

  }

})
```