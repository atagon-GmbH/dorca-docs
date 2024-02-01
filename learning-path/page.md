# Learning path

The docs support three ways of working. Pick the one that matches what you need right now.

- **Learn**, New to Dorca Cloud? Start here and build a mental model.
- **Build**, Have a task? Go to the [docs start page](/docs/#start-here).
- **Reference**, Already know the platform? Jump straight to: [`template.yaml`](/docs/template/), [CLI](/docs/cli/), [SDK](/docs/sdks/javascript/api-reference/)

## Before you begin

You'll get the most out of this path if you have:

- a Dorca Cloud account,
- Node.js installed if you deploy a Node.js app,
- a small app or static site you can deploy.

You don't need Docker or Kubernetes experience.

## The path

Each module has three parts: **read**, **do**, and **check**. The doing matters more than the reading.

### Module 1, Build a mental model

**Time:** about 15 minutes.

Read:

1. [Dorca Cloud essentials](/docs/essentials/)
2. [How Dorca Cloud works](/docs/howDoesItWork/)

You should be able to explain the difference between a template, a runtime, a deployment and an element.

<QuickCheck
    question="A deployment succeeds and creates an app. Which id stays stable when you deploy again: the deployment id or the element id?"
    options={["The element id", "The deployment id", "The id with the most aesthetically pleasing random letters"]}
    answer={0}
>
The **element id** stays stable. Each deploy gets a new deployment id, but the existing app or page is updated under the same element.
</QuickCheck>

### Module 2, Deploy something real

**Time:** about 20 minutes.

Read:

- [Your first Dorca Cloud deploy](/docs/howToGetStarted/)

Do:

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

Check:

- Open the live URL.
- Run `cloud info <elementId>` and find the port, size and domain.
- Run `cloud logs <elementId>`.

<QuickCheck
    question="Why does the tutorial ask you to bind the app to 0.0.0.0 instead of 127.0.0.1?"
    options={["Because 127.0.0.1 refuses to leave the house without its security blanket", "Because Dorca Cloud requires IPv6", "So the container port is reachable from outside the container"]}
    answer={2}
>
The container port must be reachable from outside the container. Binding to `127.0.0.1` only accepts connections from inside the container, so the platform cannot route traffic or run the health check.
</QuickCheck>

### Module 3, Choose and configure a runtime

**Time:** about 20 minutes.

Read:

1. [Runtimes overview](/docs/runtimes/) and its decision list.
2. The guide for your stack: [Node.js](/docs/runtimes/nodejs/), [Python](/docs/runtimes/python/), [Next.js](/docs/runtimes/nextjs/), [Docker](/docs/runtimes/docker/), or another runtime.

Do:

- Change one field in the template, such as `size` or `healthCheck.path`.
- Deploy again.
- Confirm the change with `cloud info`.

<KeyIdea>
    Static page runtimes (`react`, `next.js`, `vue`, `angular`) cannot run server-side code at request time. If the app needs a live server, choose `nodejs`, `python` or `docker`.
</KeyIdea>

### Module 4, Operate the app

**Time:** about 30 minutes.

Read the concept that matches your next problem:

- [Source code and uploads](/docs/source/)
- [Deployments and jobs](/docs/deployments/)
- [Environment variables](/docs/environment-variables/)
- [Persistent volumes](/docs/volumes/)
- [Custom domains and HTTPS](/docs/domains/)
- [Health checks](/docs/health-checks/)

Do:

- Add an environment variable and read it from the app.
- Attach a custom domain and inspect the DNS target.
- Add a volume if the app writes data.

For a database-backed app, run the database as a container with a persistent volume, or connect to an external managed database.

<QuickCheck
    question="You add a volume to an app and deploy. The app starts failing because its files are gone. What is the most likely cause?"
    options={["The volume is mounted over the application directory", "The volume is too small", "The volume got hungry and mistook the build directory for a seven-course meal"]}
    answer={0}
>
The volume is probably mounted over the application directory and is hiding the built code. Mount a data directory such as `/usr/src/app/uploads`, not `/usr/src/app`.
</QuickCheck>

### Module 5, Automate the workflow

**Time:** about 20 minutes.

Read:

- [CLI reference](/docs/cli/)
- [JavaScript SDK](/docs/sdks/javascript/)
- [Deploying from CI](/docs/guides/ci/)
- [Deploy with the GitHub Action](/docs/guides/github-action/)
- [Deploy with GitLab CI](/docs/guides/gitlab-ci/)
- [Monorepos and multiple services](/docs/guides/monorepos/)

Do:

- Write a small SDK deploy script.
- Make it exit non-zero when `result.success` is false.
- Run it in CI or locally against a staging template.

<QuickCheck
    question="Why is the SDK usually the better choice for a CI gate than cloud deploy?"
    options={["It deploys faster", "It returns success, so the job can exit non-zero", "It deploys while making direct eye contact with production"]}
    answer={1}
>
The SDK returns a result object with `success`, so the job can exit non-zero when a deployment fails. The CLI is built for interactive use and does not currently fail the shell on a failed resource.
</QuickCheck>

### Module 6, Prepare for production

**Time:** about 15 minutes.

Read:

- [Going to production](/docs/guides/production/)

Do:

- Work through the production checklist.
- Confirm that secrets are outside the template.
- Confirm that persistent data has a volume or a database backup plan.
- Confirm that a health endpoint exists.
- Re-deploy from a clean environment.

## How to make it stick

The pages are built around a few simple habits. You can lean into them on purpose.

### Try to remember before you reread

Answer the **Quick check** before you reopen the page. The effort of recalling makes the reread stick better than reading it again first.

### Review after a day, then a week

Come back to the path after one day and again after a week. Spend the time on the modules where the check felt hard, not the ones you already know.

### Mix related topics

Compare two runtimes, or two deployment scenarios, instead of rereading one page. For example, compare Node.js with Docker, or template deployments with registry images.

### Say it in your own words

After each module, write two sentences:

1. What does this part do?
2. When would I choose it over an alternative?

If you can't write the second sentence, you have a mental-model gap, not a memorisation problem.

### Build, then remove the training wheels

Start from a full example. Then change one thing without looking at the example. Then write the template fragment from scratch. Each pass gives you less scaffolding.

<Recap>
- Learn mode gives you the mental model.
- Build mode gets a task done.
- Reference mode answers a specific question.
- The path is: model → deploy → runtime → operate → automate → production.
- Quick checks are for practice, not exams.
</Recap>

<NextStep
    prevHref="/docs/"
    prevTitle="Documentation"
    href="/docs/howToGetStarted/"
    title="Your first Dorca Cloud deploy"
    description="Start the hands-on part of the path."
/>
