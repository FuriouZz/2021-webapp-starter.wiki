**This module is optional.**

- [Description](#description)
- [Setup](#setup)
- [Options](#options)

### Description

This module enables you gzip and upload to an S3 bucket. **This module was only tested on OSX.**

### Setup

`aws-cli` command line is required.

Go to `config/modules.jsonc` and add these lines:

```jsonc
  "aws": {
    "enabled": true,
    "path": "modules/aws"
  }
```

### Options

```ts
type Options = {
  aws: {
    // Enable deployment after compilation (Default: false)
    enabled: boolean

    // Does not execute any command, only prints
    debug?: boolean

    // AWS things
    profile?: string
    region?: string
    bucket: string
    cloudfront?: InvalidationOption
    exceptions?: Record<string, ObjectDescription>
  }
}

interface ObjectDescription {
  contentType: string,
  contentEncoding: string
}

interface InvalidationOption {
  profile?: string
  region?: string
  debug?: boolean
  distribution_id: string
  paths: string[]
}
```