# Runtimes overview

The `type` field picks the runtime. That runtime installs dependencies, builds the project and starts the result. Values are case-insensitive.

```yaml
Resources:
  api:
    type: nodejs:20
    source: ./services/api
```

## Which runtime should I use?

- **Runs a server and listens on a port**, `nodejs`, `python`, `html`, `docker` or `dockerImage`
- **Produces static files and needs no server**, `react`, `next.js`, `vue` or `angular`
- **Is already packaged as an image**, `dockerImage`
- **Needs a database**, `docker` with the official database image
- **Uses a technology not listed here**, `docker` with your own Dockerfile

Static pages are served from the edge and cannot run server-side code at request time. If you need server-side rendering, use `nodejs` or `docker`.

## Runtime matrix

- **[Node.js](/docs/runtimes/nodejs/)**, Type values: `nodejs`, `nodejs:18`, `nodejs:20`, `nodejs:22`, `nodejs:24`. What it produces: Container running a Node.js process. Required project files: `package.json`, start file
- **[Python](/docs/runtimes/python/)**, Type values: `python`, `python:3`. What it produces: Container running a Python process. Required project files: `requirements.txt`, start file
- **[Static HTML](/docs/runtimes/html/)**, Type values: `html`, `static`. What it produces: Nginx container with static files. Required project files: `index.html`
- **[React](/docs/runtimes/react/)**, Type values: `react`. What it produces: Static page built by React. Required project files: `package.json`, build output
- **[Next.js](/docs/runtimes/nextjs/)**, Type values: `next.js`, `nextjs`. What it produces: Static export page. Required project files: `package.json`, `next.config.*` with `output: 'export'`
- **[Vue](/docs/runtimes/vue/)**, Type values: `vue`, `vue.js`. What it produces: Static page built by Vue. Required project files: `package.json`, build output
- **[Angular](/docs/runtimes/angular/)**, Type values: `angular`. What it produces: Static page built by Angular. Required project files: `package.json`, build output
- **[Docker](/docs/runtimes/docker/)**, Type values: `docker`. What it produces: Container built from your Dockerfile. Required project files: `Dockerfile`
- **[Docker image](/docs/runtimes/docker/#registry-images)**, Type values: `dockerImage`. What it produces: Container from an existing registry image. Required project files: `registry://...` source

Aliases such as `html:app`, `static:app`, `nodejs:app`, `python:app`, `react:page`, `nextjs:page`, `vue:page`, `angular:page` and `docker:app` resolve to the same templates.

## Container apps versus static pages

- **Types**, Container apps: `nodejs`, `python`, `html`, `docker`, `dockerImage`. Static pages: `react`, `next.js`, `vue`, `angular`
- **Runtime process**, Container apps: Yes. Static pages: No; files are served by the edge/static store
- **`httpPort`**, Container apps: Required or detected. Static pages: Not used
- **`volumes`**, Container apps: Supported. Static pages: Not supported
- **`healthCheck`**, Container apps: Supported for apps. Static pages: Not used
- **`variables`**, Container apps: Injected into the process. Static pages: Stored with the page, not a process environment
- **Build output**, Container apps: a running service. Static pages: static files.

## Versions

### Node.js

Bare `nodejs` uses Node.js 24. Use a version suffix to pin the image:

```yaml
type: nodejs:20
```

Accepted suffixes are `18`, `20`, `22` and `24`. You can also set `nodeVersion` explicitly when you need another supported image version.

### Python

Bare `python` uses the current Python 3.15 image. `python:3` uses the Python 3.8 image:

```yaml
type: python:3
```

Choose the image that matches your dependency versions.

## Package managers

Node.js, Vue and Angular read `packageManager` from `package.json`. React and Next.js always use yarn. When the field is absent, the build falls back to yarn.

<QuickCheck
    question="The app must fetch data from a database on every request. Should you choose a static page runtime or a container app runtime?"
    options={["A static page runtime such as react", "A container app runtime such as nodejs, python or docker", "A static page can fetch data if you leave it cookies and a kind note"]}
    answer={1}
>
A container app runtime such as `nodejs`, `python` or `docker`. Static page runtimes publish files and cannot run server-side code at request time.
</QuickCheck>

<NextStep
    prevHref="/docs/essentials/"
    prevTitle="Dorca Cloud essentials"
    href="/docs/runtimes/nodejs/"
    title="Node.js runtime"
    description="Start with the most common runtime."
/>
