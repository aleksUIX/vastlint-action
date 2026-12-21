# vastlint-action

Created by [Aleksander Sekowski](https://github.com/aleksUIX).

GitHub Action to validate VAST XML in CI using the `vastlint` CLI.

## Usage

```yaml
name: Validate VAST

on:
  pull_request:
  push:
    branches: [main]

jobs:
  vastlint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate VAST tags
        uses: aleksUIX/vastlint-action@v1.1.0
        with:
          version: cli-v0.20.0
          path: tags/**/*.xml
          fail-on-warning: "true"
```

## Inputs

- `path` (default: `tags/**/*.xml`): File, glob, or directory to validate.
- `version` (default: `latest`): Use `latest` for the latest stable CLI or pin a tools release such as `cli-v0.20.0`. Legacy tags such as `v0.15.3` still select archives from the engine repository.
- `fail-on-warning` (default: `false`): Set to `true` to fail on warnings.
- `format` (default: empty): Optional output format, for example `json`.
- `extra-args` (default: empty): Extra arguments appended to `vastlint check`.

## Notes

- Supported runners: Linux and macOS.
- The CLI ships in [vastlint-tools](https://github.com/aleksUIX/vastlint-tools/releases). Resolving `latest` requires `jq` and access to the GitHub releases API. Pin a CLI tag to skip that lookup.

## License

Apache-2.0
