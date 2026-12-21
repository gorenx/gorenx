<div align="right">
  <a href="https://github.com/gorenx">English</a> · <strong>简体中文</strong>
</div>

用 Go 和 TypeScript 独立构建可组合的 AI 系统与桌面软件，关注明确的状态所有权、可替换的存储/模型/工具适配，以及既能单机运行也能作为后端部署的服务。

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
      面向 Apple 芯片 Mac 的 AI 创作工作站，采用 Electron、React、Go 和 SQLite 构建。
      <ul>
        <li><strong>Go 业务服务：</strong>Go 独占业务规则、事务、修订冲突保护与不可变历史，外部能力经可替换适配层接入；Agent 运行时与模型会话不作为业务真值。数据默认存于本机 SQLite（FTS5/BM25），无需账号即可使用。</li>
        <li><strong>多源素材与会话提炼：</strong>支持笔记、PDF、DOCX、图片与视频；可断点续跑的提炼流水线把 <strong>Claude Code / Codex</strong> 会话转为带原文证据的素材，具备检查点与恢复。</li>
        <li><strong>多引擎共创与交付：</strong>模型 API 与本机编码 Agent、可安装 Skills、配图生成、画布与正文双向定位、逐句 Diff 审阅、公众号 / 知乎 / X 分支稿，并通过内置浏览器直投平台草稿箱。</li>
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

- **[`goren`](https://github.com/gorenx/goren)**（`Go`）· 基于 GoAkt Actor 的可扩展 AI Agent 服务端。Agent、Session、Tools、LLM 各自独立所有权，能力通过类型化配置组装，存储经能力契约适配。只追加会话日志、流式输出、取消、结构化追问与审批、原生与 MCP 工具（stdio / Streamable HTTP），内嵌 Web 界面，单一可执行文件交付。
- **[`meking`](https://github.com/gorenx/meking)**（`Go`）· 面向 AI Agent 的知识记忆服务。带原文证据的版本化实体、关系与断言；基于 FSRS 的自然回忆记忆激活，观察记录可重放验证；Root / Child Zone 隔离用户与会话；Basic、Local、Global、DRIFT 四种 GraphRAG 检索；提供 MCP 与 Web 界面，可接入 PDF、DOCX、PPTX、XLSX、HTML 文档解析 Sidecar。

<p align="center">
  <sub><a href="https://vein.angoren.com/zh/">vein.angoren.com</a> · <a href="https://github.com/gorenx/vein/blob/main/README.zh-CN.md">github.com/gorenx/vein</a></sub>
</p>
