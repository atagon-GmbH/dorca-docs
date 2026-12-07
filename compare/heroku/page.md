# Dorca Cloud vs Heroku

Heroku runs code in dynos, detects the stack with buildpacks and sells databases and other services as add-ons. Dorca Cloud uses explicit runtime types and a `template.yaml`.

## Pricing

<ProviderPriceChart provider="Heroku" />

<ProviderPriceTable provider="Heroku" />

Eco costs $5 but sleeps after 30 minutes. Basic costs $7, stays on and has 0.5 GB of RAM. Dorca Cloud Small costs $6 with 1 GB.

The Cedar dyno ladder jumps from 1 GB to 2.5 GB to 14 or 30 GB, so there is no direct 4 GB or 8 GB plan. Fir dynos have more linear sizes but need a Private Space. Add-ons are billed on top.

## What changes

Heroku detects the stack with buildpacks. Dorca Cloud asks for an explicit runtime or a Dockerfile.

Heroku Postgres, Key Value Store, Kafka and other add-ons are managed. Dorca Cloud has no add-on marketplace, so keep those services external or run them as Docker resources.

A Heroku worker dyno has no HTTP port. Dorca Cloud's Docker runtime expects one, so expose a health or admin port, or run the worker as a separate service.

## Side by side

<Row>
<Col>

<div className="mb-3 font-mono text-sm font-semibold text-zinc-900 dark:text-zinc-100">heroku.yml</div>

```yaml
build:
  docker:
    web: Dockerfile
run:
  web: node server.js
```

<div className="mb-3 font-mono text-sm font-semibold text-zinc-900 dark:text-zinc-100">Procfile</div>

```text
web: node server.js
```

</Col>
<Col>

<div className="mb-3 font-mono text-sm font-semibold text-zinc-900 dark:text-zinc-100">template.yaml</div>

```yaml
Version: '2.3'
Cluster: dorca.dev
Resources:
  my-app:
    type: docker
    source: ./
    httpPort: 3000
    region: HEL
    size: sm
    healthCheck:
      path: /health
      initialWait: 10000
      interval: 5000
      timeout: 120000
```

</Col>
</Row>

`web` in the `Procfile` becomes `startFile` and `httpPort`; config vars become `variables`; `heroku.yml` maps to `type: docker`.

## Migrate from Heroku

### 1. Install the CLI and sign in

```bash
# Linux and macOS
curl -fsSL https://dorca.dev/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://dorca.dev/install.ps1 | iex"
```

```bash
cloud login
```

### 2. Export config vars

```bash
heroku config -s -a my-app > .env
```

This writes the values in `KEY=value` form. Keep the file out of Git and move the values into a password manager or your CI secret store.

### 3. List add-ons

```bash
heroku addons -a my-app
heroku pg:info -a my-app
```

Postgres and Key Value have no Dorca Cloud equivalent. Keep them on Heroku, move them to another managed provider, or run the official images as Docker resources with volumes.

### 4. Write the template

Start from `cloud init` or copy the example above. Use the runtime type that matches the buildpack, or keep the Dockerfile. Set `size` from the dyno's memory:

| Heroku dyno | RAM | Dorca Cloud size |
| --- | --- | --- |
| Basic, Standard-1X | 0.5 GB | `sm` (1 GB, next size up) |
| Standard-2X | 1 GB | `sm` |
| Performance-M | 2.5 GB | `md` (2 GB) or `lg` (4 GB) |
| Performance-L | 14 GB | `xxl` (16 GB) |
| Performance-L-RAM | 30 GB | `xxl` (16 GB, largest plan) |

```bash
cloud init my-app
```

### 5. Set secrets

Keep placeholders in the template and set the real values in the dashboard or with the SDK after the first deploy:

```yaml
variables:
  DATABASE_URL: ${DATABASE_URL}
  SESSION_SECRET: ${SESSION_SECRET}
```

The `${...}` form does not resolve by itself. See [Environment variables and secrets](/docs/environment-variables/#secrets).

### 6. Move the database

Take a backup from Heroku and restore it into the new database:

```bash
heroku pg:backups:capture -a my-app
heroku pg:backups:download -a my-app
```

Restore the dump with `pg_restore`, then set `DATABASE_URL` on the Dorca Cloud app.

### 7. Deploy

```bash
cloud deploy
cloud list
cloud logs <elementId>
```

Open the generated URL and run the health check before you change DNS.

### 8. Move the domain

Add the domain to the resource:

```yaml
domains:
  - domainName: app.example.com
```

Deploy, read the target with `cloud info <elementId>` or `cloud.getDomainTarget()`, and point the CNAME at it. Replace the old Heroku DNS record. See [Custom domains and HTTPS](/docs/domains/).

### 9. Stop Heroku billing

Scale the dynos to zero first, then remove the app after you have verified the new deployment:

```bash
heroku ps:scale web=0 -a my-app
heroku apps:destroy -a my-app
```

<NextStep
    prevHref="/docs/compare/render/"
    prevTitle="Dorca Cloud vs Render"
    href="/docs/compare/"
    title="Compare platforms"
    description="Back to the comparison overview."
/>
