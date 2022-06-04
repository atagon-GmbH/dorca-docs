# React runtime

Use `react` for a Create React App, Vite or similar React build. The runtime builds the project and publishes the static output.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-react-hello).

## Before you begin

- A React project with a `package.json`.
- A build that produces static files.
- A Dorca Cloud account with the CLI logged in.

React builds run `yarn install` and `yarn build`.

<KeyIdea>
    React builds always use `yarn install`. `buildCommand` changes the build script, not the package manager.
</KeyIdea>

## Type values

```yaml
type: react
```

Aliases: `react:app`, `react:page`, `react.js:app`, `reactjs:page`.

## Project requirements

```text
package.json
src/
public/
```

The React page template runs:

```text
yarn install
yarn build
```

It does not detect another package manager for React. Use `buildCommand` when the build script has a different name:

```yaml
buildCommand: yarn build:production
```

The project must produce static files. Server-side rendering is not part of this runtime; use `next.js` for a statically exported Next.js app.

## Output folder

By default the runtime publishes `/build`:

```yaml
publishFolder: /build
```

If `publishFolder` is not set or is empty, it falls back to `/build`. The generated build also checks `build`, `dist` and `out`, so many Vite and Create React App setups work without extra configuration.


## `rootDir`

For monorepos, point the runtime at the React package:

```yaml
Resources:
  web:
    type: react
    source: ./
    rootDir: ./apps/web
    size: sm
```

`package.json` and the build output are resolved inside `rootDir`.

## Build packages

```yaml
packages:
  - imagemagick
  - vips-dev
```

Dorca Cloud provides the common Node.js build toolchain.

## Custom domains

```yaml
domains:
  - domainName: www.example.com
```

See [Custom domains and HTTPS](/docs/domains/).

## Full example

```yaml
Version: '2.3'
Cluster: dorca.dev
description: React dashboard
Resources:
  web:
    type: react
    source: ./apps/web
    size: sm
    buildCommand: yarn build
    publishFolder: /build
    domains:
      - domainName: app.example.com
```

## Common problems

### Build command not found

The install step is always `yarn install`. If the repository is npm- or pnpm-only, either commit a yarn-compatible setup or switch to a Dockerfile build.

### No output directory

Set `publishFolder` to the folder produced by the build, or make sure the build writes to `build`, `dist` or `out`.

### `package.json` missing

Point `source` or `rootDir` at the React package, not the repository root.

### Static export assumptions

The runtime serves static files. Client-side routing must work with static hosting. If the app depends on a Node server, use `nodejs` or `docker` instead.

<QuickCheck
    question="Which package manager does a React page build use for installation?"
    options={["The packageManager from package.json", "Yarn, regardless of packageManager", "Yarn, because React is knitting a tiny sweater for the bundle"]}
    answer={1}
>
Yarn. React builds run `yarn install` regardless of the `packageManager` field. Use `buildCommand` to change the build script.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Attach your own hostname to the React site."
/>
