- [`@asset_*:` and `@ejs:` transform replaced](#asset_-transform-removed)
  - [Typescript changes](#typescript-changes)

### `@asset_*:` and `@ejs:` transform replaced

`@asset_*` has been replaced by the `asset_*` transformer.

The `asset_*` call resolve the path then load the appropriate Webpack loader.

In our example, we resolve `app/assets/flags.png`, it will be resolved by the asset-pipeline and copied to `public/assets/flags.png`.

#### Typescript changes

**Before**
```ts
const flags = "@asset_url: flags.png"
```

**After**
```ts
const flags = asset_url("flags.png")
```

**After compilation**
```ts
const flags = "/assets/flags.png"
```

Same for `ejs()`

**Before**
```ts
const target = "@ejs: env.target"
```

**After**
```ts
const target = ejs("env.target")
```

**After compilation**
```ts
const target = "development"
```