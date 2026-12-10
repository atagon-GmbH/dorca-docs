# Deploy with GitLab CI

The [Dorca Cloud GitLab CI step](https://gitlab.com/atagon-gmbh/dorca-gitlab-step) adds a deploy job to your pipeline. The job wraps [`dorca-js-sdk`](https://www.npmjs.com/package/dorca-js-sdk): it reads a template, uploads the source, waits for the build and fails the job if the deploy fails. It is published in the [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/atagon-gmbh/dorca-gitlab-step?tab=components).

Include it once per resource: each job deploys exactly one.

<LearningGoals>
- Save the API token as a masked CI/CD variable.
- Include `templates/deploy.yml` in `.gitlab-ci.yml`.
- Deploy from `template.yaml` or from job inputs.
- Decide when the job runs and deploy several resources.
</LearningGoals>

<KeyIdea>
    Each job deploys a single resource. If a template has more than one, the job stops with an error. Include the template once for each resource, or use the [SDK script](/docs/guides/ci/#option-1-sdk-script) to deploy the whole file.
</KeyIdea>

## Before you begin

- A project on GitLab. You need GitLab 17.0 or newer to use `include:inputs`.
- A Dorca Cloud account and an API token.
- A `template.yaml` with exactly one resource, or a resource you want to describe with inputs.

<Note>
    GitLab versions before 17.0 do not support `include:inputs`. On those instances, use the SDK script from [Deploying from CI](/docs/guides/ci/#option-1-sdk-script) instead of the include template.
</Note>

## Save the token

Create an API token in the dashboard. In the project, open **Settings → CI/CD → Variables** and add a variable called `DORCA_TOKEN` with the token as its value.

Mark it **Masked** so it does not show up in job logs. Mark it **Protected** if only protected branches and tags should deploy. Merge requests from forks do not get the variable.

## Include the template

```yaml
# .gitlab-ci.yml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      template: template.yaml
```

This adds a `dorca-cloud-deploy` job in the `deploy` stage. By default it runs on the default branch.

If you copy the template into your own repository, use a local include instead. For example, after copying it to `templates/deploy.yml`:

```yaml
include:
  - local: templates/deploy.yml
    inputs:
      template: template.yaml
```

## Use a template file

Keep one resource in the file:

```yaml
# template.yaml
Resources:
  web:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

Both `template` and `source` are relative to `working-directory`. If the app lives in `apps/web`, point the job there instead of repeating the path in every setting:

```yaml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      template: template.yaml
      working-directory: apps/web
```

## Describe the resource in the pipeline

Set `name` if you would rather keep everything in `.gitlab-ci.yml`. The job ignores `template` and builds the resource from the other inputs:

```yaml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      name: web
      type: nodejs:20
      source: ./
      start-file: index.js
      http-port: "3000"
```

Inputs other than `job-name`, `stage`, `image`, `template`, `working-directory`, `name`, `extra-inputs`, `tool-repository`, `tool-ref` and `rules` are passed to the SDK as resource fields.

## Inputs

| Input               | Default                                           | Description                                                                       |
| ------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------- |
| `job-name`          | `dorca-cloud-deploy`                              | Name of the job that is added to the pipeline.                                    |
| `stage`             | `deploy`                                          | Stage of the job.                                                                 |
| `image`             | `node:22-bookworm`                                | Image for the job. It needs Node.js, npm and git.                                 |
| `template`          | `template.yaml`                                   | Template file with one resource, relative to `working-directory`.                 |
| `working-directory` | `.`                                               | Directory with the template and the source code.                                  |
| `name`              |                                                   | Resource name. Turns on the inline inputs.                                        |
| `type`              |                                                   | Resource type, for example `nodejs:20`.                                           |
| `source`            |                                                   | Source path, relative to `working-directory`.                                     |
| `start-file`        |                                                   | Application entry point.                                                          |
| `http-port`         |                                                   | Port the application listens on.                                                  |
| `region`            |                                                   | Deployment region.                                                                |
| `size`              |                                                   | Application size.                                                                 |
| `extra-inputs`      |                                                   | Additional resource fields as a JSON object.                                      |
| `tool-repository`   | `https://github.com/atagon-GmbH/atagon-cloud.git` | Repository that contains the deploy script.                                       |
| `tool-ref`          | `master`                                          | Branch or tag of the tool repository.                                             |
| `rules`             | default branch                                    | Rules for the job. An empty list runs it in every pipeline.                       |

## Extra inputs

GitLab validates input types, so lists and maps have to be JSON:

```yaml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      name: web
      type: nodejs:20
      source: ./
      start-file: index.js
      http-port: "3000"
      extra-inputs: '{"exposedPorts": [80, 443], "healthCheck": {"path": "/health", "retries": 3}}'
```

Strings that look like numbers need quotes too, as in `http-port: "3000"`.

## Variables

The job forwards these CI/CD variables to the deploy script:

| Variable                  | Default         |
| ------------------------- | --------------- |
| `DORCA_TOKEN`             | required        |
| `DORCA_TEMPLATE`          | `template.yaml` |
| `DORCA_WORKING_DIRECTORY` | `.`             |
| `DORCA_NAME`              |                 |
| `DORCA_TYPE`              |                 |
| `DORCA_SOURCE`            |                 |
| `DORCA_START_FILE`        |                 |
| `DORCA_HTTP_PORT`         |                 |
| `DORCA_REGION`            |                 |
| `DORCA_SIZE`              |                 |
| `DORCA_INPUTS`            |                 |

`DORCA_INPUTS` is a JSON object with additional resource fields. With `include:inputs`, the template fills the other variables from the inputs, so set them there rather than on the project.

## What the job does

The job clones the tool repository into `.dorca-cloud-ci`, installs the SDK once and caches the directory. It then runs `ciTools/gitlab/deploy.js`:

1. The first run clones `tool-repository` at `tool-ref`.
2. Later runs fetch the branch or tag and reset the cached checkout.
3. The SDK is installed only when `ciTools/gitlab/node_modules` is missing.
4. The deploy script reads the template or the inline variables and deploys one resource.

The cache key is `dorca-cloud-ci-tools`. Clear it in **CI/CD → Pipelines → Clear runner caches** when you change `tool-ref` and want a clean install.

The `tool-repository` default is the `atagon-cloud` repository, which contains the deploy script at `ciTools/gitlab/deploy.js`. The GitLab step repository only supplies the include template. If you run a fork or mirror, set `tool-repository` and `tool-ref`; the repository must contain `ciTools/gitlab/deploy.js`.

## When the job runs

The default rule runs the job only on the default branch:

```yaml
      rules:
        - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Override `rules` for tags, schedules or a manual job:

```yaml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      template: template.yaml
      rules:
        - if: $CI_COMMIT_TAG
        - if: $CI_PIPELINE_SOURCE == "schedule"
```

An empty list runs the job in every pipeline:

```yaml
      rules: []
```

## More than one resource

Include the template once per resource and give each job a unique `job-name`. Use a separate stage when production needs an approval:

```yaml
stages:
  - deploy
  - production

include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      job-name: dorca-deploy-staging
      name: web-staging
      type: nodejs:20
      source: ./
      start-file: index.js
      http-port: "3000"

  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      job-name: dorca-deploy-production
      stage: production
      name: web-production
      type: nodejs:20
      source: ./
      start-file: index.js
      http-port: "3000"
      rules:
        - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
          when: manual
```

Keep `DORCA_TOKEN` protected so only protected branches can use it, and leave the production job manual.

## Preview deployments

Give each merge request its own resource by putting the merge request id in the name:

```yaml
include:
  - project: atagon-gmbh/dorca-gitlab-step
    ref: main
    file: /templates/deploy.yml
    inputs:
      name: web-pr-$CI_MERGE_REQUEST_IID
      type: nodejs:20
      source: ./
      start-file: index.js
      http-port: "3000"
      rules:
        - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

The default name is `web-pr-<iid>`, and GitLab expands `$CI_MERGE_REQUEST_IID` before the job runs. Merge requests from forks do not get `DORCA_TOKEN`. The job does not delete the preview, so remove the resource in the dashboard when the merge request closes.

## Examples

The [`examples/`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/tree/main/examples) folder has complete `.gitlab-ci.yml` files. Copy one and adjust the project path if your GitLab instance mirrors the repository somewhere else.

| Scenario                                        | Example                                                                                                                         |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Push to the default branch                      | [`deploy-on-push.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-on-push.yml)                 |
| Preview deployment per merge request            | [`preview-on-merge-request.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/preview-on-merge-request.yml) |
| Staging, then production with a manual approval | [`deploy-staging-then-production.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-staging-then-production.yml) |
| Version tag                                     | [`deploy-on-tag.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-on-tag.yml)                   |
| Manual pipeline from the UI                     | [`deploy-manual.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-manual.yml)                   |
| Monorepo app with `changes` rules               | [`deploy-monorepo.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-monorepo.yml)               |
| Nightly or scheduled redeploy                   | [`deploy-scheduled.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-scheduled.yml)             |
| Static site                                     | [`deploy-static-site.yml`](https://gitlab.com/atagon-gmbh/dorca-gitlab-step/-/blob/main/examples/deploy-static-site.yml)         |

## If something fails

### "unknown keys" in `inputs`

The `inputs` key of `include` needs GitLab 17.0 or newer. Check the instance version, or use the SDK script from [Deploying from CI](/docs/guides/ci/#option-1-sdk-script).

### "The token is missing"

Add `DORCA_TOKEN` under **Settings → CI/CD → Variables** and make it available to the job. A protected variable is only passed to protected branches and tags.

### An error about one resource

The template has zero or several entries under `Resources`. Use one template file per resource and include the template once per file, or use inline inputs.

### The job does not run

Look at `rules`. The default only runs on the default branch, and a custom `rules` list replaces that default. Run a pipeline on the branch, tag or schedule that matches your rules.

### A changed `tool-ref` is not used

The job reuses the `.dorca-cloud-ci` cache. Clear the runner caches, or change the cache key in a local copy of the template.

### The deploy failed but the job log is short

The job prints the SDK error, not the full build log. Open the deployment in the dashboard, or read the logs with [`cloud logs`](/docs/cli/#cloud-logs).

<QuickCheck
    question="Your .gitlab-ci.yml includes the deploy template three times, once per resource. How many resources does each included job deploy?"
    options={["One resource per job", "All three resources", "Only the resource named after the stage"]}
    answer={0}
>
Each included job deploys exactly one resource. Include the template once per resource, or use the SDK script to deploy the whole template.
</QuickCheck>

<Recap>
- Add the token as the masked `DORCA_TOKEN` CI/CD variable.
- Include `templates/deploy.yml` from `atagon-gmbh/dorca-gitlab-step`, or use a local include.
- Deploy from a one-resource `template.yaml`, or set `name` and use inline inputs.
- Pass lists and maps with `extra-inputs` as JSON.
- One job handles one resource, so include the template once per resource.
- Override `rules` to run on tags, schedules or merge requests.
</Recap>

<NextStep
    prevHref="/docs/guides/github-action/"
    prevTitle="Deploy with the GitHub Action"
    href="/docs/guides/production/"
    title="Going to production"
    description="Add secrets, health checks, volumes and rollbacks to your pipeline."
/>
