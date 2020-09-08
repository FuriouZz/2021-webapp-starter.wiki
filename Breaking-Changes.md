- [`"@asset_url()"` and `"@asset_path()"` removed (removal)](#asset_url-and-asset_path-removed-removal)
- [Vue template resolve `src/href/...` attributes (changes)](#vue-template-resolve-srchref-attributes-changes)
- [Use `HTMLWebpackPlugin` to customize your html entry](#use-htmlwebpackplugin-to-customize-your-html-entry)
- [CSS files are emitted automatically](#css-files-are-emitted-automatically)

### `"@asset_url()"` and `"@asset_path()"` removed (removal)

`"@asset_url()"` and `"@asset_path()"` are replaced by `asset_url()` and `asset_path()` calls replaced into a `require()` call.


Before:
```ts
const flags = "@asset_url: flags.png"
```

After:
```ts
const flags = asset_url("flags.png")
```

Or you can directly use `require()`, but you must the relative path of the asset, not the key registered in `PAGE.ts`:

```ts
const flags = require("../assets/flags.png")
```

The advantage of `asset_url()` over `require()` is autocompletion.

### Vue template resolve `src/href/...` attributes (changes)

If you use `.vue` files, you can directly set `src` attribute to your image/video/audio and all media tags. `asset_url()` and `asset_path()` are not required in Vue template.

Before:
```html
<img :src="asset_url('assets/flags.png')">
```

After:
```html
<img src="flags.png">
```

### Use `HTMLWebpackPlugin` to customize your html entry

Check [html module](Module-HTML)

### CSS files are emitted automatically

If you have CSS imported from `main.ts`, a `main.css` will be generated. If you want to export a global `.css` file, add an entry to [asset-pipeline](Module-Asset-Pipeline) and it will be emitted into `bundle.css`.