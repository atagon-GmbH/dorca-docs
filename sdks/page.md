# Dorca Cloud SDKs

The Dorca Cloud JavaScript SDK gives you the same deployment and element management API that powers the `cloud` CLI, from your own Node.js code. It is Node.js-only.

## Before you begin

- A Dorca Cloud account and an API token.
- Node.js 18 or newer.
- A project directory you can upload.

## Choose your interface

- **Deploy interactively from a terminal**, [CLI](/docs/cli/)
- **Deploy from CI or a release script**, SDK
- **Deploy from an AI assistant**, [MCP server](/docs/mcp/)
- **Manage domains, volumes or variables after a deploy**, SDK
- **Stream logs into another system**, SDK
- **Inspect a failed deploy quickly**, CLI (`cloud logs`, `cloud info`)

## Quick start

```bash
npm install dorca-js-sdk
```

```javascript
import Cloud from "dorca-js-sdk";

const cloud = Cloud("YOUR_ACCESS_TOKEN");
const result = await cloud.deploy({
    name: "my-app",
    type: "nodejs:20",
    source: "./",
    startFile: "index.js",
    httpPort: 3000,
});

console.log(result.success, result.url);
```

<NextStep
    prevHref="/docs/cli/"
    prevTitle="CLI reference"
    href="/docs/sdks/javascript/"
    title="JavaScript SDK guide"
    description="Install the SDK and deploy your first app."
/>
