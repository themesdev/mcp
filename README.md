<p align="center">
  <a href="https://www.themes.dev/ai/?ref=github-mcp"><img src="assets/themesdev-logo-512.png" width="96" height="96" alt="themes.dev"></a>
</p>

<h1 align="center">themes.dev UI for Cursor, Claude Code and any MCP client</h1>

<p align="center">
  Search, preview and install shadcn/ui blocks, components, app screens and page templates from your editor.<br>
  160 free items need no account or key. UI Pro adds 1,800+ more.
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
| `search_items` | Finds items by purpose and look, best match first |
| `list_items` | Lists items by access (free or Pro), kind (`ui`, `block`, `app`, `template`) and category |
| `show_item` | Shows one item: layout, store screenshot and, when you may install it, the code |
| `install_item` | Returns the exact `npx shadcn@latest add @themesdev/<name>` command and the `components.json` entry |

All four tools are read-only. The server never touches your files: your assistant runs the shadcn command in your project, where you can see it.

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
