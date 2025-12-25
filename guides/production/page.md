# Going to production

A first deploy is easy. A production setup needs a little more care. Work through this checklist before you point real traffic at a Dorca Cloud app.

## 1. Keep the template in version control

Commit `template.yaml` with the code it deploys:

```text
my-app/
├── template.yaml
├── src/
├── package.json
└── .cloudignore
```

Review template changes like any other code change. A changed `type`, `source`, `httpPort` or volume path is an infrastructure change.

Use one template per environment when the values differ:

```text
config/
├── staging.template.yaml
└── production.template.yaml
```

## 2. Pin versions

Pin the runtime and dependencies:

```yaml
type: nodejs:20
```

- Use a Node.js version your app is tested against.
- Commit the lockfile for your package manager.
- Pin the Python image with `python` or `python:3` according to your dependencies.
- Pin a database image, such as `FROM postgres:17` in a Dockerfile, to the major version you have tested.

Floating major versions can change behaviour between deploys.

## 3. Keep secrets out of the template

Never commit production passwords or API keys:

```yaml
variables:
  DATABASE_URL: ${DATABASE_URL}
  STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
```

`${...}` is a placeholder, not a secret resolver. Set the real values through the dashboard or SDK, or generate a temporary template in CI.

See [Environment variables](/docs/environment-variables/).

## 4. Make the app reachable

Production web apps must:

- listen on the port in `httpPort`,
- bind to `0.0.0.0`, not `127.0.0.1`,
- answer a health endpoint quickly,
- survive a container restart without local state.

```yaml
httpPort: 3000
healthCheck:
  path: /health
  initialWait: 10000
  interval: 5000
  timeout: 120000
```

See [Health checks](/docs/health-checks/).

## 5. Plan for data

Containers are replaceable. Anything written to the container filesystem is lost when the container is replaced.

- Use a [volume](/docs/volumes/) for uploads or local files.
- Run a database as a container with a volume, or connect to an external managed database.
- Keep independent backups for anything you cannot recreate.
- Do not mount a volume over the application directory.

## 6. Size the resources

Choose a size that leaves headroom for traffic and memory spikes:

- **`sm`**, CPU: 1 core. RAM: 1 GB
- **`md`**, CPU: 1 core. RAM: 2 GB
- **`lg`**, CPU: 2 cores. RAM: 4 GB
- **`xl`**, CPU: 4 cores. RAM: 8 GB
- **`xxl`**, CPU: 4 cores. RAM: 16 GB

Start smaller, watch the app, then resize. A Node.js process running out of memory is a common cause of restart loops.

Only `HEL` is currently available as a region.

## 7. Attach a custom domain

Use the generated hostname for testing, then attach your own domain:

```yaml
domains:
  - domainName: app.example.com
```

Point a `CNAME` at the returned target and wait for DNS and TLS before enabling a health check against the custom domain.

See [Custom domains and HTTPS](/docs/domains/).

## 8. Deploy from CI

Use the SDK in CI when the pipeline must fail on a failed deployment:

```javascript
const result = await cloud.deploy({ /* resource */ });
if (!result.success) process.exit(1);
```

See [Deploying from CI](/docs/guides/ci/) for the full setup.

## 9. Decide how to handle autofix

`autofix` is enabled by default and can try to repair a failed build automatically. It helps with simple mistakes.

For production, consider disabling it while debugging deterministic build failures:

```yaml
autofix: false
```

Always read the build log. Autofix is not a replacement for fixing the project.

## 10. Have a rollback plan

A failed deploy keeps the previous element running when possible, and rolls back automatically. Still, know how to recover:

- Re-deploy the last known-good commit.
- Check `cloud info <elementId>` and the dashboard for the running image.
- Keep database backups before destructive changes.
- Test the rollback path in staging.

## 11. Clean up

- Remove unused elements with `cloud remove <elementId>`.
- Detach unused volumes deliberately; do not assume they disappear with a container.
- Remove stale domains or point them at the correct element.
- Rotate tokens and secrets regularly.

## Production checklist

- [ ] `template.yaml` is committed and reviewed.
- [ ] Runtime and dependency versions are pinned.
- [ ] Secrets are stored outside the repository.
- [ ] The app binds to `0.0.0.0` and the correct `httpPort`.
- [ ] A health endpoint exists and is configured.
- [ ] Persistent data uses volumes or an external database.
- [ ] Backups exist for important data.
- [ ] A custom domain and TLS are configured.
- [ ] CI fails the job when a deployment fails.
- [ ] Logs are collected somewhere durable.
- [ ] A rollback or redeploy procedure is documented.
- [ ] The app works after a restart with a fresh container.

<QuickCheck
    question="Which two things should you verify before removing the database resource?"
    options={["The data is backed up and no app still uses it", "The database has a health check and a domain", "Check that the database has had its nap and is wearing pyjamas"]}
    answer={0}
>
That the data is backed up somewhere independent, and that no app is still using the database. Removing the element deletes the container and its data.
</QuickCheck>

<NextStep
    prevHref="/docs/guides/gitlab-ci/"
    prevTitle="Deploy with GitLab CI"
    href="/docs/troubleshooting/"
    title="Troubleshooting"
    description="Fix the most common build, source and health-check errors."
/>
