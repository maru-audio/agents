# Maru agent plugins

Maru's agent plugins: the Maru MCP server and skills for presets, creating, publishing, hardware and plug-in UI.

Add this repository as a plugin marketplace once, then install the plugins you want. `maru` brings the Maru MCP server and sign-in; every other plugin adds skills for one kind of work and uses that server.

| Plugin | Name | For | Skills |
| --- | --- | --- | --- |
| `maru` | Maru | Everyone: install this first | `maru-agent`, `debug-toolchain` |
| `maru-presets` | Maru Presets | Musicians and sound designers using Maru modules | `make-presets` |
| `maru-create` | Maru Create | Developers and makers building modules | `create-module`, `new-synth`, `find-module`, `add-parameter`, `verify-module`, `check-build` |
| `maru-publish` | Maru Publish | Plug-in developers releasing their work | `list-plugin`, `list-on-marketplace` |
| `maru-hardware` | Maru Hardware | Hardware makers and firmware developers | `build-for-hardware` |
| `maru-plugin-ui` | Maru Plug-in UI | Anyone designing a plug-in interface | `plugin-accessibility` |

## Install

**Claude Code**

```sh
claude plugin marketplace add maru-audio/agents
claude plugin install maru@maru
claude plugin install maru-presets@maru
claude plugin install maru-create@maru
claude plugin install maru-publish@maru
claude plugin install maru-hardware@maru
claude plugin install maru-plugin-ui@maru
```

Installing a group also installs `maru`. Then run `/mcp`, choose the Maru server and **Authenticate**.

**Claude Desktop and claude.ai**

In the plugin settings choose **Add marketplace**, enter `maru-audio/agents` and **Sync**, then install the plugins you want.

**Codex**

```sh
codex plugin marketplace add maru-audio/agents
codex plugin add maru@maru
codex plugin add maru-presets@maru
codex plugin add maru-create@maru
codex plugin add maru-publish@maru
codex plugin add maru-hardware@maru
codex plugin add maru-plugin-ui@maru
```

Codex does not install dependencies, so add `maru` with any group.

## About this repository

Everything here is generated from the Maru workspace (`packages/agent-plugin`); change it there, not here. Documentation: https://maru.audio/docs/skills
