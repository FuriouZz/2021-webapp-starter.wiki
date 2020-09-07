**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)
- [Example](#example)

### Description

This module manage configuration by target. By default, the target is `development`.
You can override every module configuration from an `.yml` file.

By default, targets path is `config/targets/`.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "targets": {
    "enabled": true,
    "path": "modules/targets",
    "devDependencies": {
      "js-yaml": "3.13.1"
    }
  }
```

### Options

```ts
type Options = {
  targets: {
    path: string
  }
}
```

### Example

`config/targets/development.yml`
```yml
# Here, I override env options
env:
  # Override target
  target: development

  # Enable watch mode
  watch: false

  # Reload page on change
  reload: true

  # Enable js/css compress
  compress: false

  # Host prefix (take care to end your path with your slash "/")
  host: ''

  # Enable https
  https: false

  # Enable cache-break
  cache: false

  # Build output
  output: public

# Here, I override i18n options
i18n:
  # You have access to process.env with ENV object
  apiKey: ${ENV['AIRTABLE_API_KEY']}
  tables:
    i18n:
      appId: ${ENV['AIRTABLE_APP_ID']}
      tabs: [ I18n ]
      view: All
```

`config/targets/release.yml`
```yml
# Extend another environment file
extend: development.yml

# Here, I override env options
env:
  # Enable watch mode
  watch: false

  # Reload page on change
  reload: false

  # Enable js/css compress
  compress: true

  # Enable cache-break
  cache: true

  # Build output
  output: release
```