# Vidopix Claude Code Marketplace

The official Claude Code marketplace for Vidopix integrations.

## Install

In Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add vidopix/claude-marketplace
/plugin install vidopix-mcp@vidopix-marketplace
```

Run `/reload-plugins` if Claude Code asks you to reload. The Vidopix MCP
server connects automatically. On its first use, Claude Code opens the
Vidopix OAuth sign-in and consent flow.

## Development

Validate the marketplace before publishing changes:

```sh
claude plugin validate .
```

After changing a plugin release, increment the matching `version` values in
both `.claude-plugin/marketplace.json` and
`plugins/vidopix-mcp/.claude-plugin/plugin.json`.
