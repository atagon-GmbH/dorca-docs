# Dorca Cloud CLI reference

The `cloud` CLI is the command-line client for Dorca Cloud. It logs you in, creates templates, deploys resources and shows logs and element details without leaving the terminal.

<LearningGoals>
- Find the command for a specific task.
- Understand the arguments and options of every command.
- Know where the CLI stores its token and how to point it at another endpoint.
</LearningGoals>

## Before you begin

- You need a Dorca Cloud account and an API token.
- Run the deploy commands from the directory that contains `template.yaml`.

## Installation

Install the latest release with the installer for your platform.

```bash
# Linux and macOS
curl -fsSL https://dorca.dev/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://dorca.dev/install.ps1 | iex"
```

The installer downloads the `cloud` binary, verifies it and adds it to your `PATH`. Confirm the install:

```bash
cloud --version
```

If `cloud` is not found, open a new terminal so the updated `PATH` is picked up.

## Command overview

- **[`cloud login`](#cloud-login)**, Authenticate and store an API token.
- **[`cloud init`](#cloud-init)**, Create a `template.yaml` for the current directory.
- **[`cloud deploy`](#cloud-deploy)**, Build and deploy every resource in a template.
- **[`cloud list`](#cloud-list)**, List apps, pages and databases.
- **[`cloud logs`](#cloud-logs)**, Print an element's logs.
- **[`cloud info`](#cloud-info)**, Show an element's configuration.
- **[`cloud ssh`](#cloud-ssh)**, Open an SSH session to an app.
- **[`cloud domain`](#cloud-domain)**, Get a domain's DNS target or manage the domains of an element.
- **[`cloud secrets`](#cloud-secrets)**, Add, list, remove or import tenant secrets.
- **[`cloud remove`](#cloud-remove)**, Delete an element and its runtime.

Every command supports `-h, --help` and `-V, --version`.

<Note>
    `cloud deploy` prints deployment failures but does not currently exit with a non-zero code when one resource fails. For CI, use the [JavaScript SDK](/docs/sdks/javascript/) and check `result.success`, or see [Deploying from CI](/docs/guides/ci/).
</Note>

## `cloud login`

Log in and store an API token.

```bash
cloud login
cloud login --token "<token>"
```

Aliases: `l`

- **`-t, --token <token>`**, Provide the token non-interactively.

Without a token, the command opens the dashboard at `/cli/auth`, asks you to create a token and prompts for it. Tokens are longer than 10 characters and contain `::`.

Before saving the token, the CLI checks that Dorca Cloud responds and that the token is valid. The token is written to the CLI configuration file and used by every later command.

## `cloud init`

Create a `template.yaml` for the current directory.

```bash
cloud init
cloud init my-app
cloud init my-app --runtime nodejs:20 --startfile server.js
```

Alias: `new`

- **`[name]`**, Resource name to use for detected apps. Defaults to the detected package or folder name.
- **`-n, --name <name>`**, Same as the positional name. Takes precedence.
- **`-r, --runtime <runtime>`**, Force a runtime such as `nodejs:20`, `python:3` or `html`.
- **`-f, --startfile <file>`**, Force the start file, for example `index.js` or `app.py`.
- **`-s, --source <path>`**, Force the source path, for example `./` or `./services/api`.
- **`-R, --region <region>`**, Force the region. The current region is `HEL`.

The command scans the current directory and skips `temp`, `node_modules`, `.next` and `.venv`. It detects:

- `package.json` files. If the dependencies include `next`, the type is `next.js`; `react` becomes `react`; `vue` becomes `vue.js`; otherwise `nodejs:20`.
- `requirements.txt` files as `python:3`.
- `index.html` files as `html`.

For Node.js and Python it looks for a start file and a port. The generated template contains:

```yaml
# yaml-language-server: $schema: https://dorca.dev/schema.json
Version: '2.3'
Cluster: dorca.dev
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
```

`cloud init` refuses to run when a `template.yaml` already exists in the directory.

## `cloud deploy`

Deploy every resource in a template.

```bash
cloud deploy
cloud deploy ./config/prod.template.yaml
```

Aliases: `d`, `install`, `run`, `i`, `push`

- **`[templateFileName]`**, Default: `template.yaml`. Path to the YAML file to deploy. Relative to the current directory.

What the command does:

1. Reads and parses the YAML file.
2. Takes the entries under `Resources` in file order.
3. Uploads the source for each resource. Local directories are archived; Git URLs, HTTPS `.tar` URLs, pre-uploaded keys and `registry://` references are passed through.
4. Starts a deployment job and streams its log into the terminal.
5. Prints a live log URL in the form `https://dorca.dev/d/<deploymentId>`.
6. Prints a build summary with the live URL of the deployed resource.

Each resource is deployed independently. A failed resource does not prevent the remaining resources from being processed. Check the summary and `cloud list` to see which resources succeeded.

The command requires a valid saved token. Run `cloud login` first, or pass a token on a previous login command.

## `cloud list`

List all elements in your account.

```bash
cloud list
```

Aliases: `listAll`, `show`, `ls`, `ll`, `ps`

The table contains the element id, name, domain, status and last change time. Use the element id with `cloud logs`, `cloud info` and `cloud remove`.

## `cloud logs`

Print the logs of an element.

```bash
cloud logs <elementId>
```

Aliases: `log`, `getLogs`

- **`[elementId]`**, Element id from `cloud list`, for example `container-my-app-a1b2c3d`. Required; running the command without it prints the help text.

The command includes related build and deployment logs. At most the last 1000 lines are returned.

## `cloud info`

Show all information about an element.

```bash
cloud info <elementId>
```

Alias: `inspect`

- **`[elementId]`**, Element id from `cloud list`. Required.

The output is a plain list of key/value pairs. Apps include image, ports, variables, volumes, domains, size, region and capacity. Pages include their domains and background image.

## `cloud ssh`

Open an interactive SSH session to an app container.

```bash
cloud ssh <elementId>
```

Alias: `shell`

- **`[elementId]`**, Element id of an app from `cloud list`. Required.

The command reads the app's domain and generated SSH password from its element info and connects as `container-<elementId>` on port `2222`. The password is passed to the SSH client automatically, so no manual prompt is needed. If the connection fails, the command prints the manual `ssh` command and the password.

## `cloud domain`

Get the DNS target for a domain and manage the custom domains of an element.

```bash
cloud domain getTarget app.example.com
cloud domain getTarget app.example.com --raw
cloud domain add <elementId> app.example.com
cloud domain list <elementId>
cloud domain remove <elementId> app.example.com
```

Alias: `domains`

- **`getTarget <domainName>`** (alias `target`), Print the DNS target the domain has to point to. Point the domain's `CNAME` record to the returned value. Use `--raw` to print only the target, which is useful in scripts.
- **`add <elementId> <domainName>`** (alias `set`), Attach a domain to an element. The domain is created if it does not exist yet, and the command prints the DNS target to configure.
- **`list <elementId>`** (alias `ls`), Print the domains attached to an element.
- **`remove <elementId> <domainName>`** (aliases `rm`, `delete`), Detach a domain from an element. The domain record itself is kept.

## `cloud secrets`

Manage the tenant secrets that container variables can reference.

```bash
cloud secrets add DB_PASSWORD super-secret
cloud secrets list
cloud secrets remove DB_PASSWORD
cloud secrets import .env
cloud secrets import .env production
```

Alias: `secret`

`add` creates a secret or updates its value. `remove` deletes it. `list` prints names and ids, but never values. `import` reads a `.env` file and creates one secret per key; with a name, imported secrets are prefixed as `<name>_KEY`.

Reference a secret from a variable with `${SECRET_NAME}`:

```yaml
variables:
  DB_PASSWORD: ${DB_PASSWORD}
```

The value is injected when the container configuration is written. Redeploy the app or change a variable after updating a secret. You can also manage secrets in the dashboard under **Settings → Secrets**.

## `cloud remove`

Remove an element and its container or static site.

```bash
cloud remove <elementId>
```

Aliases: `r`, `delete`, `rm`

- **`[appIndexKey]`**, Element id from `cloud list`. The command requires the id; without it, it prints a prompt instead of deleting anything.

Removal deletes the element and its running app or static site. Make sure data you need is backed up first.

## Global flags

- **`-h, --help`**, Show help for the current command.
- **`-V, --version`**, Print the CLI version.

## Configuration

The CLI stores its access token in a JSON file managed by the `atagon-cloud-cli` application directory:

- **macOS**, `~/Library/Preferences/atagon-cloud-cli/config.json`
- **Linux**, `~/.config/atagon-cloud-cli/config.json`
- **Windows**, `%APPDATA%\atagon-cloud-cli\Config\config.json`

On Linux, `XDG_CONFIG_HOME` is respected. Deleting the file logs you out. Back it up if you want to preserve the token across machines.

### Custom endpoints

The underlying SDK reads two environment variables:

- **`BACKEND_URL`**, Default: `https://api.dorca.dev`. Purpose: Dorca Cloud API endpoint.
- **`FRONTEND_URL`**, Default: `https://dorca.dev`. Purpose: Dashboard base URL used for login links and live-log links.

Set them when running the CLI against a development environment:

```bash
BACKEND_URL=http://127.0.0.1:3003 FRONTEND_URL=http://localhost:3000 cloud deploy
```

<QuickCheck
    question="Which command prints the recent logs of an app, and which id does it need?"
    options={["cloud logs <elementId> with the element id", "cloud info <elementId> with the deployment id", "Sacrifice a USB stick to the terminal gods and wait for a rainbow"]}
    answer={0}
>
`cloud logs <elementId>` needs the **element id** from `cloud list`, not the deployment id shown in the live-log URL.
</QuickCheck>

<Recap>
- `cloud login` stores a token for later commands.
- `cloud init` scaffolds a template; `cloud deploy` builds and releases it.
- `cloud list`, `cloud logs` and `cloud info` are the first inspection tools.
- `cloud ssh` opens a shell inside an app container.
- `cloud secrets` manages the tenant secrets used by `${SECRET_NAME}` variable references. You can also use **Settings → Secrets** in the dashboard.
- `cloud remove` deletes the element and its runtime.
- CLI configuration lives in an OS-specific config directory.
</Recap>

<NextStep
    prevHref="/docs/template-examples/"
    prevTitle="Template examples"
    href="/docs/sdks/javascript/"
    title="Use the JavaScript SDK"
    description="Deploy and manage resources from Node.js and CI."
/>
