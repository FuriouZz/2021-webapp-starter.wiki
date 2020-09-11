- [`@asset_*` transform removed](#asset_-transform-removed)
  - [Typescript changes](#typescript-changes)
  - [Stylus changes](#stylus-changes)
  - [HTML changes](#html-changes)

### `@asset_*` transform removed

`@asset_*` has been removed. Prefer the `asset_*` transformer.

The `asset_*` call resolve the path then load the appropriate Webpack loader.

In our example, we resolve `app/assets/flags.png`, it will be processed by `file-loader` and copied to `public/assets/flags.png`.

#### Typescript changes

**Before**
```ts
const flags = "@asset_url: flags.png"
```

**After**
```ts
// It returns a string at compilation
const flags = asset_url("flags.png")
```

`asset_*` are replaced by a `require()` call.

```ts
// It returns a string at compilation
const flags = require("../assets/flags.png")
```

#### Stylus changes

`url()` are resolved by [css-loader](https://github.com/webpack-contrib/css-loader).

**You can use:**
```stylus
.image {
  background-image: asset_url("flags.png");
}
```

**Or:**
```stylus
.image {
  background-image: url("../assets/flags.png");
}
```

#### HTML changes

Enable the ejs module to access `asset_*` helpers

**You can use:**
```html
<img src="<%= asset_url('flags.png') %>">
```