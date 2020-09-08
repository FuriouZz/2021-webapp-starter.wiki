**This module is added by default.**

- [Description](#description)
- [Options](#options)
- [Create an entrypoint](#create-an-entrypoint)

### Description

This module handles every entry with `tag: "html"`. It takes care to inject scripts and styles for you and a couple more things. If you want to resolve URLs, replace your `.html` file to `.ejs` file and `<%= asset_path(key) %>` or `<%= asset_url(key) %>`.

Read the documentation of [HTMLWebpackPlugin](https://github.com/jantimon/html-webpack-plugin)

### Options

```ts
type Options = {
  html: {
    configure?: (input: string, options: HTMLWebpackPluginOptions) => HTMLWebpackPluginOptions
  }
}

type HTMLWebpackPluginOptions ={
  /**
   * Emit the file only if it was changed.
   * @default true
   */
  cache: boolean;
  /**
   * List all entries which should be injected
   */
  chunks: "all" | string[];
  /**
   * Allows to control how chunks should be sorted before they are included to the html.
   * @default 'auto'
   */
  chunksSortMode:
    | "auto"
    | "manual"
    | (((entryNameA: string, entryNameB: string) => number));
  /**
   * List all entries which should not be injected
   */
  excludeChunks: string[];
  /**
   * Path to the favicon icon
   */
  favicon: false | string;
  /**
   * The file to write the HTML to.
   * Supports subdirectories eg: `assets/admin.html`
   * @default 'index.html'
   */
  filename: string;
  /**
   * If `true` then append a unique `webpack` compilation hash to all included scripts and CSS files.
   * This is useful for cache busting
   */
  hash: boolean;
  /**
   * Inject all assets into the given `template` or `templateContent`.
   */
  inject:
    | false // Don't inject scripts
    | true // Inject scripts into body
    | "body" // Inject scripts into body
    | "head" // Inject scripts into head
  /**
   * Set up script loading
   * blocking will result in <script src="..."></script>
   * defer will result in <script defer src="..."></script>
   *
   * @default 'blocking'
   */
  scriptLoading:
    | "blocking"
    | "defer"
  /**
   * Inject meta tags
   */
  meta:
    | false // Disable injection
    | {
        [name: string]:
          | string
          | false // name content pair e.g. {viewport: 'width=device-width, initial-scale=1, shrink-to-fit=no'}`
          | { [attributeName: string]: string | boolean }; // custom properties e.g. { name:"viewport" content:"width=500, initial-scale=1" }
      };
  /**
   * HTML Minification options accepts the following values:
   * - Set to `false` to disable minifcation
   * - Set to `'auto'` to enable minifcation only for production mode
   * - Set to custom minification according to
   * {@link https://github.com/kangax/html-minifier#options-quick-reference}
   */
  minify: 'auto' | boolean | MinifyOptions;
  /**
   * Render errors into the HTML page
   */
  showErrors: boolean;
  /**
   * The `webpack` require path to the template.
   * @see https://github.com/jantimon/html-webpack-plugin/blob/master/docs/template-option.md
   */
  template: string;
  /**
   * Allow to use a html string instead of reading from a file
   */
  templateContent:
    | false // Use the template option instead to load a file
    | string
    | ((templateParameters: { [option: string]: any }) => (string | Promise<string>))
    | Promise<string>;
  /**
   * Allows to overwrite the parameters used in the template
   */
  templateParameters:
    | false // Pass an empty object to the template function
    | ((
        compilation: any,
        assets: {
          publicPath: string;
          js: Array<string>;
          css: Array<string>;
          manifest?: string;
          favicon?: string;
        },
        assetTags: {
          headTags: HtmlTagObject[];
          bodyTags: HtmlTagObject[];
        },
        options: ProcessedOptions
      ) => { [option: string]: any } | Promise<{ [option: string]: any }>)
    | { [option: string]: any };
  /**
   * The title to use for the generated HTML document
   */
  title: string;
  /**
   * Enforce self closing tags e.g. <link />
   */
  xhtml: boolean;
  /**
   * In addition to the options actually used by this plugin, you can use this hash to pass arbitrary data through
   * to your template.
   */
  [option: string]: any;
}
```

### Create an entrypoint

To use your HTML file as an entrypoint, you need to specify the tag `entry:html`.

```ts
export default CreateWebpackConfig({

  onAssetsUpdate(config) {

    const styles = pipeline.source.add("app/views")
    views.file.add("**/*.html", {
      cache: false,
      tag: "entry:html"
    })

  }

})
```

As your HTML file is a template of HTMLWebpackPlugin, `<script>` and `<link>` will be automatically added.

See [HTMLWebpackPlugin documentation](https://github.com/jantimon/html-webpack-plugin).