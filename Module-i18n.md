**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)
- [Example](#example)

### Description

This module enables you import data from an Airtable, generally locale data for internalization.

### Setup

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "i18n": {
    "enabled": true,
    "path": "modules/i18n",
    "devDependencies": {
      "@types/airtable": "^0.5.6",
      "airtable": "^0.7.2",
      "kramed": "^0.5.6"
    }
  }
```

### Options

```ts
type Options = {
  i18n: {
    // Airtable API key
    apiKey: string,

    // Fetch locales remotely
    fetch: boolean

    // List of tables to fetch
    tables: Record<string, Table>

    // List of locales fetched
    locales: Record<string, Data>
  }
}

type Data = {
  [key: string]: Record<string, string> | Record<string, Record<string, string>>
}

type Table = {
  // App ID of the table
  appId: string,

  // Set one or more tabs
  tabs: string[],

  // Table view (must be the same for all tabs)
  view: string,

  // Key colum (must be the same for all tabs)
  key?: string,

  // Category colum (must be the same for all tabs)
  category?: string,

  // If you want to emit a json file
  output?: string,

  // Columns to ignore
  ignoreColumns?: string[],

  // Flatten data or not
  flatten?: boolean
}
```

### Example

Here an example with few entries and below the json rendered.

| key   | category | description              | en-gb    | fr-fr     |
| ----- | -------- | ------------------------ | -------- | --------- |
| title | metadata | The title of the website | My title | Mon titre |
| lang  | metadata |                          | en-gb    | fr-fr     |
| year  | footer   |                          | 2021     | 2021      |

```ts
// ...
  onModulesUpdate({ i18n }) {
    i18n.apiKey = process.env["AIRTABLE_API_KEY"]
    i18n.tables["demo"] = {
      appId: process.env["AIRTABLE_APP_ID"],
      tabs: [ "Demo" ],
      view: "Raw",
      key: "key", // By default is added to the ignoreColumns field
      category: "category", // By default is added to the ignoreColumns field
      ignoreColumns: [ "description" ]
    }
  }
// ...
```

```ts
// flatten: true
{
  "demo": {
    "en-gb": {
      "metadata.title": "My title",
      "metadata.lang": "en-gb",
      "footer.year": "2021"
    },
    "fr-fr": {
      "metadata.title": "Mon titre",
      "metadata.lang": "fr-fr",
      "footer.year": "2021"
    }
  }
}

// flatten: false
{
  "demo": {
    "en-gb": {
      "metadata": {
        "title": "My title",
        "lang": "en-gb",
      },
      "footer": {
        "year": "2021"
      }
    },
    "fr-fr": {
      "metadata": {
        "title": "Mon titre",
        "lang": "fr-fr",
      },
      "footer": {
        "year": "2021"
      }
    }
  }
}
```