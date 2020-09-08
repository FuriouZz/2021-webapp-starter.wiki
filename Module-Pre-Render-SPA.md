**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)
- [Example](#example)

### Description

This module enables you to pre-render your page.

Read the [PreRenderSpaPlugin](https://github.com/chrisvfritz/prerender-spa-plugin) documentation for more information.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "pre-render-spa": {
    "enabled": true,
    "path": "modules/pre-render-spa",
    "devDependencies": {
      "prerender-spa-plugin": "3.4.0"
    }
  }
```

### Options

```ts
type Options = {
  preRenderSPA: {
    // Enable module
    enabled: boolean,

    // The path your rendered app should be output to. (Defaults to assets.resolve.output())
    outputDir?: string

    // The location of index.html
    indexPath?: string

    // Routes to render
    routes: string[],

    /**
     * Allows you to customize the HTML and output path before
     * writing the rendered contents to a file.
     * renderedRoute can be modified and it or an equivelant should be returned.
     */
    postProcess?: (renderedRoute: RenderedRoute) => RenderedRoute

    // Uses html-minifier (https://github.com/kangax/html-minifier)
    // To minify the resulting HTML.
    // Option reference: https://github.com/kangax/html-minifier#options-quick-reference
    minify?: {
      collapseBooleanAttributes: boolean,
      collapseWhitespace: boolean,
      decodeEntities: boolean,
      keepClosingSlash: boolean,
      sortAttributes: boolean
    },

    // Server configuration options.
    server?: {
      // Normally a free port is autodetected, but feel free to set this if needed.
      port: number

      // Proxy configuration. Has the same signature as webpack-dev-server
      proxy: any
    },

    renderer: {
      // The number of routes allowed to be rendered at the same time. Useful for breaking down massive batches of routes into smaller chunks. (Default: 0)
      maxConcurrentRoutes?: number
      // An object to inject into the global scope of the rendered page before it finishes loading. Must be JSON.stringifiy-able. The property injected to is window['__PRERENDER_INJECTED'] by default.
      inject?: any
      // The property to mount inject to during rendering. (Default: __PRERENDER_INJECTED)
      injectProperty?: string
      // Wait to render until the specified event is fired on the document. (You can fire an event like so: document.dispatchEvent(new Event('custom-render-trigger'))
      renderAfterDocumentEvent?: string
      // Wait to render until the specified element is detected using document.querySelector
      renderAfterElementExists?: string
      // Wait to render until a certain amount of time has passed.
      renderAfterTime?: number
      // Automatically block any third-party requests. (This can make your pages load faster by not loading non-essential scripts, styles, or fonts.) (Default: false)
      skipThirdPartyRequests?: boolean
      // Allows you to provide a custom console.* handler for pages. Argument one to your function is the route being rendered, argument two is the Puppeteer ConsoleMessage object.
      consoleHandler?: () => {}
    }
  }
}
```

### Example

```ts
export default CreateWebpackConfig({

  onModulesUpdate({ assets, preRenderSPA, env }) {
    preRenderSPA.enabled = !env.server
    preRenderSPA.routes.push('/hello', '/hola')

    // If you get path issues, do not forget to set the host 
    // assets.pipeline.resolve.host = "/"
  },

  // ...

  onWebpackUpdate({ webpack, env }) {
    if (env.server) {
      // Do not forget to enable historyApiFallback with VueRouter.mode = "history"
      webpack.devServer.historyApiFallback = true
    }
  }

})
```