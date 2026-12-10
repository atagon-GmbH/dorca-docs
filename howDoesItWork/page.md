# How Dorca Cloud works

Dorca Cloud takes a declarative `template.yaml`, turns each resource into a deployment and places the result on managed infrastructure. This page covers what happens between `cloud deploy` and a live URL, without the implementation details you don't need.

<LearningGoals>
- Describe what happens after `cloud deploy`.
- Know when source is uploaded and when it is fetched.
- Understand how health checks, autofix and rollback behave.
- Distinguish a deployment from the element it creates.
</LearningGoals>

## The short version

1. The CLI reads `template.yaml` and takes every entry under `Resources`.
2. The source is prepared.
3. Dorca Cloud builds the resource.
4. The result is placed behind a public hostname.
5. A health check confirms reachability, then the deployment returns a live URL.

<KeyIdea>
    A failed build doesn't delete the running app. The previous version keeps serving traffic while Dorca Cloud reports the failure, tries a repair, or rolls back.
</KeyIdea>

## What happens during a deploy

1. **Read the template.** `cloud deploy` parses the YAML file and validates its structure.
2. **Prepare the source.** Local files are uploaded, a Git repository is fetched, or a registry image is pulled.
3. **Build the resource.** Dorca Cloud checks the project, installs what it needs and produces the runnable app or static site.
4. **Place it.** The result gets a public HTTPS hostname.
5. **Check it.** If a health check is configured, Dorca Cloud confirms the new version is reachable before reporting success.

The CLI shows the log while this runs and prints a live-log URL:

```text
https://my.dorca.dev/d/<deploymentId>
```

The SDK can start the same deployment and poll it until it finishes.

## What gets uploaded

When you deploy a local folder, Dorca Cloud uploads only what the build needs. These are always skipped:

- `node_modules/`
- `.next/`
- `.idea/`
- `.git/`
- `.venv/`

Add more exclusions with `.cloudignore`, or `.dockerignore` when no `.cloudignore` exists. A `.gitignore` file is not used for uploads.

Uploads are limited to 10,000 MB. See [Source code and uploads](/docs/source/).

## Health checks

A health check is optional. When `healthCheck.path` is set, Dorca Cloud requests that path over HTTPS until the app responds or the timeout is reached.

Any HTTP response counts as reachable. The check is about connectivity, not the status code.

A successful deployment returns a result like this:

```json
{
  "success": true,
  "url": "my-app-a1b.dorca.dev",
  "deploymentId": "a1b2c3d"
}
```

A failed deployment returns `success: false` and an error.

## Autofix and rollback

`autofix` is enabled by default. If a build fails, Dorca Cloud may try a small automatic repair before reporting the failure. It helps with obvious project mistakes, but it doesn't replace reading the log.

Disable it with:

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    autofix: false
```

If a new version still fails, the previous version keeps serving traffic when possible. That is the rollback you want in production.

## Failure behaviour

- **Template problems**, caught before the deploy starts.
- **Invalid or missing fields**, caught during validation.
- **Missing project files**, caught before the build.
- **Build errors**, reported in the build log.
- **Health-check failures**, reported after placement, with rollback when possible.

The build log contains the exact error. Use `cloud logs <elementId>` or the live-log URL to inspect it.

<QuickCheck
    question="A build fails after a previous version was live. What happens to the running app?"
    options={["The previous version can keep serving traffic while the failure is reported", "The new build replaces the old one immediately", "The old version keeps running because nobody had the heart to tell it to leave"]}
    answer={0}
>
Dorca Cloud protects the running version when it can, reports the failure and may roll back if needed. Autofix does not fix the source for you.
</QuickCheck>

<Recap>
- The CLI reads resources from `template.yaml`.
- Source is uploaded or fetched, then built.
- A health check verifies reachability, not application correctness.
- Autofix and rollback protect the running app.
- The build log is the first place to look when something fails.
</Recap>

<NextStep
    prevHref="/docs/essentials/"
    prevTitle="Dorca Cloud essentials"
    href="/docs/deployments/"
    title="Deployments and jobs"
    description="Track ids, logs, autofix and rollback."
/>
