# Dorca Cloud MCP server

The [Model Context Protocol (MCP)](/docs/glossary/#mcp-model-context-protocol)
server lets AI agents and LLM clients use the Dorca Cloud API. It can deploy a repository, wait for the build,
read logs, and change domains, volumes and variables. It uses the same account and token as the [CLI](/docs/cli/)
and the [JavaScript SDK](/docs/sdks/javascript/).

The server is at `https://api.dorca.dev/mcp`. Add the URL and a token to your MCP client.
There is no package or container to run. The setup for Claude Code MCP, Cursor MCP and VS Code is the same:
the URL plus an access token.

## Install the server

Use `https://api.dorca.dev/mcp` as the URL and Streamable HTTP as the transport. Send the token in the `Authorization`
header. A `Bearer ` prefix also works.

You need a Dorca Cloud account and an access token from your account settings.
The token can do everything your account can, so create a separate one for the assistant.

### Claude Code

```bash
claude mcp add --transport http atagon-cloud https://api.dorca.dev/mcp \
  --scope project \
  --header "Authorization: YOUR_ACCESS_TOKEN"
```

`--scope project` writes the entry to `.mcp.json`. Use `--scope user` to make the server available in every session.
Run `claude mcp list` to check the registration and `/mcp` inside a session to see the tools.

### Cursor

Add the server by hand:

1. Open **Cursor Settings**, then **Tools & MCP**.
2. Click **New MCP Server**.
3. Add this entry and replace the token:

```json
{
  "mcpServers": {
    "atagon-cloud": {
      "type": "http",
      "url": "https://api.dorca.dev/mcp",
      "headers": {
        "Authorization": "YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

Cursor reads `.cursor/mcp.json` in the project and `~/.cursor/mcp.json` for all projects.
Keep tokens out of committed project files.

### VS Code

Run **Chat: Open Customizations → MCP Servers → Add Server**, choose **HTTP**, and enter the URL and `Authorization`
header.

Current VS Code builds read `.mcp.json` at the repository root:

```json
{
  "mcpServers": {
    "atagon-cloud": {
      "type": "http",
      "url": "https://api.dorca.dev/mcp",
      "headers": {
        "Authorization": "YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

Older builds use `.vscode/mcp.json` with a `servers` block instead of `mcpServers`.

### Windsurf

Open the Cascade panel menu and choose **Open MCP config file**, then add:

```json
{
  "mcpServers": {
    "atagon-cloud": {
      "serverUrl": "https://api.dorca.dev/mcp",
      "headers": {
        "Authorization": "YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

Save the file and reload Windsurf. To keep the token out of the file, use `"Authorization": "${env:ATAGON_CLOUD_TOKEN}"`
and export `ATAGON_CLOUD_TOKEN` first.

### Claude Desktop

Claude Desktop needs the `mcp-remote` bridge for remote HTTP servers. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "atagon-cloud": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.dorca.dev/mcp",
        "--header",
        "Authorization: ${ATAGON_CLOUD_TOKEN}"
      ],
      "env": {
        "ATAGON_CLOUD_TOKEN": "YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

The file is at `~/Library/Application Support/Claude/claude_desktop_config.json`
on macOS and `%APPDATA%\Claude\claude_desktop_config.json` on Windows.
Quit Claude Desktop completely and reopen it after saving.

### Other clients

Any client that supports remote HTTP servers can use:

```json
{
  "mcpServers": {
    "atagon-cloud": {
      "type": "http",
      "url": "https://api.dorca.dev/mcp",
      "headers": {
        "Authorization": "YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

For a client that only supports stdio, use the `mcp-remote` command from the Claude Desktop section.

## Check the connection

Run this before changing client settings. It lists the tools and does not modify anything:

```bash
curl -sS https://api.dorca.dev/mcp \
  -H "Authorization: YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A response with `result.tools` means the token and URL are correct. A `403` is an authentication problem. A `404`
usually means the path is wrong.

Then ask the client:

```text
List my Dorca Cloud elements and show which ones are stopped.
```

The assistant should call `list` and return your apps and pages.

## Available tools

| Tool                    | What it does                                      |
|-------------------------|---------------------------------------------------|
| `deploy`                | Start a deployment and return a job id.           |
| `deployStatus`          | Get the state and result of a deployment job.     |
| `list`                  | List every app, page and database in the tenant.  |
| `find`                  | Find an element by its exact name.                |
| `elementInfo`           | Get an element's configuration and status.        |
| `elementRemove`         | Remove an element.                                |
| `elementAction`         | Start, stop or restart an app.                    |
| `elementGetLogs`        | Read an element's logs.                           |
| `getDomainTarget`       | Get the DNS target for a custom domain.           |
| `elementAddDomain`      | Attach a custom domain to an element.             |
| `elementRemoveDomain`   | Detach a custom domain.                           |
| `elementListDomains`    | List an element's domains.                        |
| `elementAddMount`       | Attach a volume mount to an app.                  |
| `elementRemoveMount`    | Detach a volume mount.                            |
| `elementListMounts`     | List an app's volume mounts.                      |
| `elementAddVariable`    | Add or update an environment variable.            |
| `elementRemoveVariable` | Delete an environment variable.                   |
| `elementListVariables`  | List an element's environment variables.          |
| `deploymentLogsGet`     | Read a deployment's build log.                    |
| `deploymentLogMessage`  | Append a message to a deployment log.             |
| `sourceGetUploadURL`    | Get a pre-signed upload URL for a source archive. |
| `info`                  | Get the External API version.                     |
| `profile`               | Get the current tenant and user.                  |

The server also exposes `atagon://docs/how-it-works.md` and `atagon://docs/template.md` as MCP resources.

## Deploy from an assistant

`deploy` starts a job and returns a `jobId`. Call `deployStatus` until the job is `done` or `failed`.
The tool takes one `options` object with the same fields as a resource in `template.yaml`. `deploymentId`, `name`
, `source` and `type` are required:

```json
{
  "name": "deploy",
  "arguments": {
    "options": {
      "deploymentId": "my-app-2026-11-27",
      "name": "my-app",
      "source": "https://github.com/your-org/your-repo",
      "type": "nodejs:20",
      "httpPort": 3000
    }
  }
}
```

`source` can be a Git repository URL, `registry://nginx:alpine` for `app:dockerImage`, or an `upload://...` key.

The MCP server cannot read your local filesystem, so `source: "./"` will not upload anything. For local files,
use `cloud deploy` or the SDK.

A typical deployment is `find` or `list`, then `deploy`, then `deployStatus` until the job finishes.

## Troubleshooting

### The client shows no tools

- Check that the URL ends in `/mcp`.
- Use the HTTP or Streamable HTTP transport, not SSE.
- Run the `curl` request from [Check the connection](#check-the-connection) with the same token.
- Restart the client after editing its MCP configuration.

### `403` or "The API token is invalid"

- Use the access token from your account settings, not your password or a Git token.
- Dorca Cloud tokens contain `::`.
- If you use a `Bearer ` prefix, keep the space after `Bearer`.

### Claude Desktop does not start the server

Confirm Node.js 18 or newer is installed and `npx --version` works. If the server still does not appear on Windows,
use the full path to `npx.cmd`.

<NextStep
prevHref="/docs/sdks/javascript/api-reference/"
prevTitle="JavaScript API reference"
href="/docs/template/"
title="template.yaml reference"
description="Every field you can pass to a deployment, including the options used by the MCP deploy tool."
/>
