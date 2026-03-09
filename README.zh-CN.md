# Dr. Cook — 学术研究智能技能套件

简体中文 | [English](README.md)

面向学术研究者的模块化 AI 技能套件，基于 [Claude Code](https://claude.ai/code) 构建。Dr. Cook 覆盖完整的科研工作流——从文献综述、研究空白分析，到论文写作、同行评审、生信分析和基金申请——对中医药和中文学术写作场景有专项支持。

**作者：** Harold W. Chen · [biochen.org](https://www.biochen.org/) · chenwen@biochen.org

---

## 功能概览

Dr. Cook 提供 16 个专项模块，可独立使用，也可以流水线方式串联。主路由器自动识别你的意图并加载对应模块，流水线各阶段之间自动传递上下文（文本、参数、研究发现），无需重复粘贴内容。

### 模块列表

| 类别 | 模块 | 功能 |
|---|---|---|
| **写作** | `paper-writer` | 起草完整论文或 IMRaD 各章节 |
| | `grant-writer` | 撰写 NSFC 基金申请书（面上/青年/重点项目） |
| | `rebuttal-writer` | 撰写逐条回复审稿意见的回复信 |
| | `cover-letter-writer` | 撰写投稿信和修回信 |
| **文献** | `literature-reviewer` | 文献综述与主题归纳 |
| | `research-gap-finder` | 识别方法学、人群、机制等研究空白 |
| | `citation-checker` | 核查引用格式及正文-参考文献匹配 |
| | `literature-downloader` | 通过 PubMed MCP 获取全文 |
| **语言** | `english-polisher` | 英文三遍润色（语法 → 语域 → 流畅性） |
| | `chinese-polisher` | 中文三遍润色，适配学术期刊发表标准 |
| | `en-to-zh` | 英译中学术翻译 |
| | `zh-to-en` | 中译英学术翻译 |
| **评审** | `paper-reviewer` | 自查模式或同行评审模式（生成审稿报告） |
| **分析** | `bioinformatics-assistant` | DEG 分析、富集分析（GO/KEGG/GSEA）、网络药理学 |
| | `data-visualizer` | 生成 ggplot2/matplotlib 发表级图表代码 |
| | `method-designer` | 设计 CRISPR、多组学、网络药理学实验方案 |

### 预设流水线

| 命令 | 执行序列 |
|---|---|
| `/cook grant` | 文献综述 → 研究空白分析 → 基金写作 |
| `/cook submit` | 论文写作 → 引用核查 → 英文润色 → 投稿信 |
| `/cook review self` | 自查 → 英文润色 → 引用核查 |
| `/cook review peer` | 生成同行评审报告 |
| `/cook pipeline: A → B → C` | 自定义任意模块组合 |

### 支持的研究领域

| 领域 | 引用格式 | 说明 |
|---|---|---|
| `tcm` | Vancouver | 中英双语术语；辨证论治；NSFC 基金申请支持 |
| `bioinformatics` | Vancouver / APA | HGNC 基因命名；代码可用性声明；GEO/SRA 数据存储 |
| `clinical` | Vancouver | CONSORT / STROBE / PRISMA；伦理声明；试验注册号 |
| `pharmacology` | APA | IUPHAR 命名规范；剂量单位；体内外实验区分 |

---

## 环境要求

- [Claude Code](https://claude.ai/code)（任意近期版本）
- `literature-downloader` 模块需要：在 Claude Code 中配置 [PubMed MCP 服务器](https://github.com/andybrandt/mcp-simple-pubmed)

---

## 安装

将本仓库克隆至 Claude Code 的技能目录：

```bash
git clone https://github.com/haroldwchen/dr-cook ~/.claude/skills/dr-cook
```

安装完毕。Claude Code 会自动发现 `~/.claude/skills/` 下的技能，无需额外配置。

**手动安装：** 下载本仓库并将文件夹放置于 `~/.claude/skills/dr-cook/`。文件夹名称必须为 `dr-cook`。

---

## 使用方法

### 快速开始

在任意 Claude Code 会话中调用：

```
dr-cook
```

路由器会显示帮助菜单和可用命令列表。用中文或英文描述你的需求，Dr. Cook 会自动识别意图并加载对应模块。

### 直接调用模块

每个模块也可以绕过路由器直接调用：

```
dr-cook:paper-writer
dr-cook:chinese-polisher
dr-cook:bioinformatics-assistant
```

### 使用示例

```
帮我写一个关于针灸治疗高血压的 NSFC 面上项目申请书。

Write the Methods section for my TCM RCT targeting Chinese Medicine journal.

对我的 RNA-seq 计数矩阵做 DESeq2 差异表达分析。

帮我润色这篇投稿摘要的中文，目标期刊是《中国中西医结合杂志》。

/cook submit
```

### 上下文自动延续

任意模块完成后，后续指令会自动继承上下文，无需重新粘贴内容：

```
[english-polisher 完成摘要润色]
你：现在把它翻译成中文。  ← 自动获取润色后的文本，无需手动粘贴
```

---

## 目录结构

```
dr-cook/
├── SKILL.md                    # 主路由器
├── shared/
│   ├── context-schema.md       # 模块间 JSON 数据契约
│   └── domain-configs.md       # 各领域默认配置（引用格式、术语标准）
├── modules/
│   ├── writing/                # paper-writer, grant-writer, rebuttal-writer, cover-letter-writer
│   ├── literature/             # literature-reviewer, research-gap-finder, citation-checker, literature-downloader
│   ├── language/               # english-polisher, chinese-polisher, en-to-zh, zh-to-en
│   ├── review/                 # paper-reviewer
│   └── analysis/               # bioinformatics-assistant, data-visualizer, method-designer
├── tests/
│   ├── router-test-cases.md    # 40 条路由意图分类测试
│   ├── pipeline-integration-tests.md
│   └── module-tests/           # 每模块 3–5 条测试用例
└── docs/
    └── requirements.md         # 完整需求规格文档
```

每个模块的目录结构：

```
modules/<类别>/<模块名>/
├── SKILL.md          # 模块指令（800–1200 字）
└── references/       # 领域知识文件（每个文件 ≤800 字）
```

---

## 工作原理

Dr. Cook 是一套 Claude Code 技能——本质上是 Claude 在运行时读取的 Markdown 指令集，不包含任何编译代码。调用模块时，Claude 通过 Read 工具加载对应的 `SKILL.md` 和 `references/` 文件并执行其中描述的工作流。

**上下文传递：** 所有模块共享一个标准化的 `context_output` JSON 数据契约。流水线中各阶段读取上游模块的输出（文本、参数、研究发现），无需用户重复提供信息。

**双语支持：** 每个模块均支持中英文输入。路由器意图分类表对全部 16 个模块均提供中英文触发关键词。

---

## 参与贡献

欢迎提交 Pull Request，请保持每次 PR 聚焦单一改动：

- **新增模块：** 遵循 SKILL.md 模板（800–1200 字；必须包含：概述、参数、工作流、输出格式、context_output、参考文件）。在 `tests/module-tests/` 中添加 3–5 条测试用例。
- **更新参考文件：** 每个文件保持在 ≤800 字以内。不在文件间重复内容。
- **问题反馈：** 请描述输入内容、调用的模块，以及实际输出与预期输出的差异。

---

## 许可证

MIT License — 详见 [LICENSE](LICENSE)

Copyright (c) 2026 Harold W. Chen · [biochen.org](https://www.biochen.org/)
