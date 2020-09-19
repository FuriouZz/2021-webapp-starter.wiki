- [Typescript `@asset_*:` transform replaced](#typescript-asset_-transform-replaced)
- [Typescript `@ejs:` transform replaced](#typescript-ejs-transform-replaced)

### Typescript `@asset_*:` transform replaced

`@asset_*` has been replaced by the `asset_*` transformer.

The `asset_*` call resolve the path then load the appropriate Webpack loader.

In our example, we resolve `app/assets/flags.png`, it will be resolved by the asset-pipeline and copied to `public/assets/flags.png`.

Now `asset_*` call will result into a require call.

**Source**
```ts
const flags = asset_url("flags.png")
```

**Compiled**
```ts
const flags = require("../assets/flags.png")
```

Thanks to `file-loader`, the `require` call will returns a string (the asset path) and will emit the file to the output directory.

For multiple `require`, a new `asset_filter` helper is added.

**Source**
```ts
const emojis = asset_filter("emojis/")
```

**Compiled**
```ts
const emojis = {
  "emojis/emoji0.png": require("../assets/emojis/emoji0.png"),
  "emojis/emoji1.png": require("../assets/emojis/emoji1.png"),
  "emojis/emoji2.png": require("../assets/emojis/emoji2.png"),
}
```

### Typescript `@ejs:` transform replaced

**Source**
```ts
const target = ejs("env.target")
```

**Compiled**
```ts
const target = "development"
```