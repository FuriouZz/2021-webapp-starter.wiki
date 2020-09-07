A module has the same hooks like a module.

Open your `config/build.ts` file

```ts
import { CreateWebpackConfig } from "./workflow/build";

export default CreateWebpackConfig({

  // With this hook, you can override env variable
  onEnvUpdate({ env, modules }) {
    env.watch = true
  },

  // You can override env after all modules passed
  // afterEvenUpdate() {}

  // With this hook, you can override module options
  onModulesUpdate({ env, modules }) {
    modules.typescript.build = "fast"
    modules.i18n.tables["i18n"] = {
      appId: process.env['AIRTABLE_APP_ID'],
      view: "All",
      tabs: [ "I18n" ],
      flatten: true,
    }
  },

  // You can override modules after all modules passed
  // afterModulesUpdate() {}

  // With this hook, you set your file entries and assets to resolve and copy
  onAssetsUpdate({ env, modules, pipeline, mainSource }) {
    // Change output
    pipeline.resolve.output("public")

    // Typescript
    const script = pipeline.source.add("app/scripts")
    script.file.add("main.ts", {
      output: { ext: ".js" },
      cache: env.cache,
      tag: 'entry',
    })

    // Styles
    const styles = pipeline.source.add("app/styles")
    styles.file.add("main.styl", {
      output: { ext: ".css" },
      cache: env.cache,
      tag: 'entry'
    })

    // Views
    const views = pipeline.source.add("app/views")
    views.file.ignore(`**/_*.ejs`) // Ignore partials
    views.file.add("**/*.ejs", {
      output: { ext: ".html" },
      cache: false,
      tag: 'html'
    })

    // Assets
    const assets = pipeline.source.add("app/assets")
    assets.file.add("**/*", {
      output: { dir: "assets/#{output.dir}" },
      cache: env.cache ? {
        dir: "assets/#{output.dir}",
        name: "#{output.name}-#{output.hash}",
      } : false,
      tag: "asset",
    })
  },

  // You can override assets after all modules passed
  // afterAssetsUpdate() {}

  // You can override webpack configuration
  onWebpackUpdate({ env, modules, pipeline, mainSource, webpack }) {
    webpack.mode = "production"
  },

  // You can override webpack configuration after all modules passed
  // afterWebpackUpdate() {}

})
```

Like a module, you can have an option object

```ts
import { CreateWebpackConfig } from "./workflow/build";

type Option = {
  myBuildOptions: {}
}

export default CreateWebpackConfig<Option>({

  options() {
    return {
      myBuildOptions: {}
    }
  },

  onModulesUpdate({ myBuildOptions }) {
    console.log(myBuildOptions)
  }

})
```