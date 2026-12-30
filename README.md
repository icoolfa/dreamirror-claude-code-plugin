# Dreamirror for Claude Code

A Claude Code plugin that connects the remote Dreamirror MCP server. It contains:

```text
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
.mcp.json
assets/icon.png
skills/dreamirror-media/SKILL.md
```

## Install

### From GitHub

```powershell
claude plugin marketplace add icoolfa/dreamirror-claude-code-plugin
claude plugin install dreamirror@dreamirror
```

### From a local checkout

At a repository root:

```powershell
claude plugin marketplace add <absolute path to this claude-code directory>
claude plugin install dreamirror@dreamirror
```

Or load it only for one session:

```powershell
claude --plugin-dir <absolute path to this claude-code directory>
```

### Validate

```powershell
claude plugin validate <absolute path to this claude-code directory>
```

## API key

The plugin declares a sensitive `userConfig` field named `dreamirror_api_key`. Claude Code prompts for it when the plugin is enabled and stores it in its secure credential storage.

Create a Dreamirror **site** API key at:

https://dreamirror.tv/#/api-key

Site keys can use all enabled image and video models; no per-model authorization is required.

The plugin sends the key only to:

```text
https://dreamirror.tv/api/mcp
```

The key is not stored in this plugin.

## Manual fallback

If you do not use the plugin, add this server to a project `.mcp.json` (or `~/.claude.json`) with your own environment variable:

```json
{
  "mcpServers": {
    "dreamirror": {
      "type": "http",
      "url": "https://dreamirror.tv/api/mcp",
      "headers": {
        "Authorization": "Bearer ${DREAMIRROR_API_KEY}"
      }
    }
  }
}
```

## Tools

- `dreamirror_list_models`
- `dreamirror_generate_image`
- `dreamirror_generate_video`
- `dreamirror_get_task`
- `dreamirror_cancel_task`
- `dreamirror_get_balance`

Tool calls consume Dreamirror credits. Poll `dreamirror_get_task` until the status is `completed` or `failed`.
