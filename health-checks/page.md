# Health checks

A health check verifies that a newly deployed container is reachable before the deployment is reported as successful. It applies to container-based app deployments (Node.js, Python, HTML and Docker). Static pages do not use the container health-check path.

<LearningGoals>
- How health-check timing works.
- Why any HTTP response counts as reachable.
- How to debug a failed check.
</LearningGoals>

## Configuration

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    healthCheck:
      path: /health
      initialWait: 5000
      interval: 5000
      timeout: 120000
```

- **`path`**, Required: Yes. Path requested on the element's HTTPS hostname.
- **`initialWait`**, Required: No. Default: `5000`. Unit: milliseconds. Delay before the first request.
- **`interval`**, Required: No. Default: `5000`. Unit: milliseconds. Delay between attempts.
- **`timeout`**, Required: No. Default: `120000`. Unit: milliseconds. Total time before the check is marked unhealthy.

Health checking is skipped when `path` is empty or missing.

## What the check does

<figure className="not-prose my-8 overflow-hidden rounded-2xl border border-zinc-200/80 bg-white shadow-sm dark:border-zinc-800">
    <img
        src="/images/health-check-timeline.svg"
        alt="Health-check timeline: after the container is deployed the platform waits initialWait, then requests the health-check path every interval. The first HTTP response of any status, including 404 or 500, marks the deployment healthy. If nothing responds before timeout, the deployment fails and rolls back."
        width={800}
        height={200}
        loading="lazy"
        className="block h-auto w-full"
    />
</figure>

The check measures **reachability**, not application correctness. Any HTTP response counts as reachable, including a `404` or `500`. This catches containers that did not start, crashed immediately, are still booting, or are unreachable through the edge.

If the check fails, the deployment result contains a health-check error. When a previous version was live, the platform rolls back to it.

## Choosing a path

Use a lightweight endpoint that proves the process is serving requests:

```javascript
app.get("/health", (req, res) => {
    res.json({status: "ok"});
});
```

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

Avoid endpoints that need a database, external API or a warm cache. They make startup slower and the deployment less reliable.

## Timing

The total wait is roughly:

```text
initialWait + (attempts × interval)
```

with `timeout` as the upper bound. A slow-starting app needs a larger `initialWait` or `timeout`:

```yaml
healthCheck:
  path: /health
  initialWait: 20000
  interval: 5000
  timeout: 180000
```

For a fast-starting static container the defaults are usually enough.

## TLS and custom domains

The check requests the public HTTPS hostname. A newly attached custom domain may not have a valid certificate yet, so the check can fail while DNS and TLS are still provisioning.

If you attach a custom domain for the first time, either:

- deploy without a health check first, confirm DNS and TLS, then add the check, or
- use a generated hostname during the first deployment.

## Disabling the health check

Remove `path`, or omit the entire block:

```yaml
# no healthCheck block
```

The deployment is then considered successful when the container has been placed.

## Checking an existing deployment

The SDK does not expose the health-check result as a separate method. Use `info()` and the deployment result:

```javascript
const info = await cloud.use(elementId).info();
console.log(info.healthCheck);

const status = await cloud.deployStatus(jobId);
console.log(status.result);
```

The CLI summary reports a failed health check, and the live log contains the failed step.

## Debugging a failed check

1. Open the live log URL from `cloud deploy` and find the health-check stage.
2. Confirm `cloud info <elementId>` shows port mappings and a domain.
3. Check that the process listens on `0.0.0.0`, not only `127.0.0.1`.
4. Confirm the code uses the same port as `httpPort`.
5. Open `https://<element-domain><path>` yourself.
6. Increase `initialWait` if the app needs more startup time.
7. For a new custom domain, wait for DNS and TLS, then redeploy.

### It works locally but not in the health check

Common causes:

- **Binding to `localhost`**, Bind to `0.0.0.0`.
- **Wrong port**, Align the server listen port and `httpPort`.
- **Missing runtime variable**, Add it under `variables`.
- **Slow dependency startup**, Raise `initialWait` or `timeout`.
- **Custom domain DNS/TLS not ready**, Wait, then redeploy.
- **Mount hides the app**, Mount a data directory, not the app root.

<QuickCheck
    question="Your health endpoint returns HTTP 500, but the health check still passes. Why?"
    options={["500 is the new 200, and the health check has accepted chaos", "The check only tests reachability, not the status code", "The health check is disabled"]}
    answer={1}
>
The check tests reachability, not correctness. Any HTTP response counts as reachable, including `404` and `500`. Make the endpoint meaningful if you want to detect application errors.
</QuickCheck>

<Recap>
- Health checks apply to container-based app deployments.
- `initialWait`, `interval` and `timeout` are milliseconds.
- Any HTTP response counts as reachable.
- A failed check can trigger rollback to the previous image.
</Recap>

<NextStep
    prevHref="/docs/deployments/"
    prevTitle="Deployments and jobs"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Put the app behind your own hostname."
/>
