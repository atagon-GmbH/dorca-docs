# Dorca Cloud FAQ

Short answers to questions that come up while you're getting started or running apps on Dorca Cloud.

## Platform basics

### What is Dorca Cloud?

Dorca Cloud is a cloud application platform. You describe apps, static sites and databases in a `template.yaml`,
then deploy them with the `cloud` CLI or the JavaScript SDK.

It builds your source, runs containers or publishes static files,
gives each element an HTTPS hostname and exposes logs and element information through the CLI and SDK.

Start with [Dorca Cloud essentials](/docs/essentials/).

### Do I need Docker or Kubernetes?

No. Supported runtimes such as Node.js, Python, HTML, React, Next.js, Vue and Angular are built for you.

Use the [`docker` runtime](/docs/runtimes/docker/) only when your stack is not covered or you need custom build steps.

### Do I need a `template.yaml`?

Yes for the CLI. A deployment needs a resource definition, and `template.yaml`
is the standard way to keep those definitions in version control.

You can create one with [`cloud init`](/docs/cli/#cloud-init), write it by hand,
or call the SDK with the same fields as an object.

### Can I deploy more than one app from one repository?

Yes. Add one resource per deployable app, page or database. Use [`source` and `rootDir`](/docs/guides/monorepos/)
to point at the right package.

Deploy each app as its own resource rather than running several processes in one container.
Separate resources give you separate logs, restarts, health checks and scaling.

### Is there a free tier?

There is no free plan at the moment. The smallest plan is Small, starting at €6 per month.
See the [pricing page](/pricing/) for current plans and included usage.

### Can I deploy from Git instead of a local folder?

Yes. Set `source` to a GitHub, GitLab, Bitbucket Cloud or Azure DevOps repository URL, or a provider-style `owner/repo`
string.

The deploy still runs when you trigger it with `cloud deploy` or the SDK. See [Source code and uploads](/docs/source/).

## Runtimes and frameworks

### Which languages and frameworks are supported?

- **Node.js**, Express, Fastify, NestJS, plain Node servers
- **Python**, Flask, FastAPI, Django and other Python servers
- **HTML**, Plain static files or a pre-built folder
- **React, Next.js, Vue, Angular**, Static frontend builds
- **Docker**, Any language or framework with a Dockerfile

If a runtime is not listed, use `docker`.

### Does the Next.js runtime support server-side rendering?

No. The Next.js runtime publishes a static export. It cannot run server components, route handlers,
server actions or incremental regeneration at request time.

Use `output: 'export'` in the Next config. If you need a live Node.js server, use the `nodejs` or `docker` runtime.

### Can I deploy a Laravel, Rails, Go or .NET app?

Yes, through the Docker runtime. Commit a Dockerfile that installs dependencies, builds the app,
exposes an HTTP port and starts the server.

### Can I use PostgreSQL, MySQL, MongoDB or Redis?

There is no managed database runtime. You can run any of them as a `docker` or `dockerImage`
resource with a [persistent volume](/docs/volumes/), or use an external managed database and connect from your app.
See [Databases from official images](/docs/runtimes/docker/#databases-from-official-images).

### Can I run a background worker or cron job?

There is no dedicated worker or cron runtime. The Docker runtime still expects an HTTP port (`httpPort` or an `EXPOSE`
instruction), so a pure worker needs an exposed health or admin port, or a custom setup.

Cron scheduling is not built in. Run background work as a Docker process and trigger it externally,
or use a dedicated scheduler service.

## Deployments and logs

### What is the difference between a deployment id and an element id?

A **deployment id** identifies one build-and-release attempt. An **element id** identifies the app,
page or database that persists after the deploy.

Use the deployment id for the live-log URL and the element id for `cloud logs`, `cloud info`, `cloud remove`
and `cloud.use()`.

### Where can I see build logs?

The CLI streams logs while it runs and prints a live-log URL:

```text
https://my.dorca.dev/d/<deploymentId>
```

Afterward:

```bash
cloud logs <elementId>
```

At most the last 1000 lines are returned per read. See [Deployments and jobs](/docs/deployments/).

### Why did my deploy fail?

Open the build log and find the failed step. Common causes:

- missing `package.json` or `requirements.txt`,
- missing start file,
- wrong `httpPort`,
- app listening on `127.0.0.1` instead of `0.0.0.0`,
- missing Next.js static export,
- failed health check.

See [Troubleshooting](/docs/troubleshooting/).

### Can I roll back to a previous version?

If a previous version exists, it keeps serving traffic while the failed deploy is reported.

There is no separate rollback command. To return to an earlier version, redeploy the earlier source or commit.

### Does a failed deploy take my app down?

Dorca Cloud keeps the previous element running when it can, then attempts rollback.
A failed build should not replace the live app with a broken image.

Test the health check and rollback path in staging before relying on it in production.

### Can I deploy only one resource from a multi-resource template?

The CLI deploys every resource in the file. Put the resource in a separate template file and deploy that file:

```bash
cloud deploy ./config/api.template.yaml
```

The SDK can deploy a single resource directly.

### What is autofix?

Autofix can try to repair a failed build automatically. It is enabled by default.

It helps with simple project mistakes but does not replace reading the log. Disable it with `autofix: false`.

## Domains and TLS

### How do I add a custom domain?

Add a `domains` entry:

```yaml
domains:
  - domainName: app.example.com
```

Point a `CNAME` record at the `domainTarget` returned by the platform. See [Custom domains and HTTPS](/docs/domains/).

### Can I use a root domain without `www`?

Yes, if your DNS provider supports a root-level CNAME or an equivalent. Some providers offer CNAME flattening or ALIAS/ANAME records at the apex, [Cloudflare](https://developers.cloudflare.com/dns/cname-flattening/), [DNSimple](https://support.dnsimple.com/articles/alias-record/), [AWS Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html) and [Bunny DNS](https://bunny.net/docs/dns/records) are common examples. If your provider doesn’t, use a subdomain such as `www`.

## Data and storage

### Do files written by my app survive a deploy?

Only if they are on a [persistent volume](/docs/volumes/).
The container filesystem is replaced when the container is recreated.

### Are database backups included?

There is no managed database service, so backups are your responsibility.
If you run a database as a container, back it up independently and test the restore.

A volume protects against container replacement, not against application bugs or accidental deletion.

### How do I connect my app to a database?

Run the database as a container or use an external managed database, read its hostname and port,
then pass the connection string to the app:

```yaml
variables:
  DATABASE_URL: postgres://app:password@<db-host>:5432/app
```

Dorca Cloud doesn't create implicit links between resources.

### Is the database reachable from the internet?

A database container exposes the port you configure on the element.
Treat the database as reachable and protect it with a strong password.
Private-only networking is not documented as a built-in feature.

## Sizes, regions and scaling

### What sizes are available?

- **`sm`**, CPU: 1 core. RAM: 1 GB
- **`md`**, CPU: 1 core. RAM: 2 GB
- **`lg`**, CPU: 2 cores. RAM: 4 GB
- **`xl`**, CPU: 4 cores. RAM: 8 GB
- **`xxl`**, CPU: 4 cores. RAM: 16 GB

Defaults to `md`. See [`template.yaml`](/docs/template/#sizes-and-regions).

### Which regions are available?

`HEL` only. It is the default.

### Can I scale horizontally?

Scaling is currently vertical: choose a larger `size` and redeploy.
Horizontal autoscaling is not documented as a built-in feature.

## Security and accounts

### How do I create an API token?

Create one in the dashboard and pass it to `cloud login` or `Cloud(token)`.
Tokens are longer than 10 characters and contain `::`.

### How should I store secrets?

Use the tenant secret store and reference the secret from a variable:

```yaml
variables:
  STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
```

Add and remove secrets in the dashboard under **Settings → Secrets**, with `cloud secrets`, or with the SDK. The `${...}` reference is resolved when the container configuration is written, so redeploy the app or change a variable after rotating a secret.

See [Environment variables](/docs/environment-variables/).

### Are environment variables available during the build?

`variables` are injected into the running container at runtime. They are not Docker build arguments.

If the build needs a secret, use a Dockerfile with the appropriate build mechanism.

### Can I use a private Git repository?

Yes. Connect the Git provider in the dashboard so the platform can resolve credentials,
then use the repository URL as `source`.

## Limits and retention

### What is the source upload limit?

10,000 MB per archive.

### What is excluded from uploads?

`node_modules`, `.next`, `.idea`, `.git` and `.venv` are always excluded. Add more patterns in `.cloudignore`,
or `.dockerignore` when no `.cloudignore` exists.

`.gitignore` is not used by the uploader.

### What are the log limits?

- At most the last 1000 lines are returned per read.
- Finished deployment jobs stay in memory for a few minutes. Save the result if you need it longer.

## Getting help

### Where should I look first?

- [Troubleshooting](/docs/troubleshooting/) for failed deploys and build errors.
- [Deployments and jobs](/docs/deployments/) for logs, ids and rollback.
- [Learning path](/docs/learning-path/) if you are new to the platform.

### What should I include when asking for help?

- The resource block from `template.yaml` with secrets removed.
- The full build log or live-log URL.
- The output of `cloud info <elementId>`.
- The command you ran and the time of the failure.

<NextStep
    prevHref="/docs/troubleshooting/"
    prevTitle="Troubleshooting"
    href="/docs/glossary/"
    title="Glossary"
    description="Look up the terms used across the docs."
/>
