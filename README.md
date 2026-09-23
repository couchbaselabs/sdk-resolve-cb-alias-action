# sdk-resolve-cb-alias-action

A GitHub action used by the SDK team that resolves a [couchbaselabs/cb-alias](https://github.com/couchbaselabs/cb-alias) product alias (e.g. `7.6-release`, `8.0-stable`) to a concrete product version.

> [!NOTE]
> This is not an officially supported Couchbase product.

## Usage

```yaml
- name: Resolve server version
  uses: couchbase/sdk-resolve-cb-alias-action@v1
  id: resolve-server
  with:
    alias: 7.6-release
    product: couchbase-server # optional, this is the default

- name: Use resolved version
  run: echo "${{ steps.resolve-server.outputs.version }}"
```

## Inputs

| Name      | Required | Description                                                                    |
|-----------|----------|---------------------------------------------------------------------------------|
| `alias`   | Yes      | Alias in the form `<minor>-<channel>` (e.g. `7.6-release`)                     |
| `product` | No       | Product name as listed in cb-alias `products.yml`. Defaults to `couchbase-server` |

## Outputs

| Name      | Description                     |
|-----------|-----------------------------------|
| `version` | The resolved concrete product version |
