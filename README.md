# Centinel Plugins

Official Agent Plugin for [Centinel](https://centinel.jp). It connects your coding agent to the Centinel MCP server (`https://app.centinel.jp/mcp`) and bundles the Centinel Product Skills. No credentials are included; you sign in with OAuth.

## Claude Code

```bash
claude plugin marketplace add centinel-Inc/centinel-plugins
claude plugin install centinel@centinel
```

Then sign in: run `/mcp` in a session and select `plugin:centinel:centinel`, or run `claude mcp login plugin:centinel:centinel`.

## Codex

```bash
codex plugin marketplace add centinel-Inc/centinel-plugins
codex plugin add centinel@centinel
codex mcp login centinel
```

Then start a new Codex session. You can also install from `/plugins` inside `codex`.

## Updates

This repository is generated from the Centinel platform release. Do not edit files by hand.
