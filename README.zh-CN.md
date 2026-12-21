<div align="right">
  <a href="https://github.com/gorenx">English</a> · <strong>简体中文</strong>
</div>

用 Go 和 TypeScript 独立构建本地优先的 AI 系统与桌面软件，主要关注确定性的本地状态管理、可溯源的长期记忆，以及完整可交付的 macOS 应用。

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
      面向 Apple 芯片 Mac 的本地优先 AI 创作工作站，采用 Electron、React、Go 和 SQLite 构建。
      <ul>
        <li><strong>Go 本地业务引擎：</strong>Go 独占 SQLite（FTS5/BM25）存储、事务、修订冲突保护与不可变历史，不把模型会话当作业务真值。</li>
        <li><strong>多源资料与编码会话提炼：</strong>支持本地笔记、PDF、DOCX、图片和视频，也可通过可断点续跑的提炼流水线，将本机 <strong>Claude Code / Codex</strong> 会话转为带原文证据的素材。</li>
        <li><strong>可控共创与多平台交付：</strong>画布与正文双向定位、逐句勾选 Diff、可安装 Skills 与配图生成、一稿衍生公众号 / 知乎 / X 分支稿，并通过内置浏览器直投平台草稿箱。</li>
      </ul>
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

- **[`goren`](https://github.com/gorenx/goren)**（`Go`）· 基于 GoAkt Actor 和 SQLite 的单可执行文件 AI Agent 服务。只追加会话日志作为真值、执行/凭据/工具严格隔离、原生与 MCP 工具、内嵌 Web 界面、零 Node.js 运行时依赖。
- **[`meking`](https://github.com/gorenx/meking)**（`Go`）· 面向 AI Agent 的本地知识记忆系统。带原文证据的版本化实体、关系与断言图谱，基于自然回忆更新记忆激活度，支持多模式 GraphRAG 检索与 MCP。

<p align="center">
  <sub><a href="https://vein.angoren.com/zh/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein/blob/main/README.zh-CN.md">github.com/gorenx/vein</a></sub>
</p>
