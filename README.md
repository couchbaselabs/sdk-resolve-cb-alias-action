# sdk-resolve-cb-alias-action

A GitHub Action used by the SDK team to resolve a [couchbaselabs/cb-alias](https://github.com/couchbaselabs/cb-alias) product alias (such as `7.6-release` or `8.0-stable`) to a concrete product version.

> [!NOTE]
> This is not an officially supported Couchbase product.

## Usage

```yaml
- name: Resolve server version
  uses: couchbaselabs/sdk-resolve-cb-alias-action@v1
  id: resolve-server
  timeout-minutes: 5
  with:
    alias: 7.6-release
    product: couchbase-server # optional, this is the default

- name: Use resolved version
  run: echo "${{ steps.resolve-server.outputs.version }}"
```

## Inputs

| Name | Required | Description |
| --- | --- | --- |
| `alias` | Yes | Alias in the form `<minor>-<channel>` (for example, `7.6-release`). |
| `product` | No | Product name as listed in `products.yml`. Defaults to `couchbase-server`. |

## Outputs

| Name | Description |
| --- | --- |
| `version` | The resolved concrete product version. |

## Behaviour and requirements

- Requires `curl` and `ruby` (standard library only; no gems or `yq`).
- Fetches `products.yml` from `raw.githubusercontent.com` with up to `6` attempts within a `120 s` retry budget (`15 s` connect timeout, `30 s` transfer timeout, each capped to the remaining budget).
- Retries transport errors, HTTP `408`/`429`/`5xx`, GitHub API primary and secondary rate-limit `403`, and empty, non-UTF-8, or malformed HTTP `200` YAML payloads with jittered exponential backoff (`1 s` base, `30 s` cap). Honors integer and HTTP-date `Retry-After` headers from the final response in full when they fit within the remaining budget, or exhausts the endpoint immediately when they do not.
- Falls back to `https://api.github.com/repos/couchbaselabs/cb-alias/contents/products.yml` (`3` attempts, `45 s` budget) when `raw.githubusercontent.com` exhausts retries, retrying unauthenticated if a scoped token receives HTTP `401` or `403`.
- Fails immediately without retrying on malformed aliases, non-transient HTTP `4xx` (such as `404`), and unknown aliases.
- Stores temporary files inside `RUNNER_TEMP` (or the system temp directory) and removes them on exit without writing to the workspace.

## Self-test

Run the built-in mock-server fault-injection suite locally:

```bash
ruby resolve.rb --self-test
```
