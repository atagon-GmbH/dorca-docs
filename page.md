# Dorca Cloud documentation

Dorca Cloud runs your apps and static sites. You describe what you want in a `template.yaml`, then deploy it with one command and get a live HTTPS URL.

First time here? The [getting started guide](/docs/howToGetStarted/) takes you from installing the CLI to opening your first live app.

## How to use these docs

- **Learn**, New to Dorca Cloud? Follow the [Learning path](/docs/learning-path/).
- **Build**, Need to get something done? Start with the task list below.
- **Reference**, Looking for a field, command or method? Jump to [`template.yaml`](/docs/template/), the [CLI](/docs/cli/) or the [SDK API](/docs/sdks/javascript/api-reference/).

## Start here

- **Follow a guided learning path**, [Learning path](/docs/learning-path/)
- **Deploy your first app**, [Your first Dorca Cloud deploy](/docs/howToGetStarted/)
- **Understand how deployments work**, Start with [How Dorca Cloud works](/docs/howDoesItWork/) or the [essentials](/docs/essentials/).
- **Deploy a specific framework**, [Runtimes overview](/docs/runtimes/)
- **Deploy from GitHub Actions or GitLab CI**, [Deploying from CI](/docs/guides/ci/), [GitHub Action](/docs/guides/github-action/) or [GitLab CI](/docs/guides/gitlab-ci/)
- **Run more than one service from one repo**, [Monorepos and multiple services](/docs/guides/monorepos/)
- **Prepare for production**, [Going to production](/docs/guides/production/)
- **Compare with another platform**, [Dorca Cloud vs Fly.io](/docs/compare/fly-io/), [Dorca Cloud vs Render](/docs/compare/render/) or [Dorca Cloud vs Heroku](/docs/compare/heroku/)
- **Start from a ready-made template**, [Template examples](/docs/template-examples/)
- **Look up a term**, [Glossary](/docs/glossary/)
- **Get a quick answer**, [FAQ](/docs/faq/)
- **Fix a failed deploy**, [Troubleshooting](/docs/troubleshooting/)

## Deploy your first app

```bash
# Linux and macOS
curl -fsSL https://dorca.dev/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://dorca.dev/install.ps1 | iex"
```

```bash
cloud login
cloud init my-app
cloud deploy
cloud list
```

`cloud deploy` reads `template.yaml`, uploads your source, builds a container or static bundle, runs a health check and prints the live URL.

Here's the smallest useful template:

```yaml
Version: '2.3'
Cluster: dorca.dev
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    region: HEL
    size: sm
```

<Note>
    The CLI binary is `cloud`. The installers add it to your `PATH` and you'll see the name throughout these docs.
</Note>

## Core concepts

A deployment starts with one file and ends with one or more running elements:

<Flow
    items={[
        {label: "template.yaml", mono: true},
        "source upload",
        "build job",
        "app, page or database",
    ]}
/>

- **[Template](/docs/template/)**, The `template.yaml` file that declares every resource.
- **[Resource](/docs/template/#resource-fields)**, One entry under `Resources`, with a type, source and options.
- **[Runtime](/docs/runtimes/)**, The build template that turns source into a running app or static page.
- **[Deployment](/docs/deployments/)**, One build-and-release attempt, with its own deployment id and logs.
- **Element**, The app, page or database created by a deployment. It has an element id used by the CLI and SDK.
- **[Source](/docs/source/)**, A local folder, archive, Git repository or registry image.
- **[Domain](/docs/domains/)**, The generated hostname or a custom domain with managed TLS.
- **[Volume](/docs/volumes/)**, Persistent storage attached to an app.
- **[Variable](/docs/environment-variables/)**, Runtime configuration and secrets.
- **[Health check](/docs/health-checks/)**, The reachability check that runs before a deploy is marked successful.

If any of these feel vague, [Dorca Cloud essentials](/docs/essentials/) goes deeper and includes a glossary.

## Runtimes

- **[Node.js](/docs/runtimes/nodejs/)**, Express, Fastify, NestJS, plain Node servers
- **[Python](/docs/runtimes/python/)**, Flask, FastAPI, Django and other Python servers
- **[Static HTML](/docs/runtimes/html/)**, Plain HTML/CSS/JS or a pre-built folder
- **[React](/docs/runtimes/react/)**, Create React App, Vite and other React builds
- **[Next.js](/docs/runtimes/nextjs/)**, Next.js static exports
- **[Vue](/docs/runtimes/vue/)**, Vue and Vite builds
- **[Angular](/docs/runtimes/angular/)**, Angular static builds
- **[Docker](/docs/runtimes/docker/)**, Your own Dockerfile or a `registry://` image

Not sure which one to pick? The [runtimes overview](/docs/runtimes/) compares required files, build behaviour and supported fields.

## Guides

- [Monorepos and multiple services](/docs/guides/monorepos/), deploy an API, frontend and database from one repository.
- [Deploying from CI](/docs/guides/ci/), tokens, the SDK script and failing the job on deployment errors.
- [Deploy with the GitHub Action](/docs/guides/github-action/), a composite action for one resource per workflow step.
- [Deploy with GitLab CI](/docs/guides/gitlab-ci/), an include template for one resource per pipeline job.
- [Going to production](/docs/guides/production/), the checklist for secrets, health checks, volumes, domains and rollbacks.

## Compare

- [Dorca Cloud vs Fly.io](/docs/compare/fly-io/), machine prices, `fly.toml` and region trade-offs.
- [Dorca Cloud vs Render](/docs/compare/render/), workspace and compute prices, `render.yaml` and managed data.
- [Dorca Cloud vs Heroku](/docs/compare/heroku/), dyno prices, `Procfile` and `heroku.yml`.
- [Comparison overview](/docs/compare/), the shared checklist and how the prices are compared.

## Reference

- [`template.yaml` reference](/docs/template/), every field, runtime alias, size, volume, domain, variable and validation rule.
- [Template examples](/docs/template-examples/), ready-to-copy files for each runtime and multi-resource stacks.
- [MCP server](/docs/mcp/), connect Claude Code, Cursor, VS Code, Windsurf or Claude Desktop and deploy from an AI assistant.
- [Glossary](/docs/glossary/), short definitions for the terms used across the docs.
- [CLI reference](/docs/cli/), every `cloud` command, alias and configuration path.
- [JavaScript SDK](/docs/sdks/javascript/), deploy and manage resources from Node.js.
- [JavaScript SDK API reference](/docs/sdks/javascript/api-reference/), every method, parameter and return value.

## Operations

- [FAQ](/docs/faq/), short answers to common platform questions.
- [Troubleshooting](/docs/troubleshooting/), the most common build, source and health-check errors.
- [Pricing](/pricing/), plans and current pricing.

## Learn more

- [How Dorca Cloud works](/docs/howDoesItWork/), the full deployment lifecycle.
- [Dorca Cloud essentials](/docs/essentials/), concepts and glossary.
- [Deployments and jobs](/docs/deployments/), deployment ids, logs, autofix and rollback.
- [Custom domains and HTTPS](/docs/domains/), DNS and managed certificates.

<NextStep
    prevHref="/"
    prevTitle="Dorca Cloud home"
    href="/docs/howToGetStarted/"
    title="Your first Dorca Cloud deploy"
    description="Install the CLI, deploy an app and open the live URL."
/>
