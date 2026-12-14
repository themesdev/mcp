<p align="center">
  <a href="https://www.themes.dev/ai/?ref=github-mcp"><img src="assets/themesdev-logo-512.png" width="96" height="96" alt="themes.dev"></a>
</p>

<h1 align="center">themes.dev UI for Cursor, Claude Code and any MCP client</h1>

<p align="center">
  Search, preview and install React/shadcn (4 primitive bases: Base UI, Radix UI, React Aria, vercel-labs/ui) and Rust / MiniJinja SSR blocks, components, app screens and page templates from your editor.<br>
  189 free items (plus the free <code>section-shell</code> layout primitive) need no account or key. UI Pro adds 2,738+ items — including 2,260+ verified Rust / MiniJinja SSR templates with Tailwind v4 <code>@container/tdb</code> container queries.
</p>

<p align="center">
  <a href="https://cursor.directory/plugins/themesdev-ui">Cursor Directory</a> ·
  <a href="https://www.themes.dev/ai/?ref=github-mcp">Setup guide</a> ·
  <a href="https://www.themes.dev/ui/?ref=github-mcp">Browse the free library</a> ·
  <a href="https://github.com/themesdev/ui">Free blocks repo</a>
</p>

<p align="center">
  <a href="https://github.com/themesdev/mcp/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/themesdev/mcp?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-black?style=flat-square"></a>
  <img alt="No key needed" src="https://img.shields.io/badge/key-not%20needed-black?style=flat-square">
</p>

<p align="center"><b>Install in one line (Claude Code):</b> <code>claude mcp add --transport http themesdev https://www.themes.dev/mcp</code></p>

<p align="center">If this makes your editor better at UI, a star on this repo helps others find it.</p>

---

This repo is the Cursor plugin for the themes.dev MCP server: the server config, a Cursor rule and an agent skill. The server runs at `https://www.themes.dev/mcp` (streamable HTTP). There is nothing to install or run locally.

## What it does

Ask for a section in plain words ("a pricing table with three plans", "a testimonials wall", "a CRM contacts screen") and your assistant can:

| Tool | What it does |
| --- | --- |
| `search_items` | Finds items by purpose and look, best match first (optional `target: "minijinja"` filter) |
| `list_items` | Lists items by `access` (`open` or `pro`), `kind` (`ui`, `block`, `app`, `template`, `skill`, `layout`), `category`, `target: "minijinja"`, or `containerQueries: true` |
| `show_item` | Shows one item: layout, store screenshot and, when you may install it, the files and code for any target (`base`, `radix`, `aria`, `ui-sdk`, or `minijinja`) |
| `install_item` | Returns the exact install command — `npx shadcn@latest add` / `npx @themesdev/cli add` and `components.json` for React, or `npx @themesdev/cli add <name> --target minijinja` (plus `section-shell` setup) for Rust / MiniJinja SSR |

All four tools are read-only. The server never touches your files: your assistant runs `npx @themesdev/cli` or `npx shadcn@latest` in your project, where you can see it.

## Targets & features

- **4 React primitive bases** (`base` Base UI, `radix` Radix UI, `aria` React Aria, `ui-sdk` vercel-labs/ui) — plus Astro and plain HTML.
- **Rust / MiniJinja SSR (`--target minijinja`)** — server-rendered MiniJinja macros with token-only CSS (zero JS by default, optional CSP-safe progressive enhancement where needed), installed into Cargo projects without `package.json` or `components.json` via `npx @themesdev/cli`.
- **Container queries (`@container/tdb`)** — blocks query their own container width (`layoutContract: 2`, `@scope ([data-tdb="<id>"])`), adapting cleanly inside sidebars, split columns, or full-bleed bands.
- **`section-shell` layout primitive** — free, zero-JS layout wrapper (`section-shell.css`, `td-base.css`, `token-bridge.css`, `_shared/section.html`, `_shared/fmt.html`, `_shared/icons.html`) controlling width (`contained`, `narrow`, `wide`, `full`, `bleed-*`), vertical rhythm, surface bands (`plain`, `tinted`, `contrast`, `brand`), inset, patterns (`none`, `dots`, `glow`), dividers, and split layouts.
- **`@themesdev/cli`** — first-class CLI with SHA-256 lockfile tracking (`.themesdev.json`), `diff`, safe `update` with conflict protection, and `--target minijinja` support (`--templates`, `--css`, `--js`, `--shared-prefix`, `--no-token-bridge`, `--demo`).

## Install

### Cursor

Install from [Cursor Directory](https://cursor.directory/plugins/themesdev-ui), or add the server to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for every project):

```json
{
  "mcpServers": {
    "themesdev": {
      "url": "https://www.themes.dev/mcp"
    }
  }
}
```

Then turn it on under **Settings › MCP**.

### Claude Code

```bash
claude mcp add --transport http themesdev https://www.themes.dev/mcp
```

### VS Code, Windsurf and other clients

Any client that speaks MCP over HTTP works. Point it at `https://www.themes.dev/mcp`.

## UI Pro

Free items work without a key. For UI Pro items, add your key from [your account page](https://www.themes.dev/account/?ref=github-mcp) as a header:

```json
{
  "mcpServers": {
    "themesdev": {
      "url": "https://www.themes.dev/mcp",
      "headers": { "Authorization": "Bearer ${env:THEMESDEV_TOKEN}" }
    }
  }
}
```

```bash
claude mcp add --transport http themesdev https://www.themes.dev/mcp --header "Authorization: Bearer $THEMESDEV_TOKEN"
```

See [pricing](https://www.themes.dev/pricing/?ref=github-mcp) for what UI Pro includes.

## What's in this repo

| Path | What it is |
| --- | --- |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `mcp.json` | The MCP server config |
| `rules/themesdev-ui.mdc` | Cursor rule: when and how to use the tools |
| `skills/themesdev-ui/SKILL.md` | Agent skill with the same workflow, for Cursor and Claude Code |
| `assets/` | Logo files |

## License

MIT for the files in this repo. Free items in the themes.dev library are MIT. UI Pro items are licensed per the [themes.dev licence](https://www.themes.dev/licenses/?ref=github-mcp).
