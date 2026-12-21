<div align="right">
  <a href="https://github.com/gorenx">English</a> · <strong>简体中文</strong>
</div>

用 Go 和 TypeScript 做本地优先的 AI 软件。目前主要精力在 Mac 桌面应用 **Vein**，同时维护两个围绕 Agent 运行时和本地记忆的 Go 开源项目。

## Vein

<table>
  <tr>
    <td width="64" valign="top" align="center">
      <a href="https://vein.angoren.com/zh/">
        <img src="assets/vein-icon.png" alt="Vein 图标" width="52" height="52" />
      </a>
    </td>
    <td valign="top">
      <strong><a href="https://vein.angoren.com/zh/">vein.</a></strong> · 记录自己，自然影响世界。<br /><br />
      面向 Apple 芯片 Mac 的本地优先创作工作空间。平时随手记下笔记、照片、文档，也可以直接从本机 <strong>Claude Code / Codex</strong> 会话提取素材；写文章时在画布上把段落连回原始出处，AI 的修改只作为逐句 Diff 供勾选，每次保存留存历史版本；定稿后可拆出公众号、知乎、X 分支稿，或直接导出 Markdown。全部数据存于本地 SQLite。
      <br /><br />
      <a href="https://vein.angoren.com/zh/">官网</a> ·
      <a href="https://vein.angoren.com/zh/product/">产品设计</a> ·
      <a href="https://vein.angoren.com/zh/film/">30 秒短片</a> ·
      <a href="https://github.com/gorenx/vein/blob/main/README.zh-CN.md">发行与反馈</a>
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

## 开源项目

- **[`goren`](https://github.com/gorenx/goren)**（`Go`）· 基于 GoAkt 和 SQLite 的单可执行文件 AI Agent 服务。只追加会话日志、原生与 MCP 工具、内嵌 Web 界面，不依赖 Node.js 运行时。
- **[`meking`](https://github.com/gorenx/meking)**（`Go`）· 面向 AI Agent 的本地知识记忆系统。带版本的实体、关系与断言均回溯到原文，基于自然回忆更新激活度，支持 GraphRAG 检索和 MCP。

<p align="center">
  <sub><a href="https://vein.angoren.com/zh/">vein.angoren.com</a></sub>
</p>
