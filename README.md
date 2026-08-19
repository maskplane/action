# MaskPlane GitHub Action

Run a [MaskPlane](https://maskplane.com) anonymization job in your CI. The action
downloads a versioned `maskplane` CLI binary (from this repo's Releases),
authenticates, runs the job, and exposes the job `status` and `entry_hash` as
outputs.

## Usage

```yaml
- uses: maskplane/action@v1
  id: maskplane
  with:
    api-key: ${{ secrets.MASKPLANE_API_KEY }}
    project: my-project
    # api-url: https://api.maskplane.com   # default; override for staging
    # version: v1                          # default: latest
```

The step exits non-zero if the job does not reach `success`, failing your CI.

## Inputs

| Input     | Required | Default                       |
|-----------|----------|-------------------------------|
| `api-key` | yes      | —                             |
| `project` | yes      | —                             |
| `api-url` | no       | `https://api.maskplane.com`   |
| `version` | no       | `latest`                      |

## Outputs

| Output       | Description                                |
|--------------|--------------------------------------------|
| `status`     | Final job status (`success`, ...)          |
| `entry_hash` | Hash of the masked entry                   |

```yaml
- run: echo "status=${{ steps.maskplane.outputs.status }}"
```

## CLI binaries

The `maskplane` CLI is published here as GitHub Release assets. Each release
ships `maskplane-linux-amd64`, `maskplane-linux-arm64`, `maskplane-darwin-amd64`,
and `maskplane-darwin-arm64`, plus a `sha256sums` file. The action resolves
`latest` automatically; pin a specific release tag via the `version` input.
