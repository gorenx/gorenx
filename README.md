<div align="right">
  <strong>English</strong> · <a href="https://github.com/gorenx/gorenx/blob/main/README.zh-CN.md">简体中文</a>
</div>

I build local-first AI systems and desktop software in Go and TypeScript. Most of my work focuses on deterministic local state, durable memory, and end-to-end macOS apps.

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
      Local-first AI creation workstation for Apple silicon Macs, built with Electron, React, Go, and SQLite.
      <ul>
        <li><strong>Go-owned local engine:</strong> SQLite (FTS5/BM25) storage, transactions, revision-conflict guards, and immutable version history managed in Go; model sessions never act as business truth.</li>
        <li><strong>Notes, files, and coding sessions:</strong> Capture text, PDF, DOCX, images, and video, or run a resumable distillation pipeline over local <strong>Claude Code / Codex</strong> sessions into evidence-linked materials.</li>
        <li><strong>Structured co-editing and delivery:</strong> Bidirectional canvas-to-manuscript links, selectable sentence diffs, installable Skills and image generation, multi-platform branches (WeChat Official Account, Zhihu, X), and direct draft-box delivery via a built-in browser.</li>
      </ul>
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

- **[`goren`](https://github.com/gorenx/goren)** (`Go`) · Single-binary AI agent server built with GoAkt actors and SQLite. Append-only session log as source of truth, isolated execution/credentials/tools, native and MCP tools, embedded Web UI, no Node.js runtime.
- **[`meking`](https://github.com/gorenx/meking)** (`Go`) · Local knowledge memory for AI agents. Versioned entities, relations, and claims anchored to source text, memory activation updated from natural recall, multi-mode GraphRAG search, and MCP.

<p align="center">
  <sub><a href="https://vein.angoren.com/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein">github.com/gorenx/vein</a></sub>
</p>
