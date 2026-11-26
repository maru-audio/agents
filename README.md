# Maru agent plugins

Maru's agent plugins: the Maru plugin brings the Maru MCP servers and every Maru skill.

| Plugin | Name | For | Skills |
| --- | --- | --- | --- |
| `maru` | Maru | Players making presets, builders making and publishing plug-ins, hardware makers | `maru-agent`, `make-presets`, `create-module`, `new-synth`, `find-module`, `add-parameter`, `verify-module`, `check-build`, `list-plugin`, `list-on-marketplace`, `build-for-hardware`, `plugin-accessibility`, `debug-toolchain` |

## Install

**Claude Code**

```sh
claude plugin marketplace add maru-audio/agents
claude plugin install maru@maru
```

Then run `/mcp`, choose the Maru server and **Authenticate**.

**Claude Desktop and claude.ai**

In the plugin settings choose **Add marketplace**, enter `maru-audio/agents` and **Sync**, then add the plugin.

**Codex**

```sh
codex plugin marketplace add maru-audio/agents
codex plugin add maru@maru
```

Then run `codex mcp login maru`.

## About this repository

Everything here is generated from the Maru workspace (`packages/agent-plugin`); change it there, not here. Documentation: https://maru.audio/docs/skills
