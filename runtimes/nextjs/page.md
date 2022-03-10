# Next.js runtime

Use `next.js` for a Next.js app that can be exported as static files. Dynamic server-side rendering isn't supported by this runtime.

A complete runnable project is in the [demo repository](https://github.com/atagon-GmbH/dorca-nextjs-hello).

## Before you begin

- A Next.js project with `output: 'export'` configured.
- A `next.config.js`, `next.config.ts` or `next.config.mjs` file at the project root (or inside `rootDir`).
- A Dorca Cloud account with the CLI logged in.

<KeyIdea>
    Static export is mandatory. The Next.js runtime cannot run server components, route handlers or server actions at request time.
</KeyIdea>

## Type values

```yaml
type: next.js
```

Aliases: `nextjs`, `next.js:app`, `next.js:page`, `nextjs:app`, `nextjs:page`.

## Required Next.js configuration

Static export must be enabled in `next.config.js`, `next.config.ts` or `next.config.mjs`. When `rootDir` is set, the config is resolved inside that directory:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
    output: "export",
    images: {
        unoptimized: true,
    },
};

export default nextConfig;
```

`images.unoptimized` is required when the project uses `next/image`, because the static export cannot run the Next.js image optimizer.

The deployment fails before the build if no config file is found or if `output: 'export'` is missing:

```text
Next.js config file (next.config.js) is missing static export configuration.
```

## Project layout

```text
website/
├── package.json
├── next.config.js
├── app/
└── public/
```

```yaml
Resources:
  website:
    type: next.js
    source: ./website
    size: sm
```

`httpPort` is not used. Static pages are served by the platform edge.

## `rootDir` for monorepos

If the Next.js app lives in a subdirectory and the build needs files from the repository root, keep `source` at the root and set `rootDir`:

```yaml
Resources:
  website:
    type: next.js
    source: ./
    rootDir: ./apps/website
    size: sm
```

`rootDir` is relative to the source root. The config file, `yarn install`, the build command and the output folders are all resolved inside it.

## Build process

The runtime always uses yarn. It runs inside `rootDir` when that field is set:

```text
yarn install
yarn build
```

`buildCommand` overrides the build script:

```yaml
buildCommand: yarn build
```

After the build, the runtime looks for one of:

```text
out
dist
build
```

and publishes its contents.

## Build packages

```yaml
packages:
  - libvips-dev
```

The default Node.js build toolchain is available.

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
description: Marketing site
Resources:
  website:
    type: next.js
    source: ./website
    region: HEL
    size: sm
    buildCommand: yarn build
    domains:
      - domainName: www.example.com
```

## Limitations

- **Static pages and client components**, Yes
- **Server components at request time**, No
- **Route handlers and API routes**, No, unless fully static at build time
- **Incremental static regeneration**, No
- **Next.js image optimisation**, No; use `images.unoptimized: true`
- **Server actions**, No

If the app needs a running Node.js server, use the [`nodejs` runtime](/docs/runtimes/nodejs/) with a standalone build, or the [`docker` runtime](/docs/runtimes/docker/).

## Common problems

### Missing static export configuration

Add `output: "export"` to the Next.js config.

### No config file found

The config must exist at the source root, or inside `rootDir` when it is set. Point `source` or `rootDir` at the directory that contains the Next.js app.

### No output directory

Make sure `next build` writes the static export to `out`. Check the `distDir` and `output` settings.

### Build fails on `next/image`

Set:

```javascript
images: {
    unoptimized: true,
}
```

### Dynamic routes fail

Static export requires every dynamic route to be known at build time. Use `generateStaticParams()` or convert the route to a static page.

<QuickCheck
    question="Why can a Next.js page deployment not run an API route at request time?"
    options={["API routes are disabled by the domain", "Next.js left the server at home and hoped nobody would notice", "It publishes a static export with no Node server"]}
    answer={2}
>
The runtime produces a static export. There is no Node.js server at request time, so dynamic route handlers and server-side rendering are not available.
</QuickCheck>

<NextStep
    prevHref="/docs/runtimes/"
    prevTitle="Runtimes overview"
    href="/docs/domains/"
    title="Custom domains and HTTPS"
    description="Attach your own hostname to the static export."
/>
