# Component Usage Guide

## Discover Available Components

Call `list-all-documentation` to get the full index. Each entry is a component ID you can pass to `get-documentation`.

Scan the list to find a component matching what you need. Component IDs follow the pattern `<category>-<component-name>--docs`.

## Fetch Component Documentation

```
get-documentation("<component-id>")
```

Example:

```
get-documentation("button-button--docs")
```

The returned page includes:
- Component description
- Props table with types and defaults
- Code examples showing usage

## Read and Apply Props

Read the props table carefully:

- Use only documented props — do not invent prop names
- Pay attention to required vs optional props
- Check prop types (string, boolean, enum, function, etc.)
- Look at the code examples to understand how the component is typically composed

## Rules

**Don't guess props.** If you are unsure what props a component accepts, fetch its docs. Guessing leads to runtime errors or silently broken UI.

**Don't write custom styled-components for something the styleguide provides.** Before building a custom button, input, modal, tooltip, or similar element, always check `list-all-documentation` first.

**Always read `about-introduction--docs` before the first import.** The import paths in the Naviga component library are specific to its build — do not assume standard npm import paths.

## Example Workflow

1. User asks for a "search input with a clear button"
2. Call `list-all-documentation` — find `input-textfield--docs` and `input-searchfield--docs`
3. Call `get-documentation("about-introduction--docs")` — note the import path
4. Call `get-documentation("input-searchfield--docs")` — read props, find `onClear` prop
5. Write JSX using documented props and the correct import path
