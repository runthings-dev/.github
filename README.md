# Shared WordPress plugin release workflows

`plugin-release.yml` packages a GitHub release; `wporg-svn-deploy.yml` deploys to WordPress.org. Both accept the same optional build inputs:

| Input | Default | Purpose |
| --- | --- | --- |
| `npm_build` | `false` | Run `npm ci` and `npm run build` after checkout, before packaging or deployment. |
| `node_version` | `"22"` | Node.js version passed to `actions/setup-node` when building. |

Add these to the reusable-workflow job's `with` block in **both** callers:

```yaml
with:
  npm_build: true
  node_version: "22"
```

Keep any existing inputs, such as the WordPress.org caller's `ref`. The checked-out tag/ref must contain `package.json` with a `build` script and a committed `package-lock.json` that is in sync with it. Installation or compilation failure stops the job before release or deployment. Callers that omit `npm_build` skip Node setup and npm entirely.

## Distribution files

Enabling `npm_build` requires a committed `.distignore`. Both destinations use its rsync exclude rules to copy the working tree, including Git-ignored generated assets. Ensure it allows the plugin's required runtime assets and excludes source, dependencies and development files. The plugin's `package.json` controls where compiled files are generated.
