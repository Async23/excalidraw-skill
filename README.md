# Excalidraw Skill

[![License: MIT](https://img.shields.io/github/license/Async23/excalidraw-skill?style=flat-square)](LICENSE)
[![Format: .excalidraw & .excalidraw.md](https://img.shields.io/badge/Format-.excalidraw%20%7C%20.excalidraw.md-5B7F60?style=flat-square)](SKILL.md)

**English** · [简体中文](README_CN.md)

An Agent Skill for generating, editing, and verifying both standard `.excalidraw` files and Obsidian Excalidraw (`.excalidraw.md`) diagrams in a unified workflow. It combines layout planning, measured text-box sizing, visual previewing, post-save readback, and Obsidian plugin render verification with a consistent engineering diagram aesthetic.

## Rendered Examples

Both examples below use the sharp-cornered variant (`roundness: null`, measured text padding, solid triangle arrowheads `endArrowhead: "triangle"`, `fontFamily: 2`, and low-saturation semantic palettes), saved as native editable `.excalidraw` scenes and verified after writeback. See [`references/style.md`](references/style.md) for current defaults (including rounded rectangles, non-elbowed straight/smooth-curved arrows, and light/dark adaptive palettes).

**Event-Driven Order Pipeline Architecture (standard `.excalidraw`)**

![Event-driven order pipeline architecture example](docs/assets/example-architecture.png)

> Scene source: [`docs/assets/example-architecture.excalidraw`](docs/assets/example-architecture.excalidraw)

**Dual-Format Diagramming & Verification Workflow (bilingual CJK/English layout)**

![Dual-format Excalidraw authoring and verification workflow](docs/assets/example-workflow.png)

> Scene source: [`docs/assets/example-workflow.excalidraw`](docs/assets/example-workflow.excalidraw)

## Scope & Dependencies

This repository ships the skill specification and style references (`SKILL.md` + `references/`); it does not bundle a drawing backend or require another Excalidraw skill.

- **Standard `.excalidraw` canvas**: works with an installed Excalidraw MCP server or the `excalidraw-canvas` CLI from [`mcp-excalidraw-server`](https://github.com/yctimlin/mcp_excalidraw).
- **Obsidian `.excalidraw.md` branch**: uses the [Obsidian Excalidraw plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin), paired with the official Obsidian CLI and plugin scripting API when available.

## Installation

Clone this repository locally and point a single `excalidraw-skill` symlink in your agent skills directory to it:

```sh
git clone https://github.com/Async23/excalidraw-skill.git ~/skills/excalidraw-skill
ln -s ~/skills/excalidraw-skill ~/.agents/skills/excalidraw-skill
```

If `~/.agents/skills/excalidraw-skill` already exists, inspect its contents before replacing it rather than overwriting blindly. Restart your coding agent session if it caches skill discovery at startup.

## Usage

Prompt your agent with requests such as *"Draw a standard `.excalidraw` system architecture flow"* or *"Render this state machine into an Obsidian `.excalidraw.md` note"*, or pass an existing file path to revise. The skill selects the matching format workflow automatically; if you request both formats for the same diagram, it saves and verifies each output independently.

Default visual conventions are documented in [`references/style.md`](references/style.md) and serve as baseline defaults whenever an existing diagram's visual language does not already take precedence.

## Attribution & License

Workflow rules and layout defaults are distilled from real diagramming sessions without copying upstream skill prompts or private vault notes. External MCP servers and Obsidian plugins belong to their respective authors.

Released under the [MIT License](LICENSE).
