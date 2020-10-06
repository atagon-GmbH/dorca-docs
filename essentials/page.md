# Dorca Cloud essentials

You can have an app live in a few minutes. But if you want to know what's actually happening, here are the concepts that make up Dorca Cloud. Use the [glossary](/docs/glossary/) when a term is unfamiliar.

<LearningGoals>
- Explain the difference between a template, a runtime, a deployment and an element.
- Trace the path from `cloud deploy` to a live URL.
- Know where domains, volumes, variables and health checks fit in.
- Know where to look up a term in the [glossary](/docs/glossary/).
</LearningGoals>

## The template is the source of truth

Everything starts with `template.yaml`:

```yaml
Version: '2.3'
Cluster: dorca.dev
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

The template declares one or more **resources**. Each resource says what to deploy, where the source lives and how it should run.

Learn more: [`template.yaml` reference](/docs/template/).

## Runtimes turn source into something runnable

A resource's `type` selects a **runtime**. The runtime is the build template that knows how to install dependencies, build the project and start the result.

There are two big families:

- **Container apps**, What you get: A running process behind a public hostname. Examples: Node.js, Python, HTML, Docker
- **Static pages**, What you get: Files served directly from the edge. Examples: React, Next.js, Vue, Angular

For example, `nodejs:20` installs dependencies, checks the start file and runs it with Node.js. `next.js` builds a static export and publishes the files.

Learn more: [Runtimes overview](/docs/runtimes/).

## A deployment is one build attempt

When you run `cloud deploy`, the CLI takes every resource in the template and creates a **deployment**. A deployment has:

- a unique deployment id,
- a source upload,
- a build job,
- build logs,
- a result with either a live URL or an error.

Deployments are asynchronous. The CLI and SDK poll the job and print the logs while it runs.

Learn more: [Deployments and jobs](/docs/deployments/).

## An element is what stays after the build

A successful deployment creates or updates an **element**: an app, a page or a database. The element has an element id such as:

```text
container-my-app-a1b2c3d
```

Use the element id with:

```bash
cloud logs container-my-app-a1b2c3d
cloud info container-my-app-a1b2c3d
cloud remove container-my-app-a1b2c3d
```

or with the SDK:

```javascript
const element = cloud.use("container-my-app-a1b2c3d");
```

Re-deploying the same resource name updates the existing element. The element id stays stable while deployment ids change.

## Builds are isolated

Each deployment builds in its own environment. Build logs belong to that deployment, and source or build output are not copied to your machine.

If a build fails, the previous element keeps running. Dorca Cloud may try an automatic repair and then roll back when a previous version exists.

Learn more: [How Dorca Cloud works](/docs/howDoesItWork/) and [Deployments and jobs](/docs/deployments/).

## Domains are managed for you

Every app and page gets a generated HTTPS hostname. Attach custom domains in the template:

```yaml
domains:
  - domainName: app.example.com
```

The platform returns a DNS target. Point a `CNAME` record at it and the platform provisions the certificate.

Learn more: [Custom domains and HTTPS](/docs/domains/).

## Volumes persist data

Containers are replaceable. A **volume** keeps data across deployments:

```yaml
volumes:
  - volumeName: uploads
    volumePath: /usr/src/app/uploads
    volumeSize: 20
```

Volumes are identified by name, so keep the same name across deploys.

Learn more: [Persistent volumes](/docs/volumes/).

## Variables configure the process

Runtime environment variables are declared under `variables`:

```yaml
variables:
  DATABASE_URL: postgres://app:secret@db:5432/app
```

They are injected into the running container, not passed as Docker build arguments. Keep secrets out of committed templates.

Learn more: [Environment variables](/docs/environment-variables/).

## Health checks decide when a deploy is done

A health check requests a path on the new element over HTTPS:

```yaml
healthCheck:
  path: /health
  initialWait: 10000
  interval: 5000
  timeout: 120000
```

The check verifies reachability, not the HTTP status code. If it fails, the deployment is marked unhealthy and may roll back.

Learn more: [Health checks](/docs/health-checks/).

## How it all fits together

```text
template.yaml
  └── Resources
        ├── type: nodejs:20     -> runtime builds a container
        ├── type: react         -> runtime builds a static page
        └── type: docker        -> runtime builds a container from your Dockerfile

cloud deploy
  └── deployment
        ├── source upload
        ├── build job + logs
        ├── health check
        └── element (app/page/database)
              ├── domains
              ├── volumes
              └── variables
```

<KeyIdea>
    The template describes *what* you want. The runtime decides *how* to build it. The deployment is one attempt to do that. The element is what remains afterward.
</KeyIdea>

<QuickCheck
    question="A resource has type: next.js. Does the Next.js runtime start a Node.js server for each request?"
    options={["No, it publishes a static export", "Yes, it runs a Node server", "Yes, a team of highly caffeinated hamsters runs Node in a wheel"]}
    answer={0}
>
No. The Next.js runtime produces a static export and publishes the files. It can't run server-side rendering or route handlers at request time. If the app needs a server, use the `nodejs` or `docker` runtime.
</QuickCheck>

<Recap>
- `template.yaml` declares resources.
- `type` selects a runtime that builds the resource.
- A deployment is one build-and-release attempt.
- An element is the stable app, page or database you keep.
- Domains, volumes and variables are attached to elements.
- Health checks decide when a deployment is reachable.
</Recap>

<NextStep
    prevHref="/docs/howToGetStarted/"
    prevTitle="Your first Dorca Cloud deploy"
    href="/docs/howDoesItWork/"
    title="How Dorca Cloud works"
    description="Follow a deploy from template to live URL."
/>
