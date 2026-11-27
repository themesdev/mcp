---
name: themesdev-ui
description: Find, preview and install shadcn/ui blocks, components, app screens and page templates from themes.dev through its MCP server. Use when the user wants a hero, pricing table, testimonials, FAQ, footer, sign-in form, dashboard or a whole landing page in a React (shadcn), Astro or plain-HTML project.
---

# themes.dev UI

The `themesdev` MCP server (https://www.themes.dev/mcp) has four read-only tools:

| Tool | What it does |
| --- | --- |
| `search_items` | Finds items by purpose and look, best match first ("pricing table", "founder about") |
| `list_items` | Lists items by `access` (`open` or `pro`), `kind` (`ui`, `block`, `app`, `template`) and `category` |
| `show_item` | One item: layout, thumbnail and, when the caller may install it, its files and code |
| `install_item` | The `npx shadcn@latest add @themesdev/<name>` command and the `components.json` entry |

## Workflow

1. Ask what the section is for if it is unclear, then `search_items`.
2. `show_item` on the two or three best matches and compare the thumbnails.
3. `install_item`, then run the returned command in the project root.
4. Rewrite the demo copy and swap the photos for the user's own.

Free items need no key. UI Pro items need `Authorization: Bearer <key>` on the server connection; keys live on https://www.themes.dev/account/.
