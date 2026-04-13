---
name: naviga-styleguide
description: "Use when building UI with Naviga components, finding a GUI component, picking the right component, checking component props, or when the user mentions 'styleguide', 'GUI component', 'Naviga components', 'use styleguide', or 'which component should I use'."
compatibility: Requires the StyleGuide MCP connected to the Naviga Storybook instance. See references/getting-started.md for setup.
metadata:
  author: Fredrik Gustafsson
  version: 1.0.0
---

# Naviga StyleGuide — Component Library

Use this skill when building UI with Naviga components. It teaches you how to discover, look up, and apply components from the Naviga GUI component library via its Storybook MCP.

---

## When to Use

- You are building or editing UI inside a Naviga Dashboard plugin
- The user asks which component to use for a given UI pattern
- You need accurate props for a Naviga component before writing JSX
- You want to verify a component exists before writing custom styled markup

---

## Workflow

### 1. Connect the MCP

The StyleGuide MCP must be active. It is configured in `.mcp.json` at the repo root. See `references/getting-started.md` to verify the connection.

### 2. List available components

Call `list-all-documentation` to get the full index of component IDs. Browse this list to find the right component.

### 3. Read the introduction first

Before using any component, always fetch:

```
get-documentation("about-introduction--docs")
```

This page documents the correct import pattern. Imports differ from standard npm packages — **do not guess them**.

### 4. Fetch the component docs

```
get-documentation("<component-id>")
```

Read the props table and usage examples carefully. Apply exactly what the docs say.

---

## Critical Rules

- **Always read `about-introduction--docs` first** — import paths are non-obvious and this page is the source of truth
- **Never guess props** — fetch the component docs and use only documented props
- **Never write custom styled-components for something the styleguide provides** — always check `list-all-documentation` first
- **Component IDs are case-sensitive** — copy them exactly from `list-all-documentation` output

---

## Reference Files

- [Getting Started](./references/getting-started.md) — MCP setup, verifying the connection, reading the introduction
- [Component Usage](./references/component-usage.md) — Discovering components, fetching docs, applying props
