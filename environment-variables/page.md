# Environment variables and secrets

Environment variables are injected into the running container. Use them for database URLs, API keys, feature flags and runtime configuration.

<LearningGoals>
- How to declare runtime variables.
- How updates and removals behave.
- How secret references resolve into container variables.
- How to handle database variables.
</LearningGoals>

## Declaring variables

```yaml
Resources:
  my-app:
    type: nodejs:20
    source: ./
    startFile: index.js
    httpPort: 3000
    variables:
      NODE_ENV: production
      LOG_LEVEL: info
      DATABASE_URL: postgres://app:secret@db:5432/app
```

Keys and values are strings. YAML numbers and booleans are converted to environment-variable strings by the runtime, but write strings explicitly for clarity.

Variables are available to the process at runtime. They are **not** passed as Docker build arguments, so they cannot be used by a generated `RUN` step during the image build.

## Reading variables

### Node.js

```javascript
const databaseUrl = process.env.DATABASE_URL;
const port = Number(process.env.PORT ?? 3000);
```

### Python

```python
import os

database_url = os.environ.get("DATABASE_URL")
port = int(os.environ.get("PORT", "5000"))
```

### Docker

Your image receives the variables through its normal container environment. Whether they are also used at build time depends on your Dockerfile.

## Updating variables

Variables are merged into an existing app. A key that is present in the new deployment overwrites the old value:

```yaml
variables:
  LOG_LEVEL: debug
```

A key that is absent from the template is not deleted from an existing app. Remove it explicitly when you need to:

```javascript
await cloud.use(elementId).removeVariable("LOG_LEVEL");
```

Adding, changing or removing a variable updates the app configuration. The running container is recreated when the variable set changes.

## Managing variables with the SDK

```javascript
const element = cloud.use(elementId);

await element.addVariable("LOG_LEVEL", "debug");
await element.addVariable("FEATURE_SEARCH", "on");

const result = await element.listVariables();
console.log(result.variables);

await element.removeVariable("FEATURE_SEARCH");
```

- **`addVariable(name, value)`**, Add or overwrite a variable.
- **`listVariables()`**, Read the current map.
- **`removeVariable(name)`**, Delete a variable.

For page elements, variables are stored on the page record; apps receive them in the container environment.

## Secrets

Secrets live in the tenant secret store, not in `template.yaml`. Write `${SECRET_NAME}` in a variable value and the platform replaces it with the real value when the container configuration is written:

```yaml
variables:
  STRIPE_SECRET_KEY: ${STRIPE_SECRET_KEY}
  DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
```

The placeholder is safe to commit. The real value is not written to the template or to the app record. Secret names belong to your tenant. You can use more than one reference in the same value. If a name does not exist, the deployment fails instead of starting the container with a literal `${...}`.

The platform reads secrets when it writes the container configuration. After you change a value, redeploy the app or change a variable so the configuration is written again.

### From the dashboard

Open **Settings → Secrets**. Use **Add new secret** to create one and the remove button in the list to delete one. The value is encrypted and is not shown again after you save it.

### From the CLI

```bash
cloud secrets add DB_PASSWORD super-secret
cloud secrets list
cloud secrets remove DB_PASSWORD
cloud secrets import .env
cloud secrets import .env production
```

`cloud secrets import` reads a `.env` file and creates one secret per key. The optional name is a prefix, so `cloud secrets import .env production` stores `production_DB_PASSWORD` for `DB_PASSWORD=...`.

### From the SDK

```javascript
await cloud.addSecret("DB_PASSWORD", "super-secret");

const result = await cloud.listSecrets();
console.log(result.results);

await cloud.removeSecret("DB_PASSWORD");
```

`addSecret()` creates or updates a secret. `listSecrets()` returns names and ids but never values. `removeSecret()` deletes one.

### From the API

You can also manage secrets through the external API:

```text
POST /api/v3/secrets/add      { "name": "...", "value": "..." }
POST /api/v3/secrets/remove   { "name": "..." }
POST /api/v3/secrets/list
```

## Database variables

A database container reads its configuration from variables defined by its image. For a PostgreSQL container, these are:

```yaml
Resources:
  db:
    type: docker
    source: ./db
    httpPort: 5432
    variables:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_USER: app
      POSTGRES_DB: app
```

- **`POSTGRES_PASSWORD`**, Required by the image. Store it in the secret store and reference it as shown above.
- **`POSTGRES_USER`**, Default: `postgres`
- **`POSTGRES_DB`**, Default: `postgres`

Store the password outside the template. See [Databases from official images](/docs/runtimes/docker/#databases-from-official-images) for the full deployment example.

## Variables versus template fields

Some behaviour is configured by resource fields, not environment variables:

- **Port the app listens on**, `httpPort`
- **Persistent data**, `volumes`
- **Custom hostname**, `domains`
- **Runtime configuration**, `variables`
- **Build command**, `buildCommand`

Setting `PORT` in `variables` does not automatically change the platform's `httpPort`. Keep them consistent, or let the app read the port the platform gives it.

## Common problems

### The app reads `undefined`

Check that the variable is on the deployed element, not only in your local shell:

```bash
cloud info <elementId>
```

### The value contains a colon or hash

YAML interprets some unquoted values. Quote complex values:

```yaml
variables:
  DATABASE_URL: "postgres://user:pass@host:5432/db?sslmode=require"
```

### A real secret was committed to the template

Treat it as leaked. Rotate the secret, remove the real value from the template, and store the new value in the secret store. Keep only the `${SECRET_NAME}` reference in the template.

### The deployment fails with a missing secret

The referenced secret does not exist in the tenant secret store. Create it first:

```bash
cloud secrets add SECRET_NAME value
```

Check the name in the template matches the secret name exactly.

### The container still runs with an old secret value

Secret values are read when the container configuration is written. After updating a secret, redeploy the app or change a variable so the configuration is written again.

### The build cannot see a variable

`variables` are runtime values. If your Dockerfile needs a build argument, set it in the Dockerfile or use a build-time secret mechanism supported by your registry/build setup.

<QuickCheck
    question="You removed a key from the template's variables, but it is still set on the running app. Why?"
    options={["The app did not redeploy", "Variables only leave after being formally escorted out by a butler", "Variables are merged; removing a key from the template doesn't delete it"]}
    answer={2}
>
Variables are merged into an existing app. Removing a key from the template does not delete it. Use `removeVariable()` or the dashboard to remove it explicitly.
</QuickCheck>

<Recap>
- `variables` are injected at runtime, not as Docker build arguments.
- Updates overwrite matching keys but do not delete missing ones.
- Use `addVariable()`, `listVariables()` and `removeVariable()` to manage variables.
- Use `${SECRET_NAME}` in a variable to pull a value from the tenant secret store.
- Manage secrets in the dashboard, with `cloud secrets`, the SDK or the external API. Redeploy after changing one.
</Recap>

<NextStep
    prevHref="/docs/volumes/"
    prevTitle="Persistent volumes"
    href="/docs/template/"
    title="Back to the template reference"
    description="See every field and validation rule in one place."
/>
