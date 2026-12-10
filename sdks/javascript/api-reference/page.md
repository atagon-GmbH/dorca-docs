# JavaScript SDK API reference

Every method returns a promise that resolves to a plain object. API-level failures resolve with `success: false`
and an `error`; they are not thrown. Always check `success` before using the rest of the result.

The default endpoint is `https://api.dorca.dev`. All requests are authenticated with the token passed to the factory.

<LearningGoals>
    - Find the method for a deployment, source or element task.
    - Read a method's parameters and return shape quickly.
    - Recognise which element operations apply only to apps.
</LearningGoals>

<Note>
`onLogChange()` is the one method that is not a promise. It returns `{unsubscribe, reFetch}` immediately.
</Note>

## Methods

- **[`deploy()`](#deploy)**, Upload source and deploy in one call.
- **[`deployUpload()`](#deploy-upload)**, Start a deploy from source the server can already access.
- **[`deployStatus()`](#deploy-status)**, Poll a deployment job.
- **[`uploadOrFetchCode()`](#upload-or-fetch-code)**, Upload a local source or validate a pass-through source.
- **[`getUploadURL()`](#get-upload-url)**, Get a pre-signed URL for a source archive.
- **[`list()`](#list)**, List every element in the account.
- **[`find()`](#find)**, Look up an element by exact name.
- **[`addSecret()`](#add-secret)**, Create or update a tenant secret.
- **[`removeSecret()`](#remove-secret)**, Delete a tenant secret.
- **[`listSecrets()`](#list-secrets)**, List tenant secrets.
- **[`cloudStatus()`](#cloud-status)**, Check Dorca Cloud availability.
- **[`checkToken()`](#check-token)**, Validate the access token.
- **[`getProfile()`](#get-profile)**, Read the current tenant + user.
- **[`getDomainTarget()`](#get-domain-target)**, Compute a custom domain's DNS target.
- **[`use()`](#use)**, Select an element for the operations below.
- **[`info()`](#info)**, Read element configuration.
- **[`remove()`](#remove)**, Delete an element.
- **[`addMount()`](#add-mount)**, Attach a volume.
- **[`removeMount()`](#remove-mount)**, Detach a volume.
- **[`listMounts()`](#list-mounts)**, List attached volumes.
- **[`addVariable()`](#add-variable)**, Add or update an environment variable.
- **[`removeVariable()`](#remove-variable)**, Delete an environment variable.
- **[`listVariables()`](#list-variables)**, List environment variables.
- **[`addDomain()`](#add-domain)**, Attach a custom domain.
- **[`removeDomain()`](#remove-domain)**, Detach a custom domain.
- **[`listDomains()`](#list-domains)**, List attached domains.
- **[`getLogs()`](#get-logs)**, Read recent element logs.
- **[`onLogChange()`](#on-log-change)**, Poll for new log lines.
- **[`action()`](#action)**, Start, stop or restart an app.

## Cloud factory

```javascript
import Cloud from "dorca-js-sdk";

const cloud = Cloud(accessToken, apiEndpoint = backendURL);
```

- **`accessToken`**, Required: Yes. API token from the Dorca Cloud dashboard.
- **`apiEndpoint`**, Required: No. Dorca Cloud API base URL. Defaults to `BACKEND_URL` or `https://api.dorca.dev`.

The factory returns an object with the deployment and element methods documented below.

## deploy

Deploy a resource from a local source, Git repository, archive or registry image.

```javascript
const result = await cloud.deploy({
    deploymentId: "my-deploy-1", // optional; generated when omitted
    name: "my-app",
    type: "nodejs:20",
    source: "./",
    startFile: "index.js",
    httpPort: 3000,
    region: "HEL",
    size: "sm",
});
```

`deploy()` performs the complete workflow:

1. Generates a deployment id when `deploymentId` is missing.
2. Calls `uploadOrFetchCode(deploymentId, source)`.
3. Starts the deployment with the prepared source.
4. Polls the deployment until it finishes.
5. Returns the deployment result.

- **`name`**, Type: string. Required: Yes. Resource name. At least two characters.
- **`type`**, Type: string. Required: Yes. Runtime type, for example `nodejs:20`, `next.js`, `docker` or `html`.
- **`source`**, Type: string. Required: Yes. Local directory, local `.tar`, Git repository, HTTPS `.tar`
or `registry://...`.
- **`repoTag`**, Type: string. Required: No. Branch or tag to build when `source` is a Git repository.
Defaults to the provider's default branch.
- **`deploymentId`**, Type: string. Required: No. Unique id of at least five characters.
A seven-character id is generated when omitted.
- **`region`**, Type: string. Required: No. Defaults to `HEL`.
- **`size`**, Type: string. Required: No. Defaults to `md`. Accepted values are `sm`, `md`, `lg`, `xl`, `xxl`
and their long forms.
- **`httpPort`**, Type: integer. Required: No. Port the process listens on inside the container.
- **`startFile`**, Type: string. Required: No. Entry point for Node.js and Python apps.
- **`exposedPorts`**, Type: integer[]. Required: No. Additional ports. `httpPort` is added automatically.
- **`volumes`**, Type: object[]. Required: No. `{volumeName, volumePath, volumeSize}` mounts.
- **`domains`**, Type: object[]. Required: No. `{domainName}` custom hostnames.
- **`variables`**, Type: object. Required: No. Runtime environment variables as string key/value pairs.
- **`healthCheck`**, Type: object. Required: No. `{path, initialWait, interval, timeout}`.
- **`autofix`**, Type: boolean. Required: No. Defaults to `true`. Set to `false` to skip automatic fix attempts.

Returns the deployment result:

```json
{
  "success": true,
  "buildDone": true,
  "url": "my-app-a1b.dorca.dev",
  "resourcesName": "my-app",
  "deploymentId": "a1b2c3d"
}
```

A failed build returns `success: false` and an `error`.

## deployUpload

Start a deployment for a source that is already available to the server.
This is the lower-level call used after `uploadOrFetchCode()`.

```javascript
const job = await cloud.deployUpload({
    deploymentId: "my-deploy-1",
    name: "my-app",
    type: "nodejs:20",
    source: "upload://abc123/raw.tar",
    startFile: "index.js",
    httpPort: 3000,
});
```

It accepts the same options as `deploy()` but does not upload anything. `source` must already be an `upload://` key,
a Git repository, an HTTPS `.tar` URL or a `registry://` reference.

Returns:

```json
{
  "success": true,
  "jobId": "job_abc123"
}
```

Pass the `jobId` to `deployStatus()`.

## deployStatus

Read the state of a deployment job.

```javascript
const status = await cloud.deployStatus(job.jobId);
```

Possible statuses are `running` and `done`. When `status` is `done`, the deployment result is in `result`.

```json
{
  "success": true,
  "jobId": "job_abc123",
  "status": "done",
  "startedAt": 1764144000,
  "doneAt": 1764144060,
  "result": {
    "success": true,
    "buildDone": true,
    "url": "my-app-a1b.dorca.dev",
    "resourcesName": "my-app",
    "deploymentId": "a1b2c3d"
  }
}
```

Deployment results are available for a short time after they finish.

## uploadOrFetchCode

Upload a local source directory or archive, or validate a pass-through source.

```javascript
const upload = await cloud.uploadOrFetchCode("my-deploy-1", "./");
```

- **`deploymentId`**, Deployment id the upload belongs to.
- **`source`**, Local directory, local `.tar`, or a pass-through source.

Pass-through sources are strings starting with:

- `https://`, `http://` or `git@`
- `upload://`
- `registry://`

Local directories are uploaded as an archive. `node_modules`, `.next`, `.idea`, `.git` and `.venv`
are skipped. `.cloudignore` applies when present, otherwise `.dockerignore`. Archives over 10,000 MB are rejected.

Returns:

```json
{
  "success": true,
  "data": {},
  "key": "upload://abc123/raw.tar"
}
```

For pass-through sources the returned `key` is the original source string.

## getUploadURL

Request a pre-signed URL for uploading a source archive.

```javascript
const target = await cloud.getUploadURL();
```

Returns:

```json
{
  "success": true,
  "url": "https://...",
  "key": "upload://abc123/upload.tar"
}
```

PUT a `.tar` archive to `url`, then pass `key` as the `source` of a deployment.

## list

List every app, page and database in the account.

```javascript
const result = await cloud.list();
```

`list()` accepts an optional `elementType` argument for compatibility; the current API returns all types.

Returns `{success: true, items: [...]}`. Each item contains at least:

- **`indexKey`**, Element id used by `use()`, `cloud logs` and `cloud info`.
- **`name`**, Resource name.
- **`domain`**, Generated hostname.
- **`status`**, Current element status.
- **`lastChanged`**, Last change timestamp.

## find

Look up an element by exact name.

```javascript
const item = await cloud.find("my-app");
```

The optional second argument, `elementType`, is accepted for compatibility.
Returns the matching element or an empty body when no exact match exists.

## addSecret

Create a secret or update its value.

```javascript
await cloud.addSecret("DB_PASSWORD", "super-secret");
```

- **`name`**, Type: string. Required: Yes. Secret name. Use it in variables as `${name}`.
- **`value`**, Type: string. Required: Yes. Secret value.

You can also add secrets in the dashboard under **Settings → Secrets**. Values are never returned by the SDK.

## removeSecret

Delete a tenant secret.

```javascript
await cloud.removeSecret("DB_PASSWORD");
```

Running containers keep their current configuration.
Redeploy the app or change a variable to pick up a new secret value.

## listSecrets

List the tenant secrets.

```javascript
const result = await cloud.listSecrets();
console.log(result.results);
```

Returns `{success: true, results: [{indexKey, name}]}`. Values are not included.

## cloudStatus

Check that Dorca Cloud is reachable.

```javascript
const status = await cloud.cloudStatus();
```

Returns `{success: true}` or `{success: false, error}`.

## checkToken

Validate the token used by the client.

```javascript
const result = await cloud.checkToken();

if (!result.success || !result.isValid) {
    throw new Error("Invalid token");
}
```

Returns `{success: true, isValid: boolean}`.

## getProfile

Return information about the current session.

```javascript
const session = await cloud.getProfile();
console.log(session.tenantId, session.username, session.version);
```

Returns `{success: true, tenantId, tenantRole, userId, username, email, role, globalRole, version, server, mode}`.

## getDomainTarget

Compute the DNS target a custom domain must point to.

```javascript
const result = await cloud.getDomainTarget("app.example.com");
console.log(result.domainTarget);
```

Returns `{success: true, domainTarget: "d-....dorca.dev"}`.

## use

Select an element and return operations on it.

```javascript
const element = cloud.use("container-my-app-a1b2c3d");
```

`use()` is synchronous and returns the element API below. Element ids come from `list()`.

## info

Return the element configuration.

```javascript
const info = await element.info();
```

Apps include ports, variables, volumes, domains, size, region and capacity.
Pages include domains and background image information. The exact fields depend on the element type.

## remove

Remove the element, including its running app or static site.

```javascript
await element.remove();
```

Returns `{success: true}` or `{success: false, error}`.

## addMount

Attach a persistent volume. Apps only.

```javascript
await element.addMount("app-data", "/usr/src/app/data", 10);
```

- **`volumeName`**, Unique volume name.
- **`volumePath`**, Mount path inside the container. Normalised to an absolute path.
- **`volumeSize`**, Volume size in GB.

## removeMount

Detach a volume by name.

```javascript
await element.removeMount("app-data");
```

Returns the remaining mounts on success.

## listMounts

List the volumes attached to an app.

```javascript
const result = await element.listMounts();
console.log(result.mounts);
```

## addVariable

Add or overwrite a runtime environment variable.

```javascript
await element.addVariable("LOG_LEVEL", "debug");
```

For apps the response contains the updated variable map. Page elements store the variable on the page record.

## removeVariable

Remove an environment variable by name.

```javascript
await element.removeVariable("LOG_LEVEL");
```

## listVariables

List the environment variables of an element.

```javascript
const result = await element.listVariables();
console.log(result.variables);
```

## addDomain

Create a domain record if needed and attach it to the element.

```javascript
const result = await element.addDomain("app.example.com");
console.log(result.domainTarget);
```

Returns `{success: true, domainId, domainTarget}` on success.

## removeDomain

Detach a domain from the element. The domain record itself is not deleted.

```javascript
await element.removeDomain("app.example.com");
```

## listDomains

List the domains attached to the element.

```javascript
const result = await element.listDomains();
console.log(result.domains);
```

## getLogs

Read the most recent log lines of an element.

```javascript
const result = await element.getLogs();

if (result.success) {
    for (const entry of result.logs) {
        console.log(entry.log);
    }
}
```

At most the last 1000 lines are returned. Logs are available for apps, pages, builds and deployments.
Page logs may return an explanatory entry instead.

## onLogChange

Poll for new log lines and invoke a callback with each batch.
Nested build logs are resolved into a flat list with a `depth` value.

```javascript
const subscription = element.onLogChange((batch) => {
    if (!batch.success) return;
    for (const entry of batch.logs) {
        console.log("  ".repeat(entry.depth ?? 0) + entry.log);
    }
});

subscription.reFetch();     // fetch immediately
subscription.unsubscribe(); // final fetch and stop polling
```

This method is synchronous and returns `{unsubscribe, reFetch}`. It polls periodically. Call `unsubscribe()`
when you no longer need updates.

Log entries contain `log`, `depth`, and optionally `subElement` when the line refers to a nested element.

## action

Run a container action on an app.

```javascript
await element.action("restart");
```

Accepted actions:

- **`start`**, Set the target state to running and start the container.
- **`stop`**, Set the target state to stopped.
- **`restart`**, Restart the container.

Only apps support actions. Unknown action names and unsupported element types return an error.

## Return value summary

- **`deploy()`**, `success`, `buildDone`, `url`, `resourcesName`, `deploymentId`
- **`deployUpload()`**, `success`, `jobId`
- **`deployStatus()`**, `success`, `jobId`, `status`, `result`
- **`uploadOrFetchCode()`**, `success`, `key`, `data`
- **`getUploadURL()`**, `success`, `url`, `key`
- **`list()`**, `success`, `items`
- **`find()`**, Element or empty body
- **`addSecret()`**, `success`
- **`removeSecret()`**, `success`
- **`listSecrets()`**, `success`, `results`
- **`cloudStatus()`**, `success`
- **`checkToken()`**, `success`, `isValid`
- **`getProfile()`**, `success`, `tenantId`, `userId`, `username`, `version`
- **`getDomainTarget()`**, `success`, `domainTarget`
- **`info()`**, Element fields
- **`remove()`**, `success`
- **`addMount()`**, `success`
- **`removeMount()`**, `success`, `mounts`
- **`listMounts()`**, `success`, `mounts`
- **`addVariable()`**, `success`, `variables` (apps)
- **`removeVariable()`**, `success`, `variables` (apps)
- **`listVariables()`**, `success`, `variables`
- **`addDomain()`**, `success`, `domainId`, `domainTarget`
- **`removeDomain()`**, `success`
- **`listDomains()`**, `success`, `domains`
- **`getLogs()`**, `success`, `logs`
- **`onLogChange()`**, `{unsubscribe, reFetch}` (not a promise)
- **`action()`**, `success`

<NextStep
prevHref="/docs/sdks/javascript/"
prevTitle="Dorca Cloud JavaScript SDK"
href="/docs/guides/ci/"
title="Deploying from CI"
description="Use the SDK to gate a pipeline."
/>
