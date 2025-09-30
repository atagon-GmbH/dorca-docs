# Monorepos and multiple services

A single `template.yaml` can deploy several resources from one repository. Each resource has its own type, source, build and runtime settings.

<KeyIdea>
    `source` decides what gets uploaded. `rootDir` decides where the build runs inside that upload. Deploy from the repository root with `rootDir` when the package needs shared workspace files.
</KeyIdea>

## Before you begin

- A repository that contains more than one deployable package.
- A working build for each package locally.
- A Dorca Cloud account with the CLI logged in.

## One resource per deployable

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Product monorepo
Resources:
  api:
    type: nodejs:20
    source: ./
    rootDir: ./services/api
    startFile: index.js
    httpPort: 3000
    size: sm

  web:
    type: react
    source: ./
    rootDir: ./apps/web
    size: sm

  worker:
    type: docker
    source: ./services/worker
    dockerFile: ./Dockerfile
    size: sm

  db:
    type: docker
    source: ./db
    httpPort: 5432
    size: sm
    variables:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: app
      POSTGRES_DB: app
    volumes:
      - volumeName: app-db-data
        volumePath: /var/lib/postgresql/data
        volumeSize: 20
```

Resources are deployed sequentially in file order. Each gets its own deployment id and result.

## `source` versus `rootDir`

- **`source`**, The directory or archive that is uploaded.
- **`rootDir`**, A subdirectory of the uploaded source where the build runs.

<InlineSvg name="monorepo-source-rootdir.svg" />

Deploying from the repository root with `rootDir` keeps workspace files and shared packages available in the build context:

```yaml
source: ./
rootDir: ./services/api
```

Pointing `source` directly at the package uploads less data:

```yaml
source: ./services/api
```

Use the second form when the package has no dependencies on files outside its directory.

## Which runtimes support `rootDir`

- **Node.js**, Yes
- **Python**, Yes
- **HTML**, Yes
- **React**, Yes
- **Next.js**, Yes
- **Vue**, Yes
- **Angular**, Yes
- **Docker**, Yes

## Python and Next.js in a monorepo

Both runtimes support `rootDir`. Deploy from the repository root when the project needs shared files:

```yaml
Resources:
  analytics:
    type: python:3
    source: ./
    rootDir: ./services/analytics
    startFile: app.py
    httpPort: 5000
```

```yaml
Resources:
  website:
    type: next.js
    source: ./
    rootDir: ./apps/website
```

If the package has no dependencies on files outside its directory, you can still point `source` directly at it and leave `rootDir` unset.

## Package managers and workspaces

Node.js, Vue and Angular builds read `packageManager` from the selected `package.json`. Keep the lockfile next to that file.

React and Next.js builds use yarn. If the repository is npm- or pnpm-only, use `buildCommand` for the script but keep the install step in mind. A Dockerfile gives full control over install commands.

## Passing connection details

Dorca Cloud doesn't create implicit links between resources. Use explicit runtime variables:

```yaml
  api:
    type: nodejs:20
    source: ./
    rootDir: ./services/api
    startFile: index.js
    httpPort: 3000
    variables:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@<db-host>:5432/app
      REDIS_URL: redis://<redis-host>:6379
```

Read the database hostname from `cloud info <elementId>` or the dashboard. Keep secrets out of the repository.

## Domains per resource

Every resource gets its own generated hostname. Attach custom domains per resource:

```yaml
  web:
    type: react
    source: ./
    rootDir: ./apps/web
    domains:
      - domainName: app.example.com

  api:
    type: nodejs:20
    source: ./
    rootDir: ./services/api
    startFile: index.js
    httpPort: 3000
    domains:
      - domainName: api.example.com
```

Do not attach the same domain to two elements.

## Shared frontend and API

A common setup is a static frontend plus an API:

<Flow
    rows={[
        ["Browser", {label: "www.example.com", hint: "React page"}],
        ["Browser", {label: "api.example.com", hint: "Node.js app"}],
    ]}
/>

Set the API base URL at build time or runtime. For a static page, the API URL is baked into the build unless the frontend fetches it at runtime from a config file or the page URL.

## Deploying only one resource

The CLI deploys every resource in the file. To deploy one service, use a separate template file:

```bash
cloud deploy ./config/api.template.yaml
```

Keep shared values in your own tooling or generate the small template files in CI.

<QuickCheck
    question="A Node.js app lives in ./services/api, but the build needs a shared package from the repository root. Which source and rootDir should you use?"
    options={["source: ./ and rootDir: ./services/api", "source: ./services/api and no rootDir", "source: the entire laptop, rootDir: a folder named ‘please work’"]}
    answer={0}
>
Use `source: ./` and `rootDir: ./services/api`. Uploading the repository root keeps the shared package in the build context, and `rootDir` runs the build in the API package.
</QuickCheck>

<NextStep
    prevHref="/docs/source/"
    prevTitle="Source code and uploads"
    href="/docs/guides/ci/"
    title="Deploying from CI"
    description="Put the monorepo deploy on every push."
/>
