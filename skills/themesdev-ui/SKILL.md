---
name: themesdev-ui
description: Find, preview and install themes.dev UI blocks, components, app screens, page templates and section-shell through its MCP server. Supports React/shadcn across 4 primitive bases (Base UI, Radix UI, React Aria, vercel-labs/ui), Astro, plain HTML, and Rust / MiniJinja SSR with @container/tdb container queries.
---

# themes.dev UI

The `themesdev` MCP server (https://www.themes.dev/mcp) has four read-only tools covering 189 free items (plus the free `section-shell` layout primitive) and 2,738+ UI Pro items across React (4 primitive bases) and Rust / MiniJinja SSR:

| Tool | What it does |
| --- | --- |
| `search_items` | Finds items by purpose and look, best match first ("pricing table", "founder about", "comparison hero"). Optional `target: "minijinja"` filter. |
| `list_items` | Lists items by `access` (`open` or `pro`), `kind` (`ui`, `block`, `app`, `template`, `skill`, `layout`), `category`, `target: "minijinja"`, or `containerQueries: true`. |
| `show_item` | One item: layout, thumbnail and, when the caller may install it, its files and code for `base`: `"base"` (Base UI), `"radix"`, `"aria"`, `"ui-sdk"`, or `"minijinja"` (Rust / MiniJinja SSR). |
| `install_item` | Returns the exact install command (`npx shadcn@latest add` / `npx @themesdev/cli add` + `components.json` for React; `npx @themesdev/cli init/add --target minijinja` + `section-shell` for Rust). |

## Workflow

1. Ask what the section is for if it is unclear, and check whether the project uses React (`base` / `radix` / `aria` / `ui-sdk`), Astro/HTML, or Rust/MiniJinja (`Cargo.toml`).
2. Read the design skill first (`show_item` on `skill-ui-pro`, `skill-ui`, or `skill-<theme>`), then call `search_items` (with `target: "minijinja"` for Rust projects).
3. Call `show_item` on the two or three best matches (with the matching `base`) and compare the thumbnails.
4. Call `install_item`, then run the returned command in the project root (`npx @themesdev/cli` supports SHA-256 lockfile tracking in `.themesdev.json`, `diff`, safe `update`, all 4 React bases, and `--target minijinja`).
5. Rewrite the demo copy and swap the photos for the user's own.

## Rust / MiniJinja SSR & `section-shell`

- `npx @themesdev/cli init --target minijinja --templates templates/blocks --css static/css` (optional `--js`, `--shared-prefix blocks/_shared`, `--no-token-bridge`, `--demo`). Works in Cargo-only repos without `package.json` or `components.json`.
- `npx @themesdev/cli add <id> --target minijinja` automatically installs the free `section-shell` layout primitive (`section-shell.css`, `td-base.css`, `token-bridge.css`, `_shared/section.html`, `_shared/fmt.html`, `_shared/icons.html`).
- CSS load order: `token-bridge.css` → `td-base.css` → `section-shell.css` → block CSS (plus any optional `<id>.js` with `defer`).
- Section shell patterns are strictly `none`, `dots`, or `glow`. Blocks render inside `<div data-tdb="<id>">` (`@container/tdb`, `layoutContract: 2`) and respond to their container width rather than the viewport.

Free items (including `section-shell`) need no key. UI Pro items need `Authorization: Bearer <key>` on the server connection and `THEMESDEV_TOKEN` for the CLI; keys live on https://www.themes.dev/account/.
