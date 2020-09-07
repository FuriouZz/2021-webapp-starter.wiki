**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)
- [Example](#example)
- [Default `helpers`](#default-helpers)
- [Create a layout](#create-a-layout)
- [With `typescript` transformer](#with-typescript-transformer)

### Description

This module enables you compile `.ejs` files.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "ejs": {
    "enabled": true,
    "path": "modules/ejs",
    "devDependencies": {
      "@types/lodash.template": "4.4.6",
      "lodash.template": "4.5.0",
      "front-matter": "3.0.1"
    }
  }
```

### Options

```ts
type Options = {
  ejs: {
    imports: Record<string, any>,
    helpers: Record<string, any>,
    data: any,
  }
}
```

### Example

In this example, we expose `asset-pipeline` helpers and `env` variables:

```ts
  onModulesUpdate({ ejs, assets }) {
    // Add asset_path() helper
    ejs.helpers.asset_path = function () {
      const source_path = this.context.resourcePath
      return function (path: string, from?: string) {
        return assets.pipeline.resolve.getPath(path, { from: from || source_path })
      }
    }

    // Add asset_url() helper
    ejs.helpers.asset_url = function () {
      const source_path = this.context.resourcePath
      return function (path: string, from?: string) {
        return assets.pipeline.resolve.getUrl(path, { from: from || source_path })
      }
    }

    // Add environment variable
    ejs.data["env"] = {
      target: env.target,
      host: env.host,
    }
  }
```

Now you can use it

```ejs
<div>
  <%= env.target %>
  <%= env.host %>
  <img src="<%= asset_url("flags.png") %>">
</div>
```

### Default `helpers`

Three helpers are included:

* `<%= asset_path("myasset.jpg") %>` print relative asset path (eg.: "assets/myassets.jpg")
* `<%= asset_url("myasset.jpg") %>` print asset url if `host` is given (eg.: "https://mywebsite.com/assets/myassets.jpg")
* `<%= include("myasset.svg") %>` print the content of the file

Example with `include`

```html
<!-- layout.html.ejs -->
<div>
  <header>
    <%= include("_header.html.ejs") %>
  </header>
</div>

<!-- _header.html.ejs -->
<h1>Hello world</h1>
```

### Create a layout

The ejs loader support front-matter.

`_layout.html.ejs`
```html
<html>
  <head>
    <title>My Website - <%= title %></title>
  </head>
  <body class="page-<%= page %>">
    <%= content %>
  </body>
</html>
```

`index.html.ejs`
```html
title: Home
layout: _layout.html.ejs
---
<div class="<%= page %>">Welcome home</div>
```

```html
<html>
  <head>
    <title>My Website - Home</title>
  </head>
  <body class="page-index">
    <div class="index">Welcome home</div>
  </body>
</html>
```

### With `typescript` transformer

Thanks to the typescript, you can use the `@ejs:` transformation.

For example, this string:

```ts
const target = "@ejs: env.target"
```

will be rendered as below after compilation

```ts
const target = "development"
```

If I set `env.target = "release"` in my build config

```ts
const target = "release"
```

By default, these `env` is exposed:

```ts
const target = "@ejs: env.target"
const host = "@ejs: env.host"
const env = JSON.parse("@ejs: env")
```

You have access to helpers too.

```ts
const assets = JSON.parse("@ejs: include('myasset.svg')")
```
