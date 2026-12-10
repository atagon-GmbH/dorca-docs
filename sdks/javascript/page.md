# Dorca Cloud JavaScript SDK

The JavaScript SDK is the same deployment API the CLI uses, packaged for Node.js. It uploads local source archives and returns plain result objects with a `success` flag.

Reach for the SDK when you want to deploy from a script or CI job, generate deployment ids yourself, manage domains, volumes and variables after a deploy, or stream logs into another system. For interactive deploys, the [CLI](/docs/cli/) is usually faster.

<LearningGoals>
- Authenticate and create a client.
- Deploy a resource with `deploy()`.
- Understand when source is uploaded versus passed through.
- Manage an element and stream its logs.
- Store and reference tenant secrets.
- Recognise and handle an API failure.
</LearningGoals>

## Before you begin

- A Dorca Cloud account and an API token.
- Node.js 18 or newer.
- A project directory with a `package.json` if you are deploying a Node.js app.

<Note>
    The SDK returns API failures as `{success: false, error}` instead of throwing. Check `success` before reading the rest of the result.
</Note>

## Installation

```bash
npm install dorca-js-sdk
```

The package is an ES module. Add `"type": "module"` to your `package.json`, or use a `.mjs` file:

```javascript
import Cloud from "dorca-js-sdk";
```

## Authentication

Create an API token in the Dorca Cloud dashboard. Pass it as the first argument to the factory:

```javascript
import Cloud from "dorca-js-sdk";

const cloud = Cloud("YOUR_ACCESS_TOKEN");
```

The second argument optionally overrides the API endpoint:

```javascript
const cloud = Cloud("YOUR_ACCESS_TOKEN", "https://api.dorca.dev");
```

For local development, set `BACKEND_URL` instead of hard-coding an endpoint:

```bash
BACKEND_URL=http://127.0.0.1:3003 node deploy.js
```

## Deploy your first app

```javascript
import Cloud from "dorca-js-sdk";

const cloud = Cloud(process.env.DORCA_TOKEN);

const result = await cloud.deploy({
    name: "my-app",
    type: "nodejs:20",
    source: "./",
    startFile: "index.js",
    httpPort: 3000,
    region: "HEL",
    size: "sm",
});

if (!result.success) {
    console.error(result.error);
    process.exit(1);
}

console.log("Live at", result.url);
```

`deploy()` accepts the same fields as a `template.yaml` resource, plus `deploymentId`:

- **`name`**, Required: Yes. Resource name. Used as the app or page name.
- **`type`**, Required: Yes. Runtime type, for example `nodejs:20`, `next.js` or `html`.
- **`source`**, Required: Yes. Local directory, `.tar`, Git repository, HTTPS `.tar` or `registry://...`.
- **`repoTag`**, Required: No. Branch or tag for a Git source. Defaults to the provider's default branch.
- **`deploymentId`**, Required: No. Unique deployment id of at least five characters. A seven-character id is generated when omitted.
- **`region`**, Required: No. Defaults to `HEL`.
- **`size`**, Required: No. Defaults to `md`.
- **`httpPort`**, Required: No. Port the process listens on inside the container.
- **`startFile`**, Required: No. Entry point for Node.js and Python apps.
- **`exposedPorts`**, Required: No. Additional ports. `httpPort` is added automatically.
- **`volumes`**, Required: No. Array of `{volumeName, volumePath, volumeSize}` mounts.
- **`domains`**, Required: No. Array of `{domainName}` custom hostnames.
- **`variables`**, Required: No. Map of runtime environment variables.
- **`healthCheck`**, Required: No. `{path, initialWait, interval, timeout}` health check.
- **`autofix`**, Required: No. Defaults to `true`. Set to `false` to skip automatic fix attempts.

The returned object contains `success`, `url`, `resourcesName` and `deploymentId`. Failures contain `success: false` and an `error`.

## How source upload works

`deploy()` first calls `uploadOrFetchCode(deploymentId, source)`:

- A local directory is uploaded as a source archive. Paths resolve from `process.cwd()`.
- A local file ending in `.tar` is uploaded directly.
- A string starting with `https://`, `http://`, `git@`, `upload://` or `registry://` is passed through unchanged to Dorca Cloud.
- A normal local file that is neither a directory nor a `.tar` fails.

The archive excludes `node_modules`, `.next`, `.idea`, `.git` and `.venv`. If `.cloudignore` exists in the current working directory, its patterns are applied. Otherwise `.dockerignore` is used. Archives are limited to 10,000 MB.

To upload source without starting a build, call `uploadOrFetchCode()` yourself:

```javascript
const upload = await cloud.uploadOrFetchCode("deploy-2026-11-25", "./");
if (!upload.success) throw new Error(upload.error);

console.log(upload.key); // upload://...
```

## Asynchronous deployments

`deploy()` is a convenience wrapper around three lower-level methods:

```javascript
import Cloud from "dorca-js-sdk";

const cloud = Cloud(process.env.DORCA_TOKEN);
const deploymentId = "deploy-2026-11-25";

const upload = await cloud.uploadOrFetchCode(deploymentId, "./");
if (!upload.success) throw new Error(upload.error);

const job = await cloud.deployUpload({
    deploymentId,
    name: "my-app",
    type: "nodejs:20",
    source: upload.key,
    startFile: "index.js",
    httpPort: 3000,
});
if (!job.success) throw new Error(job.error);

let status = await cloud.deployStatus(job.jobId);
while (status.success && status.status !== "done") {
    await new Promise((resolve) => setTimeout(resolve, 2500));
    status = await cloud.deployStatus(job.jobId);
}

console.log(status.result);
```

<InlineSvg name="sdk-async-deploy.svg" />

Finished deployments are available for a short time. Persist the result if you need it later.

## Working with elements

Every app, page and database is an element. `cloud.list()` returns all elements, and `cloud.use(elementId)` returns operations on one of them:

```javascript
const elements = await cloud.list();
const elementId = elements.items[0].indexKey;

const element = cloud.use(elementId);

const info = await element.info();
const logs = await element.getLogs();
```

Element operations:

```javascript
// Variables
await element.addVariable("LOG_LEVEL", "debug");
await element.addVariable("FEATURE_FLAG", "on");
await element.removeVariable("LOG_LEVEL");
await element.listVariables();

// Volumes (apps only)
await element.addMount("app-data", "/usr/src/app/data", 10);
await element.removeMount("app-data");
await element.listMounts();

// Domains
const added = await element.addDomain("app.example.com");
console.log(added.domainTarget);
await element.removeDomain("app.example.com");
await element.listDomains();

// Container actions (apps only)
await element.action("restart"); // "start", "stop" or "restart"

// Remove the element completely
await element.remove();
```

To find the required DNS target for a domain before attaching it:

```javascript
const target = await cloud.getDomainTarget("app.example.com");
console.log(target.domainTarget);
```

Point a `CNAME` record for `app.example.com` at that value. TLS is provisioned after the record resolves.

## Secrets

Secrets belong to your tenant and live outside the deployment template. You can create them in the dashboard under **Settings → Secrets** or from the SDK:

```javascript
await cloud.addSecret("DB_PASSWORD", "super-secret");

const result = await cloud.listSecrets();
console.log(result.results);

await cloud.removeSecret("DB_PASSWORD");
```

`listSecrets()` returns names and ids only. To use a secret, reference it from a variable:

```yaml
variables:
  DB_PASSWORD: ${DB_PASSWORD}
  DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
```

The platform resolves the reference before writing the container configuration. If the secret is missing, the deployment fails instead of starting with a literal placeholder. Redeploy the app or change a variable after updating a secret.

## Streaming logs

`onLogChange()` polls the element and calls your callback with new log entries. Nested build logs are resolved automatically. Call `reFetch()` if you need the first batch immediately:

```javascript
const subscription = cloud.use(elementId).onLogChange((batch) => {
    if (!batch.success) return;
    for (const entry of batch.logs) {
        const indent = "  ".repeat(entry.depth ?? 0);
        console.log(`${indent}${entry.log}`);
    }
});

// Stop polling when you are done.
subscription.unsubscribe();
```

`unsubscribe()` performs one final fetch and clears the interval. Call `subscription.reFetch()` to request the next batch immediately.

## Error handling

Most methods return an object instead of throwing:

```javascript
const result = await cloud.deploy({...});

if (!result.success) {
    console.error(result.error ?? "Unknown deployment error");
}
```

A result can also be a successful API call with a domain-level error, so check both `success` and any method-specific field such as `isValid` in `checkToken()`.

Useful system methods:

```javascript
await cloud.cloudStatus(); // Dorca Cloud availability
await cloud.checkToken();  // { success, isValid }
await cloud.getProfile();   // { tenantId, username, version, ... }
await cloud.list();        // all elements
await cloud.find("my-app"); // exact-name lookup
```

## Configuration

The SDK reads two environment variables and exports their resolved values:

- **`BACKEND_URL`**, Default: `https://api.dorca.dev`. Purpose: Dorca Cloud API endpoint.
- **`FRONTEND_URL`**, Default: `https://dorca.dev`. Purpose: Dashboard base URL.

```javascript
import Cloud, { backendURL, frontendURL } from "dorca-js-sdk";

console.log(backendURL, frontendURL);
```

For the full method list, see the [JavaScript SDK API reference](/docs/sdks/javascript/api-reference/).

<QuickCheck
    question="After await cloud.deploy(...), what should you check before reading result.url?"
    options={["result.success", "result.url itself", "result.vibes.overallMood"]}
    answer={0}
>
Check `result.success`. API-level failures resolve with `{success: false, error}` rather than throwing, so reading `url` without checking can hide the error.
</QuickCheck>

<Recap>
- Create a client with `Cloud(token)`.
- `deploy()` uploads source, starts a job and polls it.
- Check `result.success` before using any other field.
- Use `cloud.use(elementId)` for domains, volumes, variables and logs.
- Set `BACKEND_URL` and `FRONTEND_URL` to point at another environment.
</Recap>

<NextStep
    prevHref="/docs/sdks/"
    prevTitle="SDKs"
    href="/docs/sdks/javascript/api-reference/"
    title="JavaScript SDK API reference"
    description="Look up every method and return shape."
/>
