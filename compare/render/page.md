# Dorca Cloud vs Render

Render deploys from Git and describes services in `render.yaml`. It also sells managed Postgres, Key Value and a workspace plan. Dorca Cloud covers apps, static pages, volumes and domains, with no separate workspace fee.

## Pricing

<ProviderPriceChart provider="Render" />

<ProviderPriceTable provider="Render" />

Render bills compute per service and adds a workspace plan: $0 on Hobby, $25 on Pro and $499 on Scale. The workspace fee pays for team features, autoscaling and more bandwidth, not more CPU. Bandwidth is the bigger difference: Hobby includes 5 GB, Pro 25 GB, then $0.15 per GB. Dorca Cloud includes 500 GB to 2 TB.

## What changes

Render's managed services are the main gap. Postgres and Key Value come with backups, replicas and connection pooling. Dorca Cloud has no managed database, so keep those services on Render or move them to another provider.

Render runs in Oregon, Ohio, Virginia, Frankfurt and Singapore. Dorca Cloud runs in `HEL`.

Render can run a `preDeployCommand` before a release. Dorca Cloud has no pre-deploy hook, so run migrations from CI or at app start.

## Side by side

<Row>
<Col>

<div className="mb-3 font-mono text-sm font-semibold text-zinc-900 dark:text-zinc-100">render.yaml</div>

```yaml
services:
  - type: web
    name: my-app
    runtime: docker
    plan: 1c-2g
    region: frankfurt
    healthCheckPath: /health
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        sync: false
    disk:
      name: data
      mountPath: /var/data
      sizeGB: 1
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
    size: md
    variables:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
    volumes:
      - volumeName: data
        volumePath: /var/data
        volumeSize: 1
    healthCheck:
      path: /health
      initialWait: 10000
      interval: 5000
      timeout: 120000
```

</Col>
</Row>

`name` becomes the resource key, `plan` becomes `size`, `envVars` becomes `variables`, and `disk` becomes `volumes`. A native runtime maps to `nodejs:20` or `python` with `startFile`.

## Migrate from Render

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

### 2. Export the environment

Copy the environment variables for each service from the Render dashboard. Variables marked `sync: false` in `render.yaml` only exist in the dashboard. Store the values in a password manager or CI secret store.

Postgres and Key Value need a new home. Cron jobs and background workers need a Docker resource with an HTTP port, or a separate scheduler.

### 3. Write the template

Start from `cloud init` or copy the example above. Use one resource per Render service. Keep `type: docker` if the service uses a Dockerfile.

```bash
cloud init my-app
```

Render's plan names do not carry over. Translate the CPU and RAM to a Dorca Cloud size:

| Render plan | CPU and RAM | Dorca Cloud size |
| --- | --- | --- |
| `0.5c-512mb` | 0.5 CPU, 512 MB | `sm` (1 GB, next size up) |
| `1c-2g` | 1 CPU, 2 GB | `md` |
| `2c-4g` | 2 CPU, 4 GB | `lg` |
| `4c-8g` | 4 CPU, 8 GB | `xl` |
| `4c-16g` | 4 CPU, 16 GB | `xxl` |

### 4. Set secrets

Keep placeholders in the template and set the real values in the dashboard or with the SDK after the first deploy:

```yaml
variables:
  DATABASE_URL: ${DATABASE_URL}
  STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
```

The `${...}` form does not resolve by itself. See [Environment variables and secrets](/docs/environment-variables/#secrets).

### 5. Handle managed data

If you keep Render Postgres, copy its external connection string into `DATABASE_URL` and allow connections from Dorca Cloud. If you move the database, restore a backup before the first production deploy.

To run Postgres on Dorca Cloud, use a Docker resource with a volume. Backups, replication and failover are your responsibility. See [Databases from official images](/docs/runtimes/docker/#databases-from-official-images).

### 6. Move the disk

Create a volume with the same mount path as the Render disk. Deploy once, then restore a backup. Keep the same `volumeName` on later deploys.

### 7. Deploy

```bash
cloud deploy
cloud list
cloud logs <elementId>
```

Open the generated URL before you change DNS.

### 8. Move the domain

Add the domain to the resource:

```yaml
domains:
  - domainName: app.example.com
```

Deploy, read the target with `cloud info <elementId>` or `cloud.getDomainTarget()`, and point the CNAME at it. See [Custom domains and HTTPS](/docs/domains/).

### 9. Stop Render billing

After DNS has propagated and you have a backup, suspend or delete the Render services.

<NextStep
    prevHref="/docs/compare/fly-io/"
    prevTitle="Dorca Cloud vs Fly.io"
    href="/docs/compare/heroku/"
    title="Dorca Cloud vs Heroku"
    description="Heroku dynos, buildpacks and add-ons."
/>
