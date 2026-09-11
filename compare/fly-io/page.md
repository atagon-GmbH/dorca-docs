# Dorca Cloud vs Fly.io

Fly.io runs containers as Machines in regions around the world. You choose the machine size and region, and you can stop a Machine when it is idle. Dorca Cloud uses one `template.yaml` and a fixed monthly plan.

## Pricing

<ProviderPriceChart provider="Fly.io" />

<ProviderPriceTable provider="Fly.io" />

Fly.io bills per second. The table assumes a Machine that runs all month; a Machine that stops when idle costs less. Volumes cost $0.15 per GB per month, egress costs $0.02 to $0.12 per GB, and a dedicated IPv4 costs $2 per month. Dorca Cloud includes 0.5 GB of volume and 500 GB to 2 TB of bandwidth.

## What changes

Fly.io has more regions and can stop an idle Machine. Dorca Cloud runs in `HEL` and keeps the app running.

Fly builds a container image. Dorca Cloud can build your Dockerfile, or use a runtime such as `nodejs:20` and start the process for you.

Fly also sells Managed Postgres. Dorca Cloud does not. Keep the database on Fly.io, move it to another provider, or run Postgres as a `docker` resource with a volume and handle backups yourself.

## Side by side

<Row>
<Col>

<div className="mb-3 font-mono text-sm font-semibold text-zinc-900 dark:text-zinc-100">fly.toml</div>

```toml
app = "my-app"
primary_region = "hel"

[build]
  dockerfile = "Dockerfile"

[env]
  NODE_ENV = "production"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = "stop"
  auto_start_machines = true

[[http_service.checks]]
  path = "/health"
  interval = "10s"
  timeout = "2s"
  grace_period = "5s"

[[vm]]
  size = "shared-cpu-1x"
  memory = "1gb"

[[mounts]]
  source = "data"
  destination = "/data"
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
    variables:
      NODE_ENV: production
    volumes:
      - volumeName: data
        volumePath: /data
        volumeSize: 1
    healthCheck:
      path: /health
      initialWait: 10000
      interval: 5000
      timeout: 120000
```

</Col>
</Row>

`app` becomes the resource key, `primary_region` becomes `region`, and `[[vm]]` becomes `size`. If the app has no Dockerfile, use `nodejs:20` or `python` and set `startFile`.

## Migrate from Fly.io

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

### 2. List what you need to move

```bash
fly secrets list
fly volumes list
fly ips list
```

`fly secrets list` shows names, not values. Get the values from the Fly.io dashboard or from the service that created them. Note any Managed Postgres or other service you need to replace.

### 3. Write the template

Start from `cloud init` or copy the example above. Map one Fly app to one resource. Keep `type: docker` if you have a Dockerfile.

```bash
cloud init my-app
```

### 4. Set secrets

Keep placeholders in the template and set the real values in the dashboard or with the SDK after the first deploy:

```yaml
variables:
  DATABASE_URL: ${DATABASE_URL}
  STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
```

The `${...}` form does not resolve by itself. See [Environment variables and secrets](/docs/environment-variables/#secrets).

### 5. Move the volume

Use the same mount path as the Fly mount. Deploy once so the volume exists, then restore a backup. With no backup, copy the files out before you remove the app:

```bash
fly ssh console -a my-app
```

Keep the same `volumeName` on every deploy.

### 6. Deploy

```bash
cloud deploy
cloud list
cloud logs <elementId>
```

Open the generated URL before you change DNS. A failed health check usually means the app listens on the wrong port or on `127.0.0.1` instead of `0.0.0.0`.

### 7. Move the domain

Add the domain to the resource:

```yaml
domains:
  - domainName: app.example.com
```

Deploy again, read the target with `cloud info <elementId>` or the SDK, and point the DNS record at it. See [Custom domains and HTTPS](/docs/domains/).

### 8. Stop Fly.io billing

After DNS has propagated and you have a backup, remove the Fly app:

```bash
fly apps destroy my-app
```

<NextStep
    prevHref="/docs/compare/"
    prevTitle="Compare platforms"
    href="/docs/compare/render/"
    title="Dorca Cloud vs Render"
    description="Render's workspace fee, bandwidth and managed database."
/>
