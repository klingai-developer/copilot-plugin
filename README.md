# Kling AI Plugins for GitHub Copilot

Official Streamable HTTP MCP configuration and workflow skills for connecting GitHub Copilot CLI and VS Code Copilot Chat to Kling AI's hosted Remote MCP endpoints (Global and China Mainland).

## Plugins

| Plugin | Region | Endpoint | Auth |
| --- | --- | --- | --- |
| `kling-ai` (`plugins/kling-ai`) | Global (`kling.ai`) | `https://kling.ai/mcp/plugin` | OAuth 2.1 DCR + S256 PKCE |
| `kling-ai-cn` (`plugins/kling-ai-cn`) | China Mainland (`klingai.com`) | `https://klingai.com/mcp/plugin` | OAuth 2.1 DCR + S256 PKCE |

## Installation

### GitHub Copilot CLI

```bash
copilot plugin marketplace add klingai-developer/copilot-plugin
copilot plugin install kling-ai@copilot-plugin
# Or for China Mainland accounts (klingai.com):
copilot plugin install kling-ai-cn@copilot-plugin
```

### VS Code

Run **Chat: Install Plugin from Source** and provide `https://github.com/klingai-developer/copilot-plugin`.

## Authentication & Usage Notes

- Regions are isolated: `kling.ai` accounts use `https://kling.ai/mcp/plugin`; `klingai.com` accounts use `https://klingai.com/mcp/plugin`. Credits, assets, and tasks do not carry across regions.
- On first tool call, complete browser OAuth sign-in against the corresponding authorization server (`https://kling.ai/auth` or `https://klingai.com/auth`).
- Always inspect live `who_am_i` and `query_membership_and_credits` responses before submitting paid generation tasks, as model availability (such as `kling-video-v4_5_preview` and `kling-audio-v1_0` rollout) and tier caps depend on the authenticated account.

## Reference Upstream

- Global plugin specification: https://github.com/klingai-tech/claude-plugin
- China plugin specification: https://github.com/klingai-tech/claude-plugin-cn
- Official MCP setup guide: https://kling.ai/app/mcp/guide
