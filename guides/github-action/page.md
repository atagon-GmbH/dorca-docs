# Deploy with the GitHub Action

GitHub Actions can handle the deploy for you. The [Dorca Cloud action](https://github.com/atagon-GmbH/dorca-github-action) is a small composite action around [`dorca-js-sdk`](https://www.npmjs.com/package/dorca-js-sdk). It reads a template, uploads the source, waits for the build and fails the job if the deploy fails. It is also listed on the [GitHub Marketplace](https://github.com/marketplace/actions/deploy-to-dorca-cloud).

Point it at a `template.yaml` with one resource and you get a deploy on every push.

<LearningGoals>
- Save the API token as a repository secret.
- Add the action to a workflow and deploy from `template.yaml`.
- Skip the file and describe the resource with action inputs.
- Understand value typing, previews and version pinning.
</LearningGoals>

<KeyIdea>
    One action step deploys one resource. That keeps failures easy to spot and lets you gate staging and production separately. If a template has several resources, run the action once for each, or use the [SDK script](/docs/guides/ci/#option-1-sdk-script) to deploy the whole file.
</KeyIdea>

## Before you begin

- A repository on GitHub.
- A Dorca Cloud account and an API token.
- A `template.yaml` with exactly one resource, or a resource you want to describe with inputs.

## Save the token

Create an API token in the dashboard. In the repository, open **Settings → Secrets and variables → Actions**, add a repository secret called `DORCA_TOKEN` and paste the token as its value.

That's the only secret the action needs.

## Your first workflow

The action brings its own Node.js and installs the SDK, so the job only needs a checkout step before it:

```yaml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          template: template.yaml
```

Don't skip `actions/checkout`. The action uploads whatever is in the workspace, and without a checkout there is nothing to upload.

## Use a template file

A template file is the least repetitive option. Keep one resource in it:

```yaml
# template.yaml
Resources:
  web:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

Both `template` and `source` are relative to `working-directory`. If the app lives in `apps/web`, point the action there instead of repeating the path in every setting:

```yaml
      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          template: template.yaml
          working-directory: apps/web
```

## Keep the resource in the workflow

If you would rather not keep a separate file, set `name`. The action ignores `template` and builds the resource from the other inputs:

```yaml
      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          name: web
          type: nodejs:20
          source: ./
          startFile: index.js
          httpPort: 3000
```

Only `token`, `template`, `working-directory` and `name` are handled by the action itself. Everything else is passed to the SDK as a resource field. GitHub cannot validate those extra fields because they are not declared in `action.yml`, so it prints a warning. The deploy still works.

## Inputs

| Input               | Required | Default         | Description                                                                                  |
| ------------------- | -------- | --------------- | -------------------------------------------------------------------------------------------- |
| `token`             | yes      |                 | Dorca Cloud API token.                                                                       |
| `template`          | no       | `template.yaml` | Template file with one resource, relative to `working-directory`. Ignored when `name` is set. |
| `working-directory` | no       | `.`             | Directory with the template and the source code.                                             |
| `name`              | no       |                 | Resource name. Turns on the inline inputs.                                                   |
| `type`              | no       |                 | Resource type, for example `nodejs:20`.                                                      |
| `source`            | no       |                 | Source path, relative to `working-directory`.                                                |
| `startFile`         | no       |                 | Application entry point.                                                                     |
| `httpPort`          | no       |                 | Port the application listens on.                                                             |
| `region`            | no       |                 | Deployment region.                                                                           |
| `size`              | no       |                 | Application size.                                                                            |

Fields such as `variables`, `volumes`, `buildScript`, `exposedPorts` and `healthCheck` work the same way. They are just not listed in `action.yml`.

## Lists, maps and other values

GitHub turns every input into a string, which is why lists and maps need quotes:

```yaml
      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          name: api
          type: nodejs:20
          source: ./
          startFile: index.js
          httpPort: 3000
          exposedPorts: "[80, 443]"
          healthCheck: "{path: /health, retries: 3}"
```

Numbers and booleans do not need quotes. The action parses each value as YAML, and multi-line strings such as `buildScript` are passed through as they are.

## Examples

The [`examples/`](https://github.com/atagon-GmbH/dorca-github-action/tree/master/examples) folder has complete workflows for the usual cases. They deploy from `main`, so change the branch name to match your repository.

| Scenario                                   | Workflow                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Push to `main`                             | [`deploy-on-push.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-on-push.yml) |
| Every new commit on another branch          | [`deploy-on-any-branch.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-on-any-branch.yml) |
| Preview deployment for a pull request       | [`preview-on-pull-request.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/preview-on-pull-request.yml) |
| After a pull request is merged              | [`deploy-after-merge.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-after-merge.yml) |
| Version tag                                 | [`deploy-on-tag.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-on-tag.yml) |
| Manual deploy with inputs                   | [`deploy-manual.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-manual.yml) |
| Deploy a selected commit                    | [`deploy-selected-commit.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-selected-commit.yml) |
| Static site                                 | [`deploy-static-site.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-static-site.yml) |
| Monorepo app with a path filter             | [`deploy-monorepo.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-monorepo.yml) |
| Staging, then production with an approval   | [`deploy-staging-then-production.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-staging-then-production.yml) |
| Nightly or scheduled redeploy               | [`deploy-scheduled.yml`](https://github.com/atagon-GmbH/dorca-github-action/blob/master/examples/deploy-scheduled.yml) |

## Preview deployments

Previews use the pull request number in the resource name, so each PR gets its own URL. The default name is `web-pr-<number>`. To use another prefix, set a repository variable called `PREVIEW_NAME`; the example workflow picks it up with `${{ vars.PREVIEW_NAME || 'web' }}`.

There are two limits. Pull requests from forks do not get `DORCA_TOKEN`, so the preview workflow only runs for branches in the same repository. And the action never deletes a preview. Close the pull request, then remove the resource in the dashboard.

## More than one resource

Run the action once per resource. When staging should finish before production, put the two deploys in separate jobs and connect them with `needs`:

```yaml
jobs:
  staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          name: web-staging
          type: nodejs:20
          source: ./
          startFile: index.js
          httpPort: 3000

  production:
    needs: staging
    environment: production
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: atagon-GmbH/dorca-github-action@master
        with:
          token: ${{ secrets.DORCA_TOKEN }}
          name: web-production
          type: nodejs:20
          source: ./
          startFile: index.js
          httpPort: 3000
```

The `environment` on the production job lets you require a reviewer or attach secrets for that environment.

## Pin the action version

`@master` follows the current action code, which is handy while you set things up. Once the workflow is stable, pin a commit SHA:

```yaml
      - uses: atagon-GmbH/dorca-github-action@<commit-sha>
```

Use the same SHA in every workflow so all deploys run the same code.

<Note>
    If the action repository is private, allow your organization to use actions from it under **Settings → Actions → General → Access**, or mirror the action into your own repository.
</Note>

## If something fails

### "The token input is missing"

Either the `with` block has no `token`, or a fork pull request is running without secrets. Add the input and check that `DORCA_TOKEN` exists in the repository.

### "must contain exactly one resource"

The template has zero or several entries under `Resources`. Split it into one file per resource and run the action once per file, or use inline inputs.

### GitHub warns about unexpected inputs

That is GitHub saying it does not know the field. The action still forwards it to the SDK. If the warning is annoying, move the resource into `template.yaml` and leave the extra fields out of `with`.

### The deploy failed but the workflow log is short

The action prints the SDK error, not the full build log. Open the deployment in the dashboard, or read the logs with [`cloud logs`](/docs/cli/#cloud-logs).

<QuickCheck
    question="Your repository has a template.yaml with an API, a worker and a database. What does one run of the action deploy?"
    options={["All three resources", "One resource, because the action requires exactly one", "Only resources that contain the word web"]}
    answer={1}
>
The action reads exactly one resource from the template file. Run the action once per resource, or deploy the whole template with the SDK script.
</QuickCheck>

<Recap>
- Store the token as the `DORCA_TOKEN` repository secret.
- Check out the repository, then call `atagon-GmbH/dorca-github-action@master`.
- Deploy from a one-resource `template.yaml`, or set `name` and use inline inputs.
- Quote lists and maps because GitHub passes inputs as strings.
- One step handles one resource, so use separate steps or jobs for more.
- Pin a commit SHA once the workflow is stable.
</Recap>

<NextStep
    prevHref="/docs/guides/ci/"
    prevTitle="Deploying from CI"
    href="/docs/guides/gitlab-ci/"
    title="Deploy with GitLab CI"
    description="Use the Dorca Cloud CI template in a GitLab pipeline."
/>
