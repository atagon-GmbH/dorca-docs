# Node.js runtime

Use `nodejs` for an Express, Fastify, NestJS or plain Node server. It installs your dependencies and runs a start file.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-nodejs-hello).

## Before you begin

- A Node.js project with a `package.json` and a start file.
- A Dorca Cloud account with the CLI logged in.
- A server that binds to `0.0.0.0`.

<KeyIdea>
    The Node.js runtime installs dependencies and then runs `node <startFile>`. There is no separate build command. Compile TypeScript or bundle the app in an install/prepare script, or commit the runnable output.
</KeyIdea>

## Type values

```yaml
type: nodejs:20
```

- **`nodejs`**, 24
- **`nodejs:18`**, 18
- **`nodejs:20`**, 20
- **`nodejs:22`**, 22
- **`nodejs:24`**, 24

`nodejs:app` is an alias for the bare type. Values are case-insensitive.

You can override the image with `nodeVersion` when you need another supported major:

```yaml
type: nodejs
nodeVersion: "22"
```

Supported versions are 12 through 26.

## Project requirements

At minimum, the project root contains:

```text
package.json
index.js
```

`package.json` is mandatory. The start file is either declared with `startFile` or detected automatically.

```yaml
Resources:
  my-api:
    type: nodejs:20
    source: ./services/api
    startFile: server.js
    httpPort: 3000
    size: sm
```

## Start file detection

When `startFile` is omitted, the builder searches the project root and `src/` in this order:

```text
index.js, index.ts, index.mjs, index.cjs
server.js, server.ts, server.mjs, server.cjs
app.js, app.ts, app.mjs, app.cjs
main.js, main.ts, main.mjs, main.cjs
src/index.js, src/index.ts, src/index.mjs, src/index.cjs
src/server.js, src/server.ts, src/server.mjs, src/server.cjs
src/app.js, src/app.ts, src/app.mjs, src/app.cjs
src/main.js, src/main.ts, src/main.mjs, src/main.cjs
```

Set `startFile` explicitly when the entry point has a different name or lives somewhere else. The file must end in `.js`, `.ts`, `.mjs` or `.cjs`.

Dorca Cloud starts the file with Node.js.

## HTTP port detection

When `httpPort` is omitted, the builder reads the start file and then `package.json` and looks for common patterns:

```javascript
const port = process.env.PORT || 3000;
app.listen(3000);
app.listen({ port: 8080 });
```

```json
{
  "scripts": {
    "start": "node server.js --port 3000"
  }
}
```

If no port is found, the deployment fails with:

```text
No HTTP port could be detected in the start file or package.json. Please specify the httpPort.
```

Set the value explicitly in production:

```yaml
httpPort: 3000
```

Make sure the process binds to `0.0.0.0`:

```javascript
app.listen(port, "0.0.0.0");
```

## Package manager

Dorca Cloud reads `packageManager` from `package.json`:

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

Supported values include `npm`, `yarn`, `pnpm`, `bun`, `deno`, `bower`, `jspm`, `volo`, `component` and `entropic`. When the field is absent, `yarn` is used.

Dependencies are installed before the app starts.

## `rootDir` for monorepos

Point the runtime at the package that should run:

```yaml
Resources:
  api:
    type: nodejs:20
    source: ./
    rootDir: ./services/api
    startFile: index.js
    httpPort: 3000
```

`rootDir` is relative to the source root. `startFile` is resolved inside `rootDir`.

## Build packages

Add extra Linux packages during the build:

```yaml
packages:
  - imagemagick
  - vips-dev
```

Dorca Cloud provides the common build toolchain. Add only the extra packages your project needs.

## Runtime variables

```yaml
variables:
  NODE_ENV: production
  DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
```

Read them with `process.env`:

```javascript
const databaseUrl = process.env.DATABASE_URL;
```

Store `DB_PASSWORD` in the secret store, or add it in the dashboard under **Settings → Secrets**. Redeploy the app after changing it. See [Environment variables](/docs/environment-variables/) for secret handling.

## Volumes

Attach persistent storage for uploads or local databases:

```yaml
volumes:
  - volumeName: uploads
    volumePath: /usr/src/app/uploads
    volumeSize: 20
```

The application runs from `/usr/src/app`.

## Health check

```yaml
healthCheck:
  path: /health
  initialWait: 10000
  interval: 5000
  timeout: 120000
```

See [Health checks](/docs/health-checks/) for timing and debugging.

## Full example

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Node.js API
Resources:
  my-api:
    type: nodejs:20
    source: ./services/api
    startFile: server.js
    httpPort: 3000
    region: HEL
    size: sm
    variables:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
    volumes:
      - volumeName: uploads
        volumePath: /usr/src/app/uploads
        volumeSize: 20
    healthCheck:
      path: /health
      initialWait: 10000
```

## Common failures

- **`An node.js project needs a package.json file`**, Point `source` or `rootDir` at the package root.
- **`No start file could be found`**, Set `startFile`.
- **`The specified start file is empty`**, Commit the file or fix `rootDir`.
- **`No HTTP port could be detected`**, Set `httpPort`.
- **`The start file does not exist`**, Remember that `startFile` is relative to `rootDir`.
- **Package manager error**, Check `packageManager` and commit the lockfile.

<QuickCheck
    question="The app works on port 3000 locally, but the deploy fails its health check. Name the two most likely configuration problems."
    options={["It binds to 127.0.0.1 or httpPort does not match the port", "The app has no volume and no domain", "The app booked a one-way holiday to 127.0.0.1 and sent a postcard"]}
    answer={0}
>
The process is probably listening on `127.0.0.1` instead of `0.0.0.0`, or `httpPort` does not match the port the process actually uses.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/guides/production/"
    title="Going to production"
    description="Prepare the Node.js app for real traffic."
/>
