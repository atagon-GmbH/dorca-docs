# Deployments, jobs and rollbacks

A deployment is one attempt to build and release one resource. It has its own id, runs as an asynchronous job and ends with a result object. The resource it creates or updates is an element with a separate element id.

<LearningGoals>
- How deployment ids and element ids differ.
- How the CLI and SDK track a build job.
- What autofix and rollback do.
</LearningGoals>

## Deployment ids and element ids

- **Deployment id**, Example: `a1b2c3d`. Used for: Logs, live progress, one build attempt.
- **Element id**, Example: `container-my-app-a1b2c3d`. Used for: `cloud logs`, `cloud info`, `cloud remove`, SDK `use()`.

Deployment ids must be unique and at least five characters long. Reusing an id fails with an “already exists” error. The CLI generates a new id for every resource on every run. The SDK generates a seven-character id when you omit `deploymentId`.

Element ids come from `cloud list()` or the dashboard. They stay stable when you re-deploy the same resource name.

## Synchronous and asynchronous deployments

The CLI and the SDK convenience method are synchronous from the caller's point of view:

```bash
cloud deploy
```

```javascript
const result = await cloud.deploy({ /* resource fields */ });
```

Behind the scenes both use the same asynchronous API:

<Flow
    items={[
        "upload source",
        "start job",
        "poll status",
        "return result",
    ]}
/>

Use the lower-level SDK methods when you need to upload once and start several builds, or integrate with your own job system:

```javascript
const upload = await cloud.uploadOrFetchCode("build-1", "./");
const job = await cloud.deployUpload({
    deploymentId: "build-1",
    name: "my-app",
    type: "nodejs:20",
    source: upload.key,
    startFile: "index.js",
    httpPort: 3000,
});

let status = await cloud.deployStatus(job.jobId);
while (status.success && status.status === "running") {
    await new Promise((resolve) => setTimeout(resolve, 2500));
    status = await cloud.deployStatus(job.jobId);
}

console.log(status.result);
```

Copy the result into your own system if you need to keep it.

## Build progress

The log shows validation, source preparation, the build and placement. The exact messages depend on the runtime.

If something fails, the log and the result contain an error. Start there rather than guessing which part of the system failed.

## Logs and live progress

The CLI prints a live-log URL immediately:

```text
https://my.dorca.dev/d/a1b2c3d
```

It also streams new log lines into the terminal while the build runs. After the command finishes, inspect logs with:

```bash
cloud logs <elementId>
```

The SDK exposes the same information:

```javascript
const logs = await cloud.use(elementId).getLogs();
console.log(logs.logs);

const subscription = cloud.use(elementId).onLogChange((batch) => {
    for (const entry of batch.logs) {
        console.log(entry.log);
    }
});
```

At most the last 1000 lines are returned per read.

## Re-deploying

A deployment with an existing `name` updates the existing element instead of creating a duplicate:

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

Each run gets a new deployment id but reuses `my-app` as the resource name. Domains, volumes and variables are merged into the existing app. Values that are removed from the template are not automatically removed from the app.

## Autofix

`autofix` is enabled by default. If a build fails, Dorca Cloud may try a small automatic repair before reporting the failure.

Autofix is useful for beginner mistakes. It is not a substitute for the log. Disable it while debugging deterministic errors:

```yaml
autofix: false
```

Then fix the project and run the deployment again.

## Rollback

If a deployment fails after a previous version was live, the previous version keeps serving traffic. Rollback protects the running service; it does not repair the source code. The next deployment starts from the same source and must fix the underlying problem.

## Multiple resources

`cloud deploy` processes resources sequentially in file order. Each resource has its own deployment id and result. A failure in one resource does not stop the remaining resources.

There are no implicit links between resources. If an app needs a database connection, pass it explicitly:

```yaml
Resources:
  api:
    type: nodejs:20
    source: ./services/api
    startFile: index.js
    httpPort: 3000
    variables:
      DATABASE_URL: postgres://app:secret@orders-db:5432/orders
```

The database hostname and credentials must match the database resource you deployed.

## Removing a deployment or element

`cloud remove <elementId>` removes the element and its runtime:

```bash
cloud list
cloud remove container-my-app-a1b2c3d
```

Removal deletes the element and its running app or static site. Check that any data you need is safe before removing a resource with a volume.

## Result reference

- **`success`**, Whether the deployment completed successfully.
- **`url`**, Public hostname of the deployed element.
- **`resourcesName`**, Resource name from the template key.
- **`deploymentId`**, Id of this deployment attempt.
- **`error`**, Human-readable error on failure.

<NextStep
    prevHref="/docs/howDoesItWork/"
    prevTitle="How Dorca Cloud works"
    href="/docs/health-checks/"
    title="Add a health check"
    description="Make sure a deploy is reachable before it replaces the live app."
/>
