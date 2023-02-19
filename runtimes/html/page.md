# Static HTML runtime

Use `html` for plain HTML/CSS/JS or for a frontend you already built. The files are served as-is from a static container.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-static-hello).

## Before you begin

- A static folder with `index.html` at its root.
- A Dorca Cloud account with the CLI logged in.

<KeyIdea>
    The `html` runtime does not build anything. It serves the uploaded folder as-is. Build the site locally first, or use a page runtime that builds for you.
</KeyIdea>

## Type values

```yaml
type: html
```

Aliases: `html:app`, `static`, `static:app`, `app:Static`.

## How it builds

Dorca Cloud serves the uploaded files from a small static container.

- `httpPort` is fixed at 80.
- There is no build step.
- Source files are served exactly as uploaded.

## Project layout

The entry point is `index.html` at the root of `source`:

```text
my-site/
├── index.html
├── styles.css
├── app.js
└── assets/
    └── logo.svg
```

```yaml
Resources:
  my-site:
    type: html
    source: ./my-site
    size: sm
```

If the files sit in a nested folder, point `source` at that folder:

```yaml
source: ./dist
```

## Example with a custom domain

```yaml
Version: '2.3'
Cluster: dorca.dev
Resources:
  docs-site:
    type: html
    source: ./public
    region: HEL
    size: sm
    domains:
      - domainName: docs.example.com
```

## Volumes

The runtime accepts volumes, but a static site normally has no data to persist. Put writable data in an API or database instead.

## Health check

A static container can use the standard health check:

```yaml
healthCheck:
  path: /
```

Because the check treats any HTTP response as reachable, a `404` also passes. That is usually fine for a static site.

## When to use this runtime

- **Plain HTML/CSS/JS**, React, Vue or Angular source
- **A pre-built `dist/` or `build/` folder**, Next.js with static export
- **Documentation output**, A framework build that should run on the platform

For React, Next.js, Vue and Angular, use the corresponding page type so the platform runs the build for you.

## Common problems

### The site returns 404

Check that `index.html` exists at the root of `source`. A common mistake is pointing `source` at the repository root while the site lives in `public/` or `dist/`.

### Assets return 404

Keep asset paths relative to the deployed root. Absolute paths that assume a local development server may break after upload.

### The site is stale

It deploys the files you uploaded. Rebuild locally if you deploy a pre-built folder, or switch to a page runtime so the build runs on the platform.

<QuickCheck
    question="Where must index.html be for the html runtime?"
    options={["Wherever your hopes and dreams are currently stored", "At the root of source", "In the repository root, even when source is a subfolder"]}
    answer={1}
>
At the root of `source`. If the files are in `dist/` or `public/`, use that folder as `source`.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Attach your own hostname to the static site."
/>
