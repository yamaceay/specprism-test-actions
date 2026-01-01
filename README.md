# specprism-test-actions

A sample repository for the [specprism](https://github.com/yamaceay/specprism)
GitHub Action: an OpenAPI spec (`openapi.yaml`), a specprism project
(`specprism.yaml`) and the workflow that checks every pull request
(`.github/workflows/specprism.yml`).

The open pull requests show the loop:

- **Catalog API v2:** the first push changes the API without explaining it,
  and the check fails. The second push adds know-how that explains the
  change, and the check passes.
- **CatalogEvent.seconds becomes an integer:** a schema that no operation
  refers to is judged conservatively, so the check fails. A `usage` rule says
  clients receive it, and the check passes.

On each, the bot's comment is kept up to date in place.

The workflow uses `yamaceay/specprism@master`, which installs the latest
specprism release. In your own repository, pin a release tag instead (see the
[CI docs](https://github.com/yamaceay/specprism/blob/master/docs/ci.md)).
