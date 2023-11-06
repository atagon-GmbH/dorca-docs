# Template examples

Copy a template, adjust the source path and deploy it with `cloud deploy`. Every example uses the same structure: top-level fields, then one or more entries under `Resources`.

For the full field reference, see [`template.yaml`](/docs/template/). For a single annotated file, see the [annotated example](/docs/template/#annotated-example).

<LearningGoals>
- Find a starting template for your runtime.
- See which fields are required for apps, pages and databases.
- Adapt a single-service template into a multi-resource stack.
</LearningGoals>

## Demo repositories

Each runtime has its own minimal demo repository under the `atagon-GmbH` organization. Every repo is a complete project with its own `template.yaml`.

- [dorca-nodejs-hello](https://github.com/atagon-GmbH/dorca-nodejs-hello)
- [dorca-python-hello](https://github.com/atagon-GmbH/dorca-python-hello)
- [dorca-static-hello](https://github.com/atagon-GmbH/dorca-static-hello)
- [dorca-react-hello](https://github.com/atagon-GmbH/dorca-react-hello)
- [dorca-nextjs-hello](https://github.com/atagon-GmbH/dorca-nextjs-hello)
- [dorca-docker-hello](https://github.com/atagon-GmbH/dorca-docker-hello)

## Node.js API

```yaml
Version: '2.3'
Cluster: dorca.dev
description: REST API
Resources:
  api:
    type: nodejs:20
    source: ./services/api
    startFile: server.js
    httpPort: 8080
    region: HEL
    size: sm
    variables:
      NODE_ENV: production
    healthCheck:
      path: /health
      initialWait: 10000
      interval: 5000
      timeout: 120000
```

The project needs a `package.json`. `startFile` is resolved from the source directory. See the [Node.js runtime](/docs/runtimes/nodejs/).

## Python API

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Python API
Resources:
  analytics:
    type: python:3
    source: ./services/analytics
    startFile: app.py
    httpPort: 5000
    region: HEL
    size: sm
    variables:
      LOG_LEVEL: info
    healthCheck:
      path: /health
```

The project needs a `requirements.txt`. See the [Python runtime](/docs/runtimes/python/).

## Static HTML site

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Documentation site
Resources:
  docs-site:
    type: html
    source: ./public
    region: HEL
    size: sm
    domains:
      - domainName: docs.example.com
```

`index.html` must be at the root of `source`. See the [static HTML runtime](/docs/runtimes/html/).

## React site

```yaml
Version: '2.3'
Cluster: dorca.dev
description: React dashboard
Resources:
  web:
    type: react
    source: ./apps/web
    region: HEL
    size: sm
    buildCommand: yarn build
    publishFolder: /build
    domains:
      - domainName: app.example.com
```

React builds use `yarn install` and publish the configured output folder. See the [React runtime](/docs/runtimes/react/).

## Next.js static export

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Marketing site
Resources:
  website:
    type: next.js
    source: ./apps/website
    region: HEL
    size: sm
    buildCommand: yarn build
```

The Next.js config must contain:

```javascript
const nextConfig = {
    output: "export",
    images: {
        unoptimized: true,
    },
};

export default nextConfig;
```

See the [Next.js runtime](/docs/runtimes/nextjs/).

## Vue site

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Vue dashboard
Resources:
  web:
    type: vue
    source: ./apps/web
    region: HEL
    size: sm
    buildCommand: pnpm build
```

Vue reads `packageManager` from `package.json` and publishes `dist`, `build` or `out`. See the [Vue runtime](/docs/runtimes/vue/).

## Angular site

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Angular admin console
Resources:
  admin:
    type: angular
    source: ./apps/admin
    region: HEL
    size: sm
    buildCommand: pnpm build
```

Angular publishes the browser bundle, usually from `dist/<project>/browser`. See the [Angular runtime](/docs/runtimes/angular/).

## Docker service

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Custom Docker service
Resources:
  service:
    type: docker
    source: ./services/worker
    dockerFile: ./Dockerfile
    httpPort: 8080
    region: HEL
    size: md
    variables:
      NODE_ENV: production
```

The Dockerfile controls the start command. See the [Docker runtime](/docs/runtimes/docker/).

## Registry image

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Prebuilt image
Resources:
  worker:
    type: dockerImage
    source: registry://registry.example.com/team/worker:1.4.2
    httpPort: 8080
    region: HEL
    size: sm
```

`dockerImage` pulls an existing image instead of building one. `source` must start with `registry://`.

## App with a database

Databases run as containers from their official image. The example below uses a small `db/Dockerfile` with `FROM postgres:17`:

```yaml
Version: '2.3'
Cluster: dorca.dev
description: API with a database
Resources:
  api:
    type: nodejs:20
    source: ./services/api
    startFile: server.js
    httpPort: 8080
    region: HEL
    size: sm
    variables:
      DATABASE_URL: postgres://app:change-me@orders-db:5432/app
    healthCheck:
      path: /health

  orders-db:
    type: docker
    source: ./db
    httpPort: 5432
    region: HEL
    size: sm
    variables:
      POSTGRES_PASSWORD: change-me
      POSTGRES_USER: app
      POSTGRES_DB: app
    volumes:
      - volumeName: orders-db-data
        volumePath: /var/lib/postgresql/data
        volumeSize: 20
```

Replace the host and password with the values from the dashboard. The platform does not create implicit links between resources, and it does not manage backups or upgrades for a database container. See [Databases from official images](/docs/runtimes/docker/#databases-from-official-images).

## Monorepo with API, frontend and database

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Product monorepo
Resources:
  api:
    type: nodejs:20
    source: ./
    rootDir: ./services/api
    startFile: server.js
    httpPort: 8080
    region: HEL
    size: sm

  web:
    type: react
    source: ./
    rootDir: ./apps/web
    region: HEL
    size: sm

  db:
    type: docker
    source: ./db
    httpPort: 5432
    region: HEL
    size: sm
    variables:
      POSTGRES_PASSWORD: change-me
      POSTGRES_USER: app
      POSTGRES_DB: app
    volumes:
      - volumeName: product-db-data
        volumePath: /var/lib/postgresql/data
        volumeSize: 20
```

Use `source: ./` with `rootDir` when the packages need shared workspace files. See [Monorepos and multiple services](/docs/guides/monorepos/).

## Production-style Node.js app

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Production API
Resources:
  api:
    type: nodejs:20
    source: ./services/api
    startFile: server.js
    httpPort: 8080
    region: HEL
    size: md
    autofix: false
    domains:
      - domainName: api.example.com
    variables:
      NODE_ENV: production
      DATABASE_URL: postgres://app:change-me@db.example.com:5432/app
    volumes:
      - volumeName: uploads
        volumePath: /usr/src/app/uploads
        volumeSize: 20
    healthCheck:
      path: /health
      initialWait: 10000
      interval: 5000
      timeout: 120000
```

See [Going to production](/docs/guides/production/) before using this as a production template.

<NextStep
    prevHref="/docs/template/"
    prevTitle="template.yaml reference"
    href="/docs/howToGetStarted/"
    title="Your first Dorca Cloud deploy"
    description="Copy a template, then run the deploy."
/>
