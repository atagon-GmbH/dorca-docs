# Docker and registry images

Use `docker` when you have a Dockerfile. Use `dockerImage` when the image already exists in a registry.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-docker-hello).

## Before you begin

- A repository containing a Dockerfile, or a reachable `registry://` image.
- An image that listens on a known HTTP port.
- A Dorca Cloud account with the CLI logged in.

<KeyIdea>
    With the Docker runtime, your Dockerfile controls the start command. `startFile` and `buildCommand` are not used.
</KeyIdea>

## Docker runtime

```yaml
Resources:
  my-service:
    type: docker
    source: ./
    httpPort: 8080
    size: md
```

Aliases: `docker:app`.

### Dockerfile detection

When `dockerFile` is omitted, the builder checks these paths relative to `rootDir`:

```text
Dockerfile
dockerfile
Dockerfile.prod
Dockerfile.dev
docker/Dockerfile
dockerfiles/Dockerfile
.docker/Dockerfile
```

Set the path explicitly when the file has another name:

```yaml
dockerFile: ./docker/production.Dockerfile
```

The path is validated and cannot reference parent directories (`.`).

### HTTP port

If `httpPort` is omitted, the first `EXPOSE` instruction in the Dockerfile is used:

```dockerfile
EXPOSE 8080
```

If there is no `EXPOSE` and no `httpPort`, the deployment fails:

```text
No HTTP port could be detected in the Dockerfile. Add an EXPOSE instruction or specify the httpPort.
```

The app must listen on that port and bind to `0.0.0.0`.

### Build context

Keep paths inside the Dockerfile relative to the project root.

### `rootDir`

```yaml
type: docker
source: ./
rootDir: ./services/worker
dockerFile: ./Dockerfile
```

The Dockerfile is resolved inside `rootDir`.

### Example Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --production
COPY . .
ENV NODE_ENV=production
EXPOSE 8080
CMD ["node", "server.js"]
```

### Runtime features

- **Volumes**, Yes
- **Variables**, Yes, as container environment
- **Domains**, Yes
- **Health check**, Yes
- **`startFile`**, No; your Dockerfile controls the command
- **`buildCommand`**, No; use Dockerfile `RUN` steps
- **`packages`**, No; install packages in the Dockerfile

## Registry images

`dockerImage` runs an image that was built elsewhere:

```yaml
Resources:
  worker:
    type: dockerImage
    source: registry://registry.example.com/team/worker:1.4.2
    httpPort: 8080
    volumes:
      - volumeName: worker-data
        volumePath: /var/lib/worker
        volumeSize: 20
```

Aliases: `dockerImage:app`.

`source` must start with `registry://`. The image is validated, pulled and placed. No build log is produced because there is no build.

`httpPort` defaults to 80 for registry images when omitted.

## Databases from official images

A database such as PostgreSQL is an ordinary container. Run the official image with the `docker` runtime, mount a volume for its data directory and pass the image's variables:

`db/Dockerfile`:

```dockerfile
FROM postgres:17
```

```yaml
Resources:
  orders-db:
    type: docker
    source: ./db
    httpPort: 5432
    region: HEL
    size: sm
    variables:
      POSTGRES_PASSWORD: ${ORDERS_DB_PASSWORD}
      POSTGRES_USER: orders
      POSTGRES_DB: orders
    volumes:
      - volumeName: orders-db-data
        volumePath: /var/lib/postgresql/data
        volumeSize: 20
```

The container exposes the database port. Connect from your app with an explicit connection string, and keep the same `volumeName` across deploys to keep the data.

<Note>
    Dorca Cloud does not manage backups, replication, failover or version upgrades for a database you run this way. Use an external managed database if you need those features.
</Note>

## Variables and secrets

Variables are injected into the container at runtime:

```yaml
variables:
  DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
```

Store `DB_PASSWORD` in the secret store, or add it in the dashboard under **Settings → Secrets**. The reference is resolved before the container configuration is written. Variables are not available as Docker build arguments. See [Environment variables](/docs/environment-variables/).

## Volumes

```yaml
volumes:
  - volumeName: data
    volumePath: /var/lib/worker
    volumeSize: 20
```

See [Persistent volumes](/docs/volumes/).

## Health check

```yaml
healthCheck:
  path: /healthz
  initialWait: 15000
  interval: 5000
  timeout: 180000
```

Container images often need a longer `initialWait` than managed runtimes.

## Common problems

- **`No Dockerfile could be found`**, Add a supported filename or set `dockerFile`.
- **Dockerfile syntax error**, Run `docker build` locally and fix the reported line.
- **No HTTP port**, Add `EXPOSE` or set `httpPort`.
- **App not reachable**, Bind to `0.0.0.0` and verify the container port.
- **Image not found**, Check the `registry://` reference and registry credentials.
- **`registry://` rejected**, Use `type: dockerImage`, not `docker`.

<QuickCheck
    question="How does the Docker runtime determine the HTTP port when httpPort is omitted?"
    options={["It reads the first EXPOSE instruction", "It always uses port 80", "It slides a polite note under the Dockerfile’s door"]}
    answer={0}
>
It reads the first `EXPOSE` instruction in the Dockerfile. If there is no `EXPOSE` and no `httpPort`, the deploy fails.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/guides/production/"
    title="Going to production"
    description="Check secrets, health and rollback for a Docker service."
/>
