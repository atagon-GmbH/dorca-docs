# Deploying from CI

Both the CLI and SDK work in CI. Use the SDK if you need the job to fail when a deploy fails: the CLI prints deployment failures but doesn't exit non-zero when a single resource fails.

<KeyIdea>
    The CLI is optimized for interactive deploys. For a CI pipeline, use the SDK and exit non-zero when `result.success` is false.
</KeyIdea>

## Before you begin

- A repository connected to your CI provider.
- A Dorca Cloud API token stored as a CI secret.
- A `template.yaml` in the repository.

## Store the token as a secret

Create an API token in the dashboard and store it in your CI secret store:

```text
DORCA_TOKEN
```

Never commit the token or write it into `template.yaml`.

## Ready-made integrations

If you use GitHub Actions or GitLab CI, the maintained integrations wrap the SDK script below and fail the job on a failed deploy:

- [Deploy with the GitHub Action](/docs/guides/github-action/), a composite action for one resource per step.
- [Deploy with GitLab CI](/docs/guides/gitlab-ci/), an include template for one resource per job.

Use the SDK script in this guide when you deploy several resources in one job or use another CI provider.

## Option 1: SDK script

Create a small deploy script in the repository:

```javascript
// scripts/deploy.mjs
import Cloud from "dorca-js-sdk";
import { readFile } from "node:fs/promises";
import { load } from "js-yaml";

const token = process.env.DORCA_TOKEN;
if (!token) {
    console.error("DORCA_TOKEN is missing");
    process.exit(1);
}

const template = load(await readFile("template.yaml", "utf8"));
const cloud = Cloud(token);
let failed = false;

for (const [name, resource] of Object.entries(template.Resources ?? {})) {
    const result = await cloud.deploy({
        name,
        ...resource,
    });

    if (!result.success) {
        failed = true;
        console.error(`Deployment failed for ${name}: ${result.error}`);
    } else {
        console.log(`${name} is live at ${result.url}`);
    }
}

process.exit(failed ? 1 : 0);
```

The script deploys every resource, prints each URL and exits with status `1` when any deployment failed.

Install the dependencies in the job:

```bash
npm install dorca-js-sdk js-yaml
node scripts/deploy.mjs
```

## Option 2: CLI

```bash
# Linux and macOS
curl -fsSL https://dorca.dev/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://dorca.dev/install.ps1 | iex"
```

```bash
cloud login --token "$DORCA_TOKEN"
cloud deploy
```

The CLI is convenient for logs and interactive use. In CI, make sure your job gates on something else if a failed resource must fail the pipeline, or use the SDK script above.

## GitHub Actions example (SDK script)

This workflow runs the SDK script. For a ready-made action, see [Deploy with the GitHub Action](/docs/guides/github-action/).

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci

      - run: node scripts/deploy.mjs
        env:
          DORCA_TOKEN: ${{ secrets.DORCA_TOKEN }}
```

If the project uses pnpm or yarn, install it first and use the matching lockfile.

## GitLab CI example (SDK script)

This pipeline runs the SDK script. For a ready-made template, see [Deploy with GitLab CI](/docs/guides/gitlab-ci/).

```yaml
deploy:
  image: node:22
  script:
    - npm ci
    - node scripts/deploy.mjs
  variables:
    DORCA_TOKEN: $DORCA_TOKEN
  only:
    - main
```

## Building artifacts before deploy

Dorca Cloud builds from source. A CI step can still run tests and type checks before deployment:

```yaml
      - run: npm ci
      - run: npm test
      - run: npm run typecheck
      - run: node scripts/deploy.mjs
        env:
          DORCA_TOKEN: ${{ secrets.DORCA_TOKEN }}
```

Do not upload `node_modules`, `.next`, coverage output or local build caches. They are excluded by the uploader anyway, and a smaller archive makes deployment faster.

## Environment-specific templates

Keep one template per environment when values differ:

```text
template.yaml
config/
├── staging.template.yaml
└── production.template.yaml
```

```bash
cloud deploy ./config/production.template.yaml
```

For the SDK script, pass the template path as an argument:

```javascript
const templatePath = process.argv[2] ?? "template.yaml";
```

## Secrets and variables

Do not bake CI secrets into a committed template. Either:

- set runtime variables in the dashboard after deployment,
- add them with `addVariable()` in the script, or
- generate a temporary template file in the CI workspace and delete it after the run.

CI secrets are not automatically forwarded to the deployed container.

## Capturing logs on failure

The SDK result gives you the error and failed step. For the full build log:

```javascript
import fs from "node:fs";

const logs = await cloud.use(result.resourcesName).getLogs();
fs.writeFileSync("deployment.log", logs.logs.map((entry) => entry.log).join("\n"));
```

Upload `deployment.log` as a CI artifact.

## Caching

The deployment archive excludes `node_modules` and `.next`, so CI package caching speeds up tests but does not change the upload size. Use your normal CI cache for `npm`, `pnpm` or `yarn`.

<QuickCheck
    question="Why does a cloud deploy failure not automatically fail a CI pipeline?"
    options={["The SDK hides the failure", "The CLI does not exit non-zero when a resource fails", "CI runs on vibes and treats exit codes as a personal insult"]}
    answer={1}
>
`cloud deploy` is built for interactive use and does not currently exit with a non-zero code when a resource fails. Use the SDK and check `result.success` to gate the job.
</QuickCheck>

<NextStep
    prevHref="/docs/sdks/javascript/api-reference/"
    prevTitle="JavaScript SDK API reference"
    href="/docs/guides/github-action/"
    title="Deploy with the GitHub Action"
    description="Use the maintained action for one resource per workflow step."
/>
