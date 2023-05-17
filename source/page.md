# Source code and uploads

Every deployment needs a `source`. Depending on the value, the CLI or SDK uploads local files, fetches a repository, or pulls an image from a registry.

<LearningGoals>
- Which source types Dorca Cloud accepts.
- How local folders are archived and which files are excluded.
- How Git repositories, archives and registry images are resolved.
</LearningGoals>

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./services/api
```

## Source types

- **`./` or `./services/api`**, The SDK uploads the folder.
- **`./build/app.tar`**, The local archive is uploaded directly.
- **`https://github.com/owner/repo`**, Dorca Cloud fetches the repository.
- **`owner/repo`**, Same as a repository URL, for the matching provider.
- **`https://example.com/source.tar`**, The archive is downloaded over HTTPS.
- **`registry://...`**, An image reference used only by `app:dockerImage`.

Arbitrary `http://` URLs, raw source files and unsupported schemes are rejected.

## Local folders

Local paths are resolved from the directory where you run `cloud deploy` or the Node.js process, not from the directory that contains `template.yaml`.

```bash
cd my-project
cloud deploy ./config/prod.template.yaml
```

Here `source: ./services/api` still means `my-project/services/api`.

The SDK uploads the folder and Dorca Cloud prepares it for the build.

### What is excluded

The uploader always skips:

- `node_modules`
- `.next`
- `.idea`
- `.git`
- `.venv`

Additional patterns come from `.cloudignore` in the current working directory. If that file does not exist, `.dockerignore` is used instead. Both files use gitignore-style syntax:

```text
# .cloudignore
coverage/
tmp/
*.log
!important.log
```

A `.gitignore` file is not read by the uploader. If you rely on `.gitignore` to keep artifacts out of deployments, copy the relevant patterns into `.cloudignore`.

### Size limit

The source archive must be at most **10,000 MB**. Large videos, datasets, model files and build output should not be part of the deployment source. Put runtime data on a [persistent volume](/docs/volumes/) instead.

### Archives

A local `.tar` file is uploaded directly:

```yaml
source: ./artifacts/app.tar
```

The archive must contain the project at its root. Use `rootDir` if the project sits in a subdirectory.

## Git repositories

GitHub, GitLab, Bitbucket Cloud and Azure DevOps repositories are supported. Use a full URL or a provider-style owner/repository string:

```yaml
source: https://github.com/example/my-app
```

```yaml
source: example/my-app
```

Dorca Cloud resolves the repository and selected ref. Private repositories use the Git credentials connected to your account.

### Selecting a branch or tag

Pass `repoTag` when you want a specific branch or tag:

```javascript
await cloud.deploy({
    name: "my-app",
    type: "nodejs:20",
    source: "https://github.com/example/my-app",
    repoTag: "release/2026-11",
    startFile: "index.js",
    httpPort: 3000,
});
```

When `repoTag` is omitted, the repository's default branch is used.

### Private repositories

Connect the provider in the dashboard, then use the repository URL. Credentials stay in your account and never need to be committed.

## Registry images

`app:dockerImage` pulls an existing image instead of building one:

```yaml
Resources:
  worker:
    type: dockerImage
    source: registry://registry.example.com/team/worker:1.4.2
    httpPort: 8080
    size: sm
```

The image must be reachable by Dorca Cloud. Configure private registry credentials in the dashboard.

## Choosing a source

- **Local development and first deploy**, Local folder
- **CI job that checks out the repository**, Local folder or Git URL
- **Monorepo with several deployable packages**, Local folder with `source` and `rootDir`
- **Reproducible build from a tagged release**, Git URL with `repoTag`
- **Prebuilt artifact**, Local `.tar` file
- **Existing image pipeline**, `registry://` with `dockerImage`

<QuickCheck
    question="You added a build folder to .gitignore, but it is still uploaded. Why?"
    options={["The folder is outside the source path", "The uploader uses .cloudignore or .dockerignore, not .gitignore", "The uploader only reads .gitignore on alternate Tuesdays during a full moon"]}
    answer={1}
>
The uploader does not read `.gitignore`. It uses `.cloudignore` when present, otherwise `.dockerignore`. Add the folder to one of those files.
</QuickCheck>

<Recap>
- Local folders and `.tar` files are uploaded; Git and registry sources are passed through.
- `.cloudignore` overrides `.dockerignore`; `.gitignore` is not used.
- Archives are limited to 10,000 MB.
- Private Git repositories use credentials connected to your account.
</Recap>

<NextStep
    prevHref="/docs/template-examples/"
    prevTitle="Template examples"
    href="/docs/deployments/"
    title="Deployments and jobs"
    description="See what happens after source is uploaded."
/>
