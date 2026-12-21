<div align="right">
  <strong>English</strong> · <a href="https://github.com/gorenx/gorenx/blob/main/README.zh-CN.md">简体中文</a>
</div>

I build composable AI systems and desktop software in Go and TypeScript. My work centers on explicit state ownership, pluggable storage, model, and tool adapters, and services that run standalone or deploy as backends.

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
      AI creation workstation for Apple silicon Macs, built with Electron, React, Go, and SQLite.
      <ul>
        <li><strong>Go domain service:</strong> Go owns business rules, transactions, revision-conflict guards, and immutable version history behind replaceable adapters; agent runtimes and model sessions never act as business truth. Data defaults to on-device SQLite (FTS5/BM25) and works without an account.</li>
        <li><strong>Multi-source materials and session distillation:</strong> Notes, PDF, DOCX, images, and video, plus a resumable distillation pipeline that turns <strong>Claude Code / Codex</strong> sessions into evidence-linked materials with checkpoints and recovery.</li>
        <li><strong>Multi-engine co-editing and delivery:</strong> Model APIs and local coding agents, installable Skills, image generation, bidirectional canvas-to-manuscript links, sentence-level diffs, multi-platform branches (WeChat Official Account, Zhihu, X), and draft-box delivery via a built-in browser.</li>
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

- **[`goren`](https://github.com/gorenx/goren)** (`Go`) · Extensible AI agent server built on GoAkt actors. Agent, Session, Tools, and LLM are separate owners; capabilities are composed through typed configuration and storage adapters behind capability-owned contracts. Append-only session log, streaming, cancellation, structured questions and approvals, native and MCP tools (stdio and Streamable HTTP), and an embedded Web UI in a single binary.
- **[`meking`](https://github.com/gorenx/meking)** (`Go`) · Knowledge memory service for AI agents. Versioned entities, relations, and claims anchored to source evidence; FSRS-based memory activation from natural recall with replayable observation history; Root and Child Zones for user and session isolation; Basic, Local, Global, and DRIFT GraphRAG search; MCP and Web UI, with a document-analysis sidecar for PDF, DOCX, PPTX, XLSX, and HTML.

<p align="center">
  <sub><a href="https://vein.angoren.com/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein">github.com/gorenx/vein</a></sub>
</p>
