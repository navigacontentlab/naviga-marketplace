# Getting Started with the Naviga StyleGuide MCP

## Configure the MCP

Add `.mcp.json` to your project root (already present in `naviga-marketplace`):

```json
{
  "mcpServers": {
    "styleguide": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://sdps3zgufg.eu-central-1.awsapprunner.com/mcp"
      ]
    }
  }
}
```

Restart Claude Code after adding or changing `.mcp.json`.

## Verify the Connection

Call `list-all-documentation` — it should return a list of component and documentation IDs. If it returns an error or an empty list, the MCP is not connected.

Example output (truncated):

```
about-introduction--docs
button-button--docs
input-textfield--docs
...
```

## Read the Introduction

Always fetch this page before using any component:

```
get-documentation("about-introduction--docs")
```

It explains how components are exported and what the correct import path looks like. The import pattern is specific to the Naviga component build and differs from standard npm imports — reading this page is mandatory before writing any import statements.
