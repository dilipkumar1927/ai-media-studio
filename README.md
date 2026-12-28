# AI Media Studio

An Antigravity plugin that bundles three remote Streamable HTTP MCP servers for end-to-end media production:

| Server ID | Service | Endpoint | Auth |
| --- | --- | --- | --- |
| `jsoncut` | **JsonCut** | `https://mcp.jsoncut.com/mcp` | OAuth (automatic DCR) or `X-API-Key` header |
| `fal` | **fal.ai** | `https://mcp.fal.ai/mcp-relay` | OAuth |
| `elevenlabs` | **ElevenLabs** | `https://api.elevenlabs.io/v1/mcp` | OAuth (CIMD) |

At runtime, Antigravity namespaces these servers as:
- `ai-media-studio_jsoncut`
- `ai-media-studio_fal`
- `ai-media-studio_elevenlabs`

## Installation

### Antigravity CLI

Install directly from GitHub:

```bash
agy plugin install https://github.com/dilipkumar1927/ai-media-studio
```

Or validate and install from a local clone:

```bash
agy plugin validate --strict ./ai-media-studio
agy plugin install ./ai-media-studio
agy plugin list
```

### Manual installation

Copy the `ai-media-studio/` directory into either:
- **Global (all workspaces):** `~/.gemini/config/plugins/ai-media-studio/`
- **Workspace-only:** `<workspace>/.agents/plugins/ai-media-studio/`

## Authentication

All three servers are configured for automatic OAuth 2.0 with PKCE (no API keys stored in the repository). After installing:

- **Antigravity App:** Open **Plugins > Installed > MCP Servers** (in the Software Engineering layout) and click **Authenticate** next to each server.
- **Antigravity CLI:** Run `/mcp`, select each server marked `[Auth Needed]`, and choose **Authenticate**.

### Notes

- **JsonCut API key alternative:** For unattended automation or clients without OAuth, replace the `jsoncut` entry in `mcp_config.json` with a header variable:
  ```json
  "jsoncut": {
    "serverUrl": "https://mcp.jsoncut.com/mcp",
    "timeoutSeconds": 600,
    "headers": {
      "X-API-Key": "${JSONCUT_API_KEY}"
    },
    "variables": [
      {
        "name": "JSONCUT_API_KEY",
        "title": "JsonCut API Key",
        "description": "API key with scopes for projects, templates, media, renders, and resource discovery."
      }
    ]
  }
  ```
- **Long-running renders/generations:** All three servers are configured with `"timeoutSeconds": 600` (10 minutes) instead of the default 300s connect / 180s per-tool-call limits.
- **ElevenLabs on Remote Agents:** ElevenLabs documents OAuth via Client ID Metadata Documents (CIMD), which is supported on local surfaces (Antigravity App, CLI, and IDE) and is not used by Remote Agents.
- **JsonCut plan requirement:** Connecting JsonCut via OAuth requires an active paid JsonCut plan.
