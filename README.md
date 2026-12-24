# Learn Mode (`learn-mode`)

> **防淹没 AI 学习 Skill：先建完整理论骨架，再用「问题停车场」逐题短答，彻底解放学习时的工作记忆。**
>
> *An anti-overwhelm Agent Skill for deep technical & research learning: complete concept + math skeleton upfront, followed by Working-Memory-safe "Question Parking Lot" Q&A and optional side-pane note separation.*

---

## 为什么做这个 Skill？（The Problem）

在用 AI 学习新概念、读论文或推导数学/算法原理时，线性聊天框里存在一个天然矛盾：

1. **读完原理脑中冒出一堆疑问**，但只要一追问，AI 就会刷出新一屏长篇回答，把刚读到的核心公式顶出屏幕；
2. 为了防止上下文被冲散，学习者被迫把所有疑问**憋在工作记忆里**等读完再一起问，结果反而遗忘了最关键的问题；
3. 市面上常见的“极简/防长文”提示词在**学习场景**往往走极端：要么一遇到 `explain` 就解除精简恢复文字墙，要么过度切片挤牙膏，连完整的定义和公式都要敲三四次“继续”才能看到。

---

## 核心设计：两阶段学习协议（How It Works）

```mermaid
flowchart LR
    A["提问新概念 / 论文 / 原理"] --> B["阶段 1：首轮建骨架<br/>一次给齐核心定义 + 完整数学公式 + 符号表"]
    B --> C{"内容篇幅"}
    C -->|"常规知识点"| D["聊天框直接结构化输出"]
    C -->|"整篇论文 / 长推导 / 喊'写笔记'"| E["写入带 § 编号的侧栏笔记<br/>聊天框仅保留短导读"]
    D --> F["阶段 2：追问补全"]
    E --> F
    F --> G["随时丢出 1~N 个零散疑问"]
    G --> H["全量编号存入底部 📌 停车场<br/>本轮仅用 ≤150 字答最关键的 1 题"]
    H -->|"继续清栈 / 新疑问"| G
```

### 核心特性
* **首轮不挤牙膏（Skeleton First）**：常规知识点首轮直接给齐「核心定义 + 完整数学公式 + 符号说明 + 对比要点」，满足科研与理工科从形式化定义切入的阅读习惯。
* **问题停车场（Question Parking Lot）**：追问期随时一次性丢出多个零散问题，AI 全量编号记账在底部状态栏，本轮只用 **≤ 150 字**精短回答最关键的第 1 个，绝不再刷屏。
* **双栏笔记分离（Side-Pane Separation）**：大专题、整篇论文或用户输入「写笔记」时，自动把带 `§1 / §2.1` 编号的完整文档固定在侧边栏 Artifact（或项目 `notes/`），聊天框只按 `§编号` 做短平快答疑，并支持把高价值追问回写进「追问批注」。
* **精准自动触发、不误伤写代码**：不设置 `disable-model-invocation: true`，仅在学习新概念/读论文/理解原理或主动喊“切学习模式”时自动激活；日常改 bug、写脚本、跑实验保持安静不打扰。
* **零废话 & 零教学演戏**：禁用客套开场白与结尾套话，默认不强制做随堂测验，把节奏控制权完全交给学习者。
* **固定 3 行底部状态栏**：每轮钉在屏幕最下方，随时一眼看清当前主题、未答问题队列与最短下一步操作：

```text
📍 当前主题：[主题名]（骨架已给 / 追问补全中）
📌 停车场：[未答问题编号列表，无则写“空”]
👉 下一步：[1 个最短操作，如“直接丢出所有疑问 / 回‘#2’答下一题 / 回‘写笔记’转侧栏固定”]
```

---

## 快速安装（Installation）

### 方式 1：`skills.sh` 一键安装（支持 Cursor / Claude Code / Codex / Windsurf 等）

```bash
npx skills@latest add nathanshang/learn-mode
```

### 方式 2：Antigravity（作为全局插件或独立 Skill）

* **作为全局独立插件**（推荐，可在 Customizations 页面一键开关）：
  将本仓库克隆或复制到 `~/.gemini/config/plugins/learn-mode/`（Windows 为 `%USERPROFILE%\.gemini\config\plugins\learn-mode\`）。
* **或仅安装单个 Skill**：
  将 [`skills/learn-mode/`](./skills/learn-mode/) 目录复制到全局 `~/.gemini/config/skills/learn-mode/` 或项目根目录 `.agents/skills/learn-mode/`。

### 方式 3：Gemini CLI

```bash
gemini skills install https://github.com/nathanshang/learn-mode.git --path skills/learn-mode
```

### 方式 4：ChatGPT / Gemini / Claude 网页端（免安装）

直接复制 [`prompts/web-custom-instructions.md`](./prompts/web-custom-instructions.md) 中的 145 字中文版（或英文版）粘贴到自定义指令（Custom Instructions）即可使用。

---

## 使用方式（Usage）

| 场景 | 你只需说 | 效果 |
| :--- | :--- | :--- |
| **自动启动学习** | 「详细解释 LPIPS 的原理与公式，以及它和 PSNR 的异同」 | 自动触发 `learn-mode`，首轮一次给齐完整概念与数学公式 |
| **随时丢多个疑问** | 「三个问题：1) 为何 L2 归一化？2) G 是什么结构？3) 能否跨论文对比？」 | 全部编号入库 `📌 停车场`，本轮只用 ≤150 字答 `#1` |
| **继续清栈** | 「#2」或「继续」 | 逐题短答，答完自动移出停车场 |
| **切换双栏固定笔记** | 「写笔记」 | 生成带 `§1 / §2` 编号的侧栏文档，聊天框只做短答疑 |
| **临时接管长回答** | 「太长了，切学习模式」 | 随时中途切入防淹没节奏 |
| **结束学习模式** | 「退出学习模式」或「恢复正常模式」 | 1 行确认关闭，恢复常规输出 |

完整对话演示见 [`examples/lpips-vs-psnr-demo.md`](./examples/lpips-vs-psnr-demo.md)。

---

## 仓库结构（Repository Layout）

```text
learn-mode/
├── plugin.json                         # Antigravity 原生插件清单
├── skills/
│   └── learn-mode/
│       └── SKILL.md                    # 核心 Skill 指令文件（跨 Agent 通用）
├── prompts/
│   └── web-custom-instructions.md      # 网页端 ChatGPT/Gemini/Claude 通用精简版（中/英）
├── examples/
│   └── lpips-vs-psnr-demo.md           # 两阶段完整实战交互示例
├── LICENSE                             # MIT License
└── README.md
```

---

## English Summary

**`learn-mode`** is a cross-agent Skill built for researchers, engineers, and technical learners who get overwhelmed by walls of text during follow-up Q&A—yet still want rigorous definitions and full math upfront.

1. **Phase 1 — Skeleton First**: On a new topic, delivers the complete definition, exact math formulas, symbol meanings, and key comparisons in one clean, fluff-free turn (or promotes long papers/derivations into a `§`-numbered side-pane Markdown note).
2. **Phase 2 — Question Parking Lot**: Dump as many follow-up questions as you want without holding them in working memory. Every question is numbered in a persistent bottom `📌 Parking Lot`, and the agent answers **only 1 question per turn (≤ 150 Chinese chars / ~100 words)** so the core material never scrolls away.
3. **Zero Friction**: Auto-activates on conceptual/paper learning prompts while staying quiet during routine coding and debugging. Works across **Antigravity, Cursor, Claude Code, Codex, Gemini CLI**, and web chat via [`prompts/web-custom-instructions.md`](./prompts/web-custom-instructions.md).

---

## License

[MIT](./LICENSE) © 2026 [nathanshang](https://github.com/nathanshang)
