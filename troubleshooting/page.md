# Troubleshooting

Most deployment problems are visible in the build log. `cloud deploy` prints the log while it runs and `cloud logs <elementId>` prints it again later. The live log URL is also printed for every deployment.

## Quick error index

- **“The template.yml file could not be found”**, [Template path](#the-template-yml-file-could-not-be-found-in-this-directory)
- **“The API token is too short” or “not in the correct format”**, [Authentication](#the-api-token-is-too-short-or-not-in-the-correct-format)
- **“No start file could be found”**, [Start files](#no-start-file-could-be-found)
- **“No HTTP port could be detected”**, [Ports](#no-http-port-could-be-detected)
- **“No Dockerfile could be found”**, [Docker](#no-dockerfile-could-be-found)
- **“Next.js config file is missing static export”**, [Static pages](#next-js-config-file-is-missing-static-export-configuration)
- **“The health check failed”**, [Health checks](#the-health-check-failed)
- **Upload or archive failure**, [Source problems](#template-and-source-problems)

## Reading a failed deployment

The deployment result contains an `error` and the stage that failed. A typical failed result looks like this:

```json
{
  "success": false,
  "buildDone": true,
  "error": "The specified start file does not exist. (startFileName: server.js)",
}
```

If a previous version was live, the previous version may keep serving traffic.

`cloud deploy` processes every resource in the template even if one fails. Read the summary for each resource and use `cloud list` to confirm what actually changed.

## CLI and authentication

### “The template.yml file could not be found in this directory”

The default file is `template.yaml`, not `template.yml`. Run the command from the directory that contains it, or pass the path:

```bash
cloud deploy ./path/to/template.yaml
```

### “The API token is too short” or “not in the correct format”

The saved token is invalid. Run `cloud login` again and paste a complete token. Tokens are longer than 10 characters and contain `::`.

### “No API token is provided, please sign in with $cloud login”

No token is stored. Run `cloud login` or `cloud login --token "<token>"`.

### “The Control Server is not responding”

The CLI cannot reach the API. Check your network and proxy settings. If you are using a custom endpoint, verify `BACKEND_URL`:

```bash
BACKEND_URL=https://api.dorca.dev cloud list
```

### “The access token is not valid”

The token was revoked or belongs to another environment. Create a new token in the dashboard and log in again.

## Template and source problems

### YAML parse errors

The file is parsed before upload. Check indentation, quote values that contain `:` or `#`, and make sure every resource has a `type` and `source`.

### “The deployment ... already exists” or a duplicate deployment id

Deployment ids must be unique. The CLI generates a new id for every resource, but SDK callers sometimes reuse one. Omit `deploymentId` to let the SDK generate it, or use a fresh value for each run.

### “The source of the deployment is not supported”

Supported sources are:

- a local directory or local `.tar` file,
- a Git repository URL or GitHub `owner/repo` string,
- an HTTPS URL ending in `.tar`,
- `registry://...` for `app:dockerImage`.

An arbitrary `https://` URL that is not a `.tar` archive is not a valid build source.

### “Failed to find source on local file system”

The `source` path does not exist relative to the directory where the command runs. Local paths are not resolved relative to the template file.

### Upload limit

Source archives are limited to 10,000 MB. Exclude build output and dependencies with `.cloudignore`:

```text
node_modules/
.next/
coverage/
tmp/
```

Remember that `.gitignore` is not used for uploads. Add a `.cloudignore`, or rely on `.dockerignore` when no `.cloudignore` exists.

### “The file is to large”

The generated tar archive is over 10,000 MB. Remove large artifacts, model files or recordings from the source, or move them to a volume after deployment.

## Node.js and Python builds

### “No start file could be found”

Set `startFile` explicitly:

```yaml
startFile: server.js
```

Node.js start files must end in `.js`, `.ts`, `.mjs` or `.cjs`. Python start files must end in `.py` or `.pyw`.

### “The start file does not exist” or “is a directory” or “is empty”

The path in `startFile` does not match the project layout. Remember that the file is resolved relative to `rootDir`, and `rootDir` is relative to the source root:

```yaml
rootDir: ./services/api
startFile: server.js
```

### “An node.js project needs a package.json file”

The project root (or `rootDir`) has no `package.json`. For monorepos, point `rootDir` at the package that should run.

### “No HTTP port could be detected”

Set `httpPort` explicitly to the port the process listens on inside the container:

```yaml
httpPort: 3000
```

Do not use the public port that a load balancer exposes; use the port bound by the process.

### “A Vue project needs a package.json file” / “An Angular project needs a package.json file”

The page source or its `rootDir` does not contain a `package.json`. Point `source` or `rootDir` at the frontend package.

### Python dependencies fail to install

The Python runtime expects `requirements.txt` in the source directory and installs it before starting the app. Commit the file and make sure it lists every runtime dependency.

## Docker builds

### “No Dockerfile could be found”

Provide the path explicitly:

```yaml
type: docker
source: ./
dockerFile: ./Dockerfile
```

The path is resolved relative to `rootDir`.

### “The Dockerfile has an incorrect syntax”

The platform validates the Dockerfile before building. Fix the reported syntax before retrying. The generated build log contains the original Docker error when the builder rejects an instruction.

### “No HTTP port could be detected in the Dockerfile”

Add an `EXPOSE` instruction or set `httpPort`:

```dockerfile
EXPOSE 8080
```

```yaml
httpPort: 8080
```

## Static pages

### “No next.config.js / next.config.ts / next.config.mjs found”

The Next.js source must contain one of those files at `rootDir`.

### “Next.js config file is missing static export configuration”

Dorca Cloud serves Next.js as a static export. Add:

```javascript
const nextConfig = {
    output: "export",
};

export default nextConfig;
```

Dynamic server-side rendering is not supported by the `next.js` page type.

### “No output directory found (out, dist, build)”

The build ran but produced no recognised output folder. For React, set `publishFolder` to the folder produced by the build. For Next.js, make sure the static export writes to `out`. For Vue and Angular, check the `buildCommand` and the framework output path.

### Build command fails

Page templates use `yarn install` and `yarn build` by default. If the project uses another package manager, the template detects it for React, Vue and Angular. You can also set the command explicitly:

```yaml
buildCommand: npm run build:production
```

## Health checks and networking

### “The health check failed”

The deployment could not reach the service over HTTPS. Check:

- `healthCheck.path` exists and is served by the app.
- The app listens on `httpPort` and on `0.0.0.0`, not only `127.0.0.1`.
- `initialWait` is long enough for the app to start. It is in milliseconds.
- `interval` and `timeout` leave enough total time for startup.
- TLS has finished provisioning for a newly attached custom domain.

The check treats any HTTP response as reachable. It does not require a 2xx status, so an application-level `500` still passes the reachability check. Make the endpoint return a real success response if you want it to reflect application health.

### “SSL certificate not verified”

This can happen while a new custom domain certificate is being issued. Wait for DNS to resolve and the certificate to be provisioned, then retry. Verify that the `CNAME` record points at the `domainTarget` returned by `addDomain()` or `getDomainTarget()`.

### The app works locally but not after deployment

Common causes:

- The process only binds to `localhost`. Bind to `0.0.0.0`.
- The port in the code differs from `httpPort`.
- A required environment variable is missing. Add it to `variables` and redeploy.
- A mounted volume hides files that the image expects at that path. Mount data directories, not application code directories.
- The build used a different `rootDir` than the one you expected.

## Retrying safely

1. Fix the cause in the source or template.
2. Run `cloud deploy` again. A new deployment id is generated by the CLI and the new image replaces the previous one.
3. If the app has state, confirm that volumes are mounted at the correct paths before redeploying.
4. Disable automatic fixes while debugging a deterministic build error:

```yaml
autofix: false
```

5. If an element is in a bad state, `cloud remove <elementId>` deletes it and its container or static site. Deploy again afterwards.

## Getting help

When reporting a problem, include:

- The resource block from `template.yaml` with any secrets removed.
- The full build log from the live URL or `cloud logs <elementId>`.
- The output of `cloud info <elementId>`.
- The command you ran and the platform time of the failure.

For account and billing questions, contact Dorca Cloud support through the dashboard.

<NextStep
    prevHref="/docs/guides/production/"
    prevTitle="Going to production"
    href="/docs/faq/"
    title="Dorca Cloud FAQ"
    description="Quick answers to common platform questions."
/>
