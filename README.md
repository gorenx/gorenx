<div align="right">
  <strong>English</strong> · <a href="https://github.com/gorenx/gorenx/blob/main/README.zh-CN.md">简体中文</a>
</div>

I build local-first AI software in Go and TypeScript. Right now most of my time goes into **Vein**, a macOS workspace for notes and publishing, alongside two Go projects on agent runtimes and local memory.

## Vein

<table>
  <tr>
    <td width="64" valign="top" align="center">
      <a href="https://vein.angoren.com/">
        <img src="assets/vein-icon.png" alt="Vein icon" width="52" height="52" />
      </a>
    </td>
    <td valign="top">
      <strong><a href="https://vein.angoren.com/">vein.</a></strong> · Write from life. Leave a mark.<br /><br />
      A local-first desktop app for Apple silicon Macs. Save notes, photos, and documents, or pull material from local <strong>Claude Code / Codex</strong> sessions. Map paragraphs back to sources on a canvas, review AI edits as sentence-level diffs with version history, and branch drafts for WeChat Official Account, Zhihu, X, or Markdown. Everything stays in local SQLite.
      <br /><br />
      <a href="https://vein.angoren.com/">Website</a> ·
      <a href="https://vein.angoren.com/product/">Product</a> ·
      <a href="https://vein.angoren.com/film/">30s Film</a> ·
      <a href="https://github.com/gorenx/vein">Releases &amp; Issues</a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://vein.angoren.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/en/hero-desk-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="assets/en/hero-desk-light.webp" />
      <img src="assets/en/hero-desk-light.webp" alt="Vein Writing Desk on macOS" width="100%" />
    </picture>
  </a>
</p>

## Open Source

- **[`goren`](https://github.com/gorenx/goren)** (`Go`) · Single-binary AI agent server built with GoAkt and SQLite. Append-only session log, native and MCP tools, embedded Web UI, no Node.js runtime.
- **[`meking`](https://github.com/gorenx/meking)** (`Go`) · Local knowledge memory for AI agents. Versioned entities, relations, and claims linked to source text, recall-driven activation, GraphRAG search, and MCP.

<p align="center">
  <sub><a href="https://vein.angoren.com/">vein.angoren.com</a></sub>
</p>
