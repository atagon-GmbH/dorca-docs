# Vue runtime

Use `vue` for a Vue or Vite project. The runtime builds it and publishes the static output.

## Before you begin

- A Vue project with a `package.json`.
- A build that produces static files.
- A Dorca Cloud account with the CLI logged in.

<KeyIdea>
    Vue reads `packageManager` from `package.json`; when it is absent, the build uses yarn. The output is taken from `dist`, `build` or `out`.
</KeyIdea>

## Type values

```yaml
type: vue
```

Aliases: `vue.js`, `vuejs`, `vue:page`.

## Project requirements

```text
package.json
src/
public/
```

The runtime requires a `package.json`. It reads `packageManager` from it, defaulting to yarn when the field is absent:

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

## Build process

```text
<packageManager> install
<packageManager> build
```

Override the build command when the project uses a custom script:

```yaml
buildCommand: pnpm build:production
```

The output is copied from the first available folder in this order:

```text
dist
build
out
```


## `rootDir`

```yaml
Resources:
  web:
    type: vue
    source: ./
    rootDir: ./apps/web
    size: sm
```

`package.json` is resolved inside `rootDir`. If your lockfile and workspace configuration live at the repository root, make sure the selected package can install its dependencies on its own.

## Build packages

```yaml
packages:
  - imagemagick
  - vips-dev
```

## Custom domains

```yaml
domains:
  - domainName: app.example.com
```

## Full example

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Vue dashboard
Resources:
  web:
    type: vue
    source: ./apps/web
    region: HEL
    size: sm
    buildCommand: pnpm build
    domains:
      - domainName: app.example.com
```

## Common failures

- **`A Vue project needs a package.json file`**, Point `source` or `rootDir` at the package containing `package.json`.
- **Install fails**, Check `packageManager` and commit the matching lockfile.
- **Build command fails**, Run the same command locally and fix the script.
- **Output is empty**, Confirm the build writes to `dist`, `build` or `out`.
- **Client-side routes 404**, Static hosting needs a fallback strategy; if the app depends on a server, use `nodejs` or `docker`.

<QuickCheck
    question="Which field changes the build script, and which field changes the package manager?"
    options={["buildCommand changes both", "Whisper the package manager’s name into package.json at midnight", "buildCommand changes the script; packageManager changes the package manager"]}
    answer={2}
>
`buildCommand` changes the build script. The package manager comes from `packageManager` in `package.json`, defaulting to yarn.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Attach your own hostname to the Vue site."
/>
