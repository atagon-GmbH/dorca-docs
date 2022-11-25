# Angular runtime

Use `angular` for an Angular app. The runtime builds it and publishes the browser bundle.

## Before you begin

- An Angular project with a `package.json`.
- A browser build configured in `angular.json`.
- A Dorca Cloud account with the CLI logged in.

<KeyIdea>
    Angular builds the project and publishes the browser bundle, usually from `dist/<project>/browser`.
</KeyIdea>

## Type values

```yaml
type: angular
```

Aliases: `angularjs`, `angular:page`.

## Project requirements

```text
package.json
angular.json
src/
```

The runtime requires a `package.json`. It reads `packageManager` from it:

```json
{
  "packageManager": "pnpm@10.0.0"
}
```

When the field is absent, yarn is used.

## Build process

```text
<packageManager> install
<packageManager> build
```

Override the build command when needed:

```yaml
buildCommand: pnpm build:production
```

## Output detection

Angular commonly writes its browser bundle to `dist/<project>/browser`. The runtime:

1. Looks for a `browser` directory up to two levels deep under `dist`.
2. Copies that directory's contents to the release folder.
3. Otherwise copies `dist`, `build` or `out`.


## `rootDir`

```yaml
Resources:
  admin:
    type: angular
    source: ./
    rootDir: ./apps/admin
    size: sm
```

`package.json` is resolved inside `rootDir`.

## Build packages

```yaml
packages:
  - imagemagick
  - vips-dev
```

## Custom domains

```yaml
domains:
  - domainName: admin.example.com
```

## Full example

```yaml
Version: '2.3'
Cluster: dorca.dev
description: Angular admin console
Resources:
  admin:
    type: angular
    source: ./apps/admin
    region: HEL
    size: sm
    buildCommand: pnpm build
    domains:
      - domainName: admin.example.com
```

## Common failures

- **`An Angular project needs a package.json file`**, Point `source` or `rootDir` at the Angular package.
- **Package manager cannot be prepared**, Check that `packageManager` names a supported manager and a valid version.
- **Build command fails**, Run the same command locally with the same Node.js version.
- **Browser bundle not found**, Check `angular.json` output paths and set `buildCommand` if needed.
- **Large initial bundle**, Adjust the Angular build configuration; the platform publishes what the build produces.

<QuickCheck
    question="Where does the Angular runtime usually find the files it publishes?"
    options={["In the repository root", "Inside a folder labelled ‘definitely-not-angular’", "In the browser bundle under dist, commonly dist/<project>/browser"]}
    answer={2}
>
In the browser bundle under `dist`, commonly `dist/<project>/browser`. It falls back to `dist`, `build` or `out`.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Serve the Angular app from your own hostname."
/>
