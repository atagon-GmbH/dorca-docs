# Your first Dorca Cloud deploy

Deploy a web app to a live HTTPS URL in a few minutes. By the end of this guide you'll have installed the CLI, written a `template.yaml`, deployed it and checked the result.

<LearningGoals>
- Install and authenticate the `cloud` CLI.
- Create a valid `template.yaml` for an existing app.
- Run a deployment and recognise a successful result.
- Inspect the live element with `cloud list`, `cloud info` and `cloud logs`.
</LearningGoals>

## Before you begin

You need:

- A Dorca Cloud account.
- Node.js installed if you deploy a Node.js app.
- An app directory with a start file, or a static folder with `index.html`.
- A terminal in the project directory.

You don't need a Dockerfile, a Kubernetes cluster or a payment method to try the platform.

## 1. Install the CLI

```bash
# Linux and macOS
curl -fsSL https://dorca.dev/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://dorca.dev/install.ps1 | iex"
```

The installer places a binary named `cloud` on your `PATH`. Confirm it works:

```bash
cloud --version
```

## 2. Sign in

```bash
cloud login
```

The command opens the dashboard and asks for an API token. Create a token in your account settings and paste it into the terminal. Tokens are longer than 10 characters and contain `::`.

For automation, pass the token directly:

```bash
cloud login --token "<your-token>"
```

The token is stored in the CLI configuration and reused by later commands.

## 3. Choose a runtime

A runtime tells Dorca Cloud how to build and run your project. Pick the one that matches your code:

- **Express, Fastify, NestJS or plain Node.js**, [`nodejs:20`](/docs/runtimes/nodejs/)
- **Flask, FastAPI, Django or plain Python**, [`python`](/docs/runtimes/python/)
- **Plain HTML/CSS/JS or a pre-built folder**, [`html`](/docs/runtimes/html/)
- **React**, [`react`](/docs/runtimes/react/)
- **Next.js static export**, [`next.js`](/docs/runtimes/nextjs/)
- **Vue**, [`vue`](/docs/runtimes/vue/)
- **Angular**, [`angular`](/docs/runtimes/angular/)
- **A Dockerfile**, [`docker`](/docs/runtimes/docker/)

Not listed? Use the Docker runtime and bring your own Dockerfile.

## 4. Create a template

Run `cloud init` inside the project:

```bash
mkdir my-app
cd my-app
cloud init my-app
```

If the directory already contains `package.json`, `requirements.txt` or `index.html`, `cloud init` detects the project type, start file and HTTP port and writes a `template.yaml`.

You can override the detection:

```bash
cloud init my-api \
  --runtime nodejs:20 \
  --startfile server.js \
  --source ./services/api
```

`cloud init` refuses to overwrite an existing `template.yaml`.

## 5. Review the template

A minimal Node.js template looks like this:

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

The important fields are:

- **`type`**, The runtime to build.
- **`source`**, The folder to upload, relative to where you run `cloud deploy`.
- **`startFile`**, The file that starts the web server.
- **`httpPort`**, The port the process listens on inside the container.
- **`region`**, `HEL` is the current region and the default.
- **`size`**, `sm`, `md`, `lg`, `xl` or `xxl`. Defaults to `md`.

If the project is a static frontend, use a page runtime instead:

```yaml
Resources:
  my-site:
    type: next.js
    source: ./
```

Next.js projects need `output: 'export'` in their config. See the [runtime guides](/docs/runtimes/) for framework-specific requirements.

## 6. Deploy

```bash
cloud deploy
```

The CLI reads `template.yaml`, uploads the source, starts a build job and streams the log into your terminal. Each resource is deployed in the order it appears in the file.

## 7. Watch the deploy

A successful deploy ends with a summary containing the live URL:

```text
✔ Deployment finished
  URL: https://my-app-a1b.dorca.dev
```

The CLI also prints a live-log URL:

```text
https://my.dorca.dev/d/<deploymentId>
```

If the deploy fails, open that URL or run `cloud logs <elementId>` and look for the failed step. Common fixes are in [Troubleshooting](/docs/troubleshooting/).

<Note>
    A failed resource does not stop the remaining resources in the template. Read the summary for each resource, or use the SDK if CI needs a non-zero exit code. See [Deploying from CI](/docs/guides/ci/).
</Note>

## 8. Open your app

List the elements in your account:

```bash
cloud list
```

This shows the element id, name, domain and status. Open the domain or inspect the element:

```bash
cloud info <elementId>
```

Element ids look like `container-my-app-a1b2c3d`. A deployment also has its own id, which is the value in the live-log URL.

Your app is live.

<TryIt>
Change one thing and deploy again:

1. Change `size` from `sm` to `md`.
2. Run `cloud deploy`.
3. Run `cloud info <elementId>` and find the new size.

Then point `healthCheck.path` at an endpoint that doesn't exist and watch the health check fail. Remove the broken check before moving on.
</TryIt>

## What happened

1. The CLI uploaded your source as an archive.
2. Dorca Cloud created a deployment and a build job.
3. The runtime installed dependencies and generated or used a Dockerfile.
4. The resulting image was placed behind a public HTTPS hostname.
5. The health check confirmed the deployment was reachable.

The [essentials page](/docs/essentials/) has the longer explanation.

<QuickCheck
    question="You deployed successfully, but cloud list shows a different element id than the deployment id printed in the live-log URL. Is something wrong?"
    options={["No, deployment ids and element ids are separate", "Yes, the deploy created a duplicate app", "Yes, write the app a heartfelt apology and promise to do better"]}
    answer={0}
>
No. The deployment id is for this one build attempt. The element id is for the app that was created or updated. They're separate ids.
</QuickCheck>

<Recap>
- A template declares what to deploy.
- `cloud init` can scaffold it; `cloud deploy` builds and releases it.
- A successful deploy returns a live URL and updates a stable element.
- `cloud list`, `cloud info` and `cloud logs` are your first debugging tools.
- Read the failed step before changing the template.
</Recap>

<NextStep
    prevHref="/docs/learning-path/"
    prevTitle="Learning path"
    href="/docs/essentials/"
    title="Dorca Cloud essentials"
    description="Learn the concepts behind the deploy you just ran."
/>
