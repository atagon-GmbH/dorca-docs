# `template.yaml` reference

`template.yaml` describes everything a deployment needs. The `cloud` CLI reads it, walks the entries under `Resources` and deploys each one. The JavaScript SDK takes the same resource fields as an object.

This is the full field reference. If you're deploying your first app, start with [Your first Dorca Cloud deploy](/docs/howToGetStarted/) and come back when you need a specific field.

Field names are case-sensitive and use lower camelCase, for example `startFile`, not `StartFile`.

<Note>
    A resource key becomes the app or page name. It must be unique in the file and at least two characters long. Use lowercase letters, numbers and hyphens if you want a predictable hostname.
</Note>

## Annotated example

Here's a complete template with a Node.js app, uploads and a custom domain. Hover a line to see what its key does, or click it to open the full reference.

<div className="my-8 overflow-hidden rounded-2xl border border-zinc-800 bg-zinc-950 shadow-sm">
    <div className="flex items-center justify-between border-b border-white/10 px-4 py-3">
        <span className="font-mono text-xs font-semibold text-zinc-300">template.yaml</span>
    </div>
    <pre className="overflow-x-auto p-5 text-[13px] leading-6 text-zinc-200">
        <code className="block font-mono">
            <span className="block text-zinc-500"># A Node.js API with uploads and a custom domain.</span>
            <a href="#top-level-fields" className="block rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">Version</span>: <span className="text-amber-300">'2.3'</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Declares the template format version." aria-label="Declares the template format version.">i</span></a>
            <a href="#top-level-fields" className="block rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">Cluster</span>: <span className="text-amber-300">dorca.dev</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Identifies the Dorca Cloud host used by cloud init and tooling." aria-label="Identifies the Dorca Cloud host used by cloud init and tooling.">i</span></a>
            <a href="#top-level-fields" className="block rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">description</span>: <span className="text-amber-300">Example API</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="A human-readable description of the stack." aria-label="A human-readable description of the stack.">i</span></a>
            <span className="block">&nbsp;</span>
            <a href="#resource-fields" className="block rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">Resources</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The map of resources to deploy." aria-label="The map of resources to deploy.">i</span></a>
            <a href="#resource-names" className="block pl-4 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">web</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Resource name; also used for the generated hostname." aria-label="Resource name; also used for the generated hostname.">i</span></a>
            <a href="#runtime-types" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">type</span>: <span className="text-amber-300">nodejs:20</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Selects the runtime used to build and run the resource." aria-label="Selects the runtime used to build and run the resource.">i</span></a>
            <a href="/docs/source/" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">source</span>: <span className="text-amber-300">./services/web</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The folder, archive, Git repository or registry image to deploy." aria-label="The folder, archive, Git repository or registry image to deploy.">i</span></a>
            <a href="#resource-fields" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">startFile</span>: <span className="text-amber-300">server.js</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The entry file the runtime starts." aria-label="The entry file the runtime starts.">i</span></a>
            <a href="#resource-fields" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">httpPort</span>: <span className="text-lime-300">3000</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The port the process listens on inside the container." aria-label="The port the process listens on inside the container.">i</span></a>
            <a href="#sizes-and-regions" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">region</span>: <span className="text-amber-300">HEL</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The region the resource is deployed to." aria-label="The region the resource is deployed to.">i</span></a>
            <a href="#sizes-and-regions" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">size</span>: <span className="text-amber-300">sm</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="The CPU and RAM allocated to the resource." aria-label="The CPU and RAM allocated to the resource.">i</span></a>
            <a href="/docs/domains/" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">domains</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Custom hostnames attached to the element." aria-label="Custom hostnames attached to the element.">i</span></a>
            <a href="/docs/domains/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-zinc-500">-</span> <span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">domainName</span>: <span className="text-amber-300">app.example.com</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="A fully qualified domain name to attach." aria-label="A fully qualified domain name to attach.">i</span></a>
            <a href="/docs/environment-variables/" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">variables</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Runtime environment variables for the process." aria-label="Runtime environment variables for the process.">i</span></a>
            <a href="/docs/environment-variables/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">NODE_ENV</span>: <span className="text-amber-300">production</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Runtime environment variable passed to the process." aria-label="Runtime environment variable passed to the process.">i</span></a>
            <a href="/docs/environment-variables/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">DATABASE_URL</span>: <span className="text-amber-300">{'postgres://app:change-me@db.example.com:5432/app'}</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Runtime connection string passed to the process." aria-label="Runtime connection string passed to the process.">i</span></a>
            <a href="/docs/volumes/" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">volumes</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Persistent mounts attached to the app." aria-label="Persistent mounts attached to the app.">i</span></a>
            <a href="/docs/volumes/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-zinc-500">-</span> <span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">volumeName</span>: <span className="text-amber-300">uploads</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Stable name used to identify the volume across deploys." aria-label="Stable name used to identify the volume across deploys.">i</span></a>
            <a href="/docs/volumes/" className="block pl-14 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">volumePath</span>: <span className="text-amber-300">/usr/src/app/uploads</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Mount path inside the container." aria-label="Mount path inside the container.">i</span></a>
            <a href="/docs/volumes/" className="block pl-14 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">volumeSize</span>: <span className="text-lime-300">20</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Volume capacity in GB." aria-label="Volume capacity in GB.">i</span></a>
            <a href="/docs/health-checks/" className="block pl-8 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">healthCheck</span>:<span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Optional reachability check after deployment." aria-label="Optional reachability check after deployment.">i</span></a>
            <a href="/docs/health-checks/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">path</span>: <span className="text-amber-300">/health</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Path requested on the element hostname." aria-label="Path requested on the element hostname.">i</span></a>
            <a href="/docs/health-checks/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">initialWait</span>: <span className="text-lime-300">10000</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Milliseconds to wait before the first check." aria-label="Milliseconds to wait before the first check.">i</span></a>
            <a href="/docs/health-checks/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">interval</span>: <span className="text-lime-300">5000</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Milliseconds between check attempts." aria-label="Milliseconds between check attempts.">i</span></a>
            <a href="/docs/health-checks/" className="block pl-12 rounded-md text-zinc-200 transition-colors hover:bg-white/5 group"><span className="text-sky-300 underline decoration-sky-400/50 decoration-2 underline-offset-2">timeout</span>: <span className="text-lime-300">120000</span><span className="ml-2 inline-flex size-4 align-middle items-center justify-center rounded-full border border-zinc-700 bg-zinc-900 text-[10px] font-bold leading-none text-zinc-500 opacity-0 transition group-hover:border-sky-400 group-hover:text-sky-300 group-hover:opacity-100 group-focus:opacity-100" title="Total milliseconds before the check fails." aria-label="Total milliseconds before the check fails.">i</span></a>
        </code>
    </pre>
</div>

<div className="mt-3 text-sm leading-7 text-zinc-500 dark:text-zinc-400 [&>p]:my-0 [&>p]:text-inherit">
    Hover a line for a short explanation, or click it to open the reference for its key. Replace <code className="rounded bg-zinc-100 px-1.5 py-0.5 font-mono text-[0.8125rem] text-zinc-800 dark:bg-zinc-800 dark:text-zinc-100">app.example.com</code>, <code className="rounded bg-zinc-100 px-1.5 py-0.5 font-mono text-[0.8125rem] text-zinc-800 dark:bg-zinc-800 dark:text-zinc-100">db.example.com</code> and <code className="rounded bg-zinc-100 px-1.5 py-0.5 font-mono text-[0.8125rem] text-zinc-800 dark:bg-zinc-800 dark:text-zinc-100">change-me</code> before deploying.
</div>

## File layout

Place `template.yaml` in the directory where you run `cloud deploy`:

```text
my-project/
├── template.yaml
├── .cloudignore          # optional
├── code/                 # application source
│   ├── package.json
│   └── index.js
└── ...
```

`source` paths are resolved from the directory where the command runs, not from the location of the template file.

## Top-level fields

```yaml
Version: '2.3'
Cluster: dorca.dev
description: My first Dorca Cloud deployment
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

- **`Version`**, Required: Recommended. Template format. The current value is `2.3`, which `cloud init` writes.
- **`Cluster`**, Required: Recommended. Dorca Cloud host written by `cloud init`, currently `dorca.dev`. Deployment requests go to the endpoint authenticated by your token.
- **`description`**, Required: No. Free-text description of the project. It is not used by the build.
- **`Resources`**, Required: Yes. A map of resource names to resource definitions. Every key is deployed as one resource.

### Resource names

The key under `Resources` becomes the resource name. It must be unique within the file and at least two characters long. Use lowercase letters, numbers and hyphens if the name should also become a hostname:

```yaml
Resources:
  my-api:
    ...
```

App hostnames append the first three characters of your tenant id, for example `my-api-a1b.dorca.dev`.

## Resource fields

These fields are shared by multiple resource types. Type-specific requirements are listed in the next section.

- **`type`**, Type: string. Required. Selects the build template. See [Runtime types](#runtime-types).
- **`source`**, Type: string. Required. Local directory, local `.tar`, Git repository, HTTPS `.tar` URL, or `registry://...` for `dockerImage`.
- **`repoTag`**, Type: string. Default: provider default. Branch or tag to build when `source` is a Git repository.
- **`region`**, Type: string. Default: `HEL`. Deployment region. The currently available region is `HEL` (Helsinki).
- **`size`**, Type: string. Default: `md`. Resource size. One of `sm`, `md`, `lg`, `xl`, `xxl`, or their long forms.
- **`domains`**, Type: array. Default: `[]`. Custom domains to attach. Each entry has a `domainName`.
- **`variables`**, Type: map. Default: `{}`. Runtime environment variables. Keys and values are strings.
- **`volumes`**, Type: array. Default: `[]`. Persistent volume mounts. App types only.
- **`healthCheck`**, Type: object. Default: `{}`. HTTP health check. App types only. Skipped when `path` is empty.
- **`autofix`**, Type: boolean. Default: `true`. Allow automatic repair attempts after a failed build.
- **`packages`**, Type: array. Default: `[]`. Extra Linux packages available during the build. Node.js and JavaScript page types.
- **`rootDir`**, Type: string. Default: `/`. Subdirectory that contains the project, relative to the source root. Node.js, Python, HTML, React, Next.js, Vue, Angular and Docker types.
- **`httpPort`**, Type: integer. Default: type-specific. Port the process listens on inside the container.
- **`exposedPorts`**, Type: array. Default: type-specific. Extra container ports to expose. `httpPort` is added automatically.
- **`startFile`**, Type: string. Default: auto-detected. Entry point for Node.js and Python apps.
- **`dockerFile`**, Type: string. Default: auto-detected. Dockerfile path for `app:docker`.
- **`buildCommand`**, Type: string. Default: type-specific. Build command for React, Next.js, Vue and Angular pages.
- **`publishFolder`**, Type: string. Default: `/build`. Static output folder for React pages.
- **`nodeVersion`**, Type: string. Default: type-specific. Node.js image version for Node.js apps and JavaScript page builds. Supported versions are 12 through 26; defaults to the version in `type` or 24.

## Runtime types

The `type` field selects the build template. Values are case-insensitive.

Each runtime has its own detailed guide under [Runtimes](/docs/runtimes/). The list below is the quick reference.

- **`html`, `html:app`, `static`, `static:app`, `app:Static`**, Result: Static site on Nginx. Notes: `httpPort` is fixed at 80.
- **`nodejs`, `nodejs:app`, `nodejs:18`, `nodejs:20`, `nodejs:22`, `nodejs:24`**, Result: Node.js web service. Notes: Bare `nodejs` uses Node.js 24.
- **`python`, `python:app`, `python:3`**, Result: Python web service. Notes: Bare `python` uses the current Python 3.15 image; `python:3` uses the Python 3.8 image.
- **`react`, `react:app`, `react:page`, `react.js:app`, `reactjs:page`**, Result: Static React build. Notes: Requires `package.json`.
- **`next.js`, `nextjs`, `next.js:app`, `next.js:page`, `nextjs:app`, `nextjs:page`**, Result: Static Next.js export. Notes: Requires `output: 'export'` in the Next.js config.
- **`vue`, `vue.js`, `vuejs`, `vue:page`**, Result: Static Vue build. Notes: Requires `package.json`.
- **`angular`, `angularjs`, `angular:page`**, Result: Static Angular build. Notes: Requires `package.json`.
- **`docker`, `docker:app`**, Result: Service built from a Dockerfile. Notes: Finds a Dockerfile automatically or uses `dockerFile`.
- **`dockerImage`, `dockerImage:app`**, Result: Image pulled from a registry. Notes: `source` must start with `registry://`.

## Sizes and regions

`size` controls the CPU and memory reserved for the resource.

- **`sm`, `small`**, CPU: 1 core. RAM: 1 GB
- **`md`, `medium` (default)**, CPU: 1 core. RAM: 2 GB
- **`lg`, `large`**, CPU: 2 cores. RAM: 4 GB
- **`xl`, `xlarge`**, CPU: 4 cores. RAM: 8 GB
- **`xxl`, `xxlarge`**, CPU: 4 cores. RAM: 16 GB

The only region currently available is `HEL` (Helsinki). Omitting `region` selects it.

See the [pricing page](/pricing/) for current plan pricing.

## Persistent volumes

Mount durable storage and keep the same `volumeName` across deploys. Paths, sizing and SDK operations are covered in [Persistent volumes](/docs/volumes/).

## Custom domains

Attach hostnames with `domains[].domainName` and point a CNAME at the returned target. See [Custom domains and HTTPS](/docs/domains/).

## Environment variables

`variables` are injected into the running container. Keep secrets out of the template. See [Environment variables](/docs/environment-variables/).

## Health checks

Set `healthCheck.path` to make Dorca Cloud wait for an app to become reachable. Timing and debugging are in [Health checks](/docs/health-checks/).

## Ignored files

Uploads always skip `node_modules`, `.next`, `.idea`, `.git` and `.venv`. Use `.cloudignore` or `.dockerignore` for more. See [Source code and uploads](/docs/source/).

## Git and registry sources

`source` can be a Git repository or a `registry://` image for `dockerImage`. See [Source code and uploads](/docs/source/).

## Examples

Ready-to-copy templates for Node.js, Python, static sites, React, Next.js, Vue, Angular, Docker and registry images live on their own page.

[Browse template examples →](/docs/template-examples/)

## Validation rules

- **Resource name**, At least 2 characters.
- **`source`**, At least 2 characters and resolvable.
- **`httpPort` / `exposedPorts`**, Integer between 1 and 65535.
- **`size`**, One of the accepted size names.
- **`region`**, `HEL`.
- **`domains[].domainName`**, Valid fully qualified hostname; no duplicates.
- **`volumes[].volumeName`**, Non-empty and unique within the resource.
- **`volumes[].volumePath`**, Non-empty and unique within the resource.
- **`volumes[].volumeSize`**, Positive number of GB.
- **`startFile`**, Node.js: `.js`, `.ts`, `.mjs` or `.cjs`. Python: `.py` or `.pyw`.

<QuickCheck
    question="Which field makes uploads survive a container replacement, and which value must stay stable across deploys?"
    options={["A domains entry; keep domainName stable", "Keep the same volumeName and remember its birthday every year", "A volumes entry; keep volumeName stable"]}
    answer={2}
>
A `volumes` entry. The `volumeName` identifies the volume, so keep the same name across deploys. The `volumePath` is the mount point inside the container.
</QuickCheck>

<NextStep
    prevHref="/docs/environment-variables/"
    prevTitle="Environment variables"
    href="/docs/template-examples/"
    title="Template examples"
    description="Copy a ready-made template for your runtime."
/>
