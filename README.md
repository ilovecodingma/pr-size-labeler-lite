# PR Size Labeler Lite

Adds a `size/XS` ... `size/XL` label to every pull request based on changed lines (additions + deletions). Lockfiles are ignored by default. No external services, no dependencies beyond the `gh` CLI that ships on GitHub-hosted runners.

## Usage

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  pull-requests: write
  contents: read
jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: ilovecodingma/pr-size-labeler-lite@v1
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `github-token` | `github.token` | Token with `pull-requests: write` |
| `xs-max` / `s-max` / `m-max` / `l-max` | 10 / 50 / 200 / 500 | Upper line limits per size; above `l-max` is XL |
| `ignore-pattern` | lockfiles | Extended regex of paths to skip |

## Outputs

`size` (for example `size/M`) and `lines`.

## License

MIT