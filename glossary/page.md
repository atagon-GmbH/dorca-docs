# Glossary

Short definitions for the terms used throughout the Dorca Cloud docs. If you want the concepts explained in context, start with [Dorca Cloud essentials](/docs/essentials/).

## A–Z

### App

A container-based resource with a public hostname. Apps use the `nodejs`, `python`, `html`, `docker` or `dockerImage` runtime. See [Runtimes](/docs/runtimes/).

### Autofix

Automatic repair attempts after a failed build. Enabled by default. See [Deployments](/docs/deployments/#autofix).

### Build job

The asynchronous job that downloads source, builds an image or static bundle and places the result. See [Deployments](/docs/deployments/).

### Container app

A resource that runs a process inside a container. It has an HTTP port and can mount volumes. See [Container apps versus static pages](/docs/runtimes/#container-apps-versus-static-pages).

### Deployment

One build-and-release attempt for one resource. Each deployment has its own id and logs. See [Deployments](/docs/deployments/).

### Deployment id

The identifier for a single deployment attempt, used in live-log URLs. It is not the same as an element id.

### Domain

A generated hostname or a custom hostname attached to an element, with managed TLS. See [Custom domains](/docs/domains/).

### Element

The app, page or database created or updated by a deployment. Elements have their own ids and stay stable across deploys.

### Element id

The stable id used by `cloud logs`, `cloud info`, `cloud remove` and `cloud.use()`. See [Deployments](/docs/deployments/#deployment-ids-and-element-ids).

### Health check

An HTTPS reachability check that runs before a deployment is marked successful. See [Health checks](/docs/health-checks/).

### MCP (Model Context Protocol)

An open protocol that lets an AI client call tools on a remote server. The [Dorca Cloud MCP server](/docs/mcp/) exposes deployments, logs, domains, volumes and variables at `https://api.dorca.dev/mcp`.

### Page

A static resource served from the edge. Pages use the `react`, `next.js`, `vue` or `angular` runtime. They cannot run server-side code at request time.

### Region

The location a resource runs in. `HEL` is currently the only region.

### Resource

One entry under `Resources` in `template.yaml`. Its key becomes the resource name. See [`template.yaml`](/docs/template/#resource-fields).

### Rollback

Reverting to the previous working image after a failed deploy. See [Deployments](/docs/deployments/#rollback).

### Root directory

The subdirectory inside the uploaded source where the build runs. Set with `rootDir`.

### Runtime

The build template selected by `type`, such as `nodejs:20` or `next.js`. See [Runtimes](/docs/runtimes/).

### Size

The CPU and RAM allocated to a resource. Set with `size`; defaults to `md`.

### Source

A local folder, archive, Git repository or registry image that gets deployed. See [Source code and uploads](/docs/source/).

### Start file

The entry file a Node.js or Python app runs. Set with `startFile`.

### Static page

A resource that publishes files instead of running a container. It has no HTTP port, volumes or runtime process. See [Runtimes](/docs/runtimes/).

### Template

The `template.yaml` file that declares resources. See [`template.yaml`](/docs/template/).

### Variable

A runtime environment variable injected into a container. See [Environment variables](/docs/environment-variables/).

### Volume

Persistent storage attached to a container app. It survives container replacement when the same `volumeName` is used. See [Persistent volumes](/docs/volumes/).

<NextStep
    prevHref="/docs/faq/"
    prevTitle="Dorca Cloud FAQ"
    href="/docs/essentials/"
    title="Dorca Cloud essentials"
    description="See how the concepts fit together."
/>
