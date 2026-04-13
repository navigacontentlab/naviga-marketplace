# Naviga Marketplace

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A public collection of Claude Code skills for building with Naviga products.

Skills are plain markdown — no plugin wrapping required. Install them directly into any project.

---

## What's Here

| Skill | Description |
|-------|-------------|
| [naviga-styleguide](./skills/naviga-styleguide/) | Use the Naviga GUI component library via the Storybook MCP |

---

## How to Install a Skill

Copy the skill folder into your project's `.claude/skills/` directory:

```
your-project/
└── .claude/
    └── skills/
        └── naviga-styleguide/
            ├── SKILL.md
            └── references/
```

Claude Code automatically picks up skills placed in `.claude/skills/`.

Some skills require an MCP server. Check the skill's `SKILL.md` for the `compatibility` field — it will tell you what is needed. The `.mcp.json` at the root of this repo contains the MCP configuration for all included skills; copy the relevant server entry into your project's `.mcp.json`.

---

## MCP Configuration

The `.mcp.json` at the repo root configures all MCP servers used by skills in this marketplace. When installing a skill, copy the corresponding server block into your project's `.mcp.json`.

---

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) — © 2026 Naviga AB.
You are free to use, share, and adapt this material for any purpose, provided you give appropriate credit to Naviga AB.
