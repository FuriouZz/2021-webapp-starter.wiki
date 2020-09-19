It needs an `Options` type and to be declared at `config/modules/my-module/module.ts`

## Update `config/modules.jsonc`

```jsonc
  // ...

  "my-module": {
    // Enable your modue
    "enabled": true,

    // Set the path
    "path": "modules/my-module",

    // Add needed package
    "dependencies": {},

    // Add needed development packages
    "devDependencies": {},

    // This module can be enabled only if required module are enabled
    "require": [],

    // This module can override some module when enabled
    "override": {}
  }

  // ...
```

## Create your module

Create `config/modules/my-module/module.ts`

```ts
import { WK } from "../../types"

export type Options = {
  myModule: {}
}

export const Hooks: WK.ModuleHooks<Options> = {

  // First hook executed to create the option objectS
  options() {
    return {
      myModule: {}
    }
  },

  // Hook executed after options created
  // onModulesUpdate(config) {}

  // Hook executed after options created
  // afterModulesUpdate(config) {}

  // Hook executed after modules edited
  // onEnvUpdate(config) {}

  // Hook executed after modules edited
  // afterEnvUpdate(config) {}

  // Hook executed after asset-pipeline created
  // onAssetsUpdate(config) {}

  // Hook executed after asset-pipeline created
  // afterAssetsUpdate(config) {}

  // Hook executed right after webpack configuration is created
  // onWebpackUpdate(config) {}

  // Hook executed right after webpack configuration is created
  // afterWebpackUpdate(config) {}

}
```