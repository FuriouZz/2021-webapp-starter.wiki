- [`asset_url` and `asset_path` removed](#asset_url-and-asset_path-removed)
  - [Stylus change](#stylus-change)
  - [Javascript/Typescript change](#javascripttypescript-change)
- [Vue template resolve `src/href/...` attributes](#vue-template-resolve-srchref-attributes)

### `asset_url` and `asset_path` removed

You do not need to call `asset_url` or `asset_path` anymore. You have to set the asset path relative to your file. If these example we got `app/scripts/main.ts` and `app/assets/flags.png` files.

#### Stylus change

`url()` are resolved by [css-loader](https://github.com/webpack-contrib/css-loader).

**Before**
```stylus
.image {
  background-image: asset_url("flags.png");
}
```

**After**
```stylus
.image {
  background-image: url("../assets/flags.png");
}
```

#### Javascript/Typescript change

`require()` are resolved by [file-loader](https://github.com/webpack-contrib/file-loader).

**Before**
```ts
const flags = "@asset_url: flags.png"
```

**After**
```ts
// This require returns a string at compilation
const flags = require("../assets/flags.png")
```

In Typescript, it still exists transformers with the advantage of VSCode auto-completion.

This code :

```ts
const flags = asset_url("flags.png")
```

is translated to :

```ts
const flags = require("../assets/flags.png")
```

### Vue template resolve `src/href/...` attributes

If you use `.vue` files, you can directly set `src` attribute to your image/video/audio and all media tags. `asset_url()` and `asset_path()` are not required in Vue template. `src` resolution is only done by `vue-loader`.

**Before**
```html
<img :src="asset_url('flags.png')">
```

**After**
```html
<img src="../assets/flags.png">
```