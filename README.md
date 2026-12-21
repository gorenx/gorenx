<div align="right">
  <strong>English</strong> · <a href="https://github.com/gorenx/gorenx/blob/main/README.zh-CN.md">简体中文</a>
</div>

### AI made generating words cheap — and made real, verifiable experience scarce.

I design and build local-first AI software and the Go systems underneath it: explicit state ownership, durable local memory, and calm tools that turn everyday work and lived experience into lasting public value.

---

### Vein · Flagship Product

<table>
  <tr>
    <td width="64" valign="top" align="center">
      <a href="https://vein.angoren.com/">
        <img src="assets/vein-icon.png" alt="Vein icon" width="52" height="52" />
      </a>
    </td>
    <td valign="top">
      <strong><a href="https://vein.angoren.com/">vein.</a></strong> — <em>Write from life. Leave a mark.</em><br /><br />
      Meaningful essays and technical columns rarely start from a blank page — they grow from a passing observation, a screenshot, or a real system problem you just debugged. <strong>Vein</strong> is a local-first AI workspace for Apple silicon Macs bridging effortless daily capture with a serious publishing workstation: save notes and photos or distill first-hand materials from local <strong>Claude Code / Codex</strong> sessions, thread sources on a visual canvas, review AI proposals line by line with immutable version history, and branch multi-platform editions (WeChat Official Account, Zhihu, X) or clean Markdown — all kept on your Mac.
      <br /><br />
      <a href="https://vein.angoren.com/">Website</a> ·
      <a href="https://vein.angoren.com/product/">Product Design</a> ·
      <a href="https://vein.angoren.com/film/">30s Film</a> ·
      <a href="https://github.com/gorenx/vein">Mac Releases &amp; Issues</a>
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

---

### Under the Hood · Open-Source Systems

Alongside Vein, I open-source the Go runtime and memory primitives I build to keep AI agents inspectable, persistent, and local-first:

- **[`goren`](https://github.com/gorenx/goren)** `Go` — Single-binary AI agent server built on GoAkt actors and SQLite. Separates agent execution, append-only session truth, credentials, and native/MCP tools into explicit owners, with an embedded Web UI and zero Node.js runtime dependency.
- **[`meking`](https://github.com/gorenx/meking)** `Go` — Local knowledge memory for AI agents. Stores versioned entities, relations, and claims linked back to source evidence, updating memory activation from natural conversational recall with GraphRAG retrieval and MCP.

---

<p align="center">
  <sub><a href="https://vein.angoren.com/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein">github.com/gorenx/vein</a></sub>
</p>
