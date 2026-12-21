<div align="right">
  <a href="https://github.com/gorenx">English</a> · <strong>简体中文</strong>
</div>

### AI 让生成内容变得廉价，却让真实、可核对的个人经验更稀缺。

我独立设计与构建本地优先的 AI 软件及其底层 Go 系统——坚持清晰的状态所有权、可回溯的本地记忆，以及能把日常经历与真实工程积累沉淀为公共价值的工具。

---

### Vein · 核心产品

<table>
  <tr>
    <td width="64" valign="top" align="center">
      <a href="https://vein.angoren.com/zh/">
        <img src="assets/vein-icon.png" alt="Vein 图标" width="52" height="52" />
      </a>
    </td>
    <td valign="top">
      <strong><a href="https://vein.angoren.com/zh/">vein.</a></strong> —— <em>记录自己，自然影响世界。</em><br /><br />
      真正有影响力的文章与技术专栏，很少诞生于空白文档，而是长自随手记下的生活观察，或刚排查完的一次真实系统问题。<strong>Vein</strong> 是面向 Apple 芯片 Mac 的本地优先 AI 创作工作空间，兼顾「平时随手记」与「严肃专业输出」：零门槛收进手记、照片与文档，也能直接从本机 <strong>Claude Code / Codex</strong> 会话提炼一手素材；经由画布连线溯源、逐句红绿 Diff 审阅与不可变历史，再自然展开一稿多平台分支（公众号 / 知乎 / X）与实时排版交付——全部数据安稳留在你的本机。
      <br /><br />
      <a href="https://vein.angoren.com/zh/">官方网站</a> ·
      <a href="https://vein.angoren.com/zh/product/">产品设计</a> ·
      <a href="https://vein.angoren.com/zh/film/">30 秒短片</a> ·
      <a href="https://github.com/gorenx/vein/blob/main/README.zh-CN.md">Mac 发行与反馈</a>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://vein.angoren.com/zh/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/zh/hero-desk-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="assets/zh/hero-desk-light.webp" />
      <img src="assets/zh/hero-desk-light.webp" alt="Vein 桌面创作台" width="100%" />
    </picture>
  </a>
</p>

---

### 底层探索 · 开源系统

在打磨产品的同时，我把围绕本地优先 AI 系统沉淀出的 Go 运行时与记忆底座开源，追求状态可追溯、边界清晰、单机可控：

- **[`goren`](https://github.com/gorenx/goren)** `Go` — 基于 GoAkt Actor 与 SQLite 的单可执行文件 AI Agent 服务。将 Agent 执行、只追加会话真值、凭据与原生/MCP 工具拆分为明确所有者，内嵌 Web 界面，零 Node.js 运行时依赖。
- **[`meking`](https://github.com/gorenx/meking)** `Go` — 面向 AI Agent 的本地知识记忆系统。将对话与文档沉淀为可回溯原文证据、带版本的实体/关系/断言图谱，基于自然回忆动态更新记忆激活度，支持 GraphRAG 检索与 MCP 接入。

---

<p align="center">
  <sub><a href="https://vein.angoren.com/zh/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein/blob/main/README.zh-CN.md">github.com/gorenx/vein</a></sub>
</p>
