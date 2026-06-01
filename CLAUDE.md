# 项目指令：技术应用论文写作

> 本文件是项目级工作流地图。每次在本项目目录启动 Claude Code 时自动加载。
> 领域写作知识不在此文件，而在全局 skill `film-tech-paper` 中——本文件只负责项目身份、工作流编排、命令调度。

## 一、项目身份

- **项目类型**：技术应用论文（影视技术类期刊，如《现代电影技术》ISSN 1673-3215）
- **本目录角色**：这是 tech-application-paper 工作流模板的一个论文项目实例。从这里开始你的论文写作。
- **当前状态**：以 passport.json 为准。每次进入项目先读 passport.json 判断进度。

## 二、核心 skill 调度（硬规则）

本项目依赖三个全局 skill，分工严格：

| 需求 | 调用的 skill | 触发时机 |
|------|------------|---------|
| 起草章节 / 诊断写作质量 / 检查期刊范式 | `film-tech-paper` | 默认主力 skill，写作相关都走它 |
| 前期领域调研 / 文献综述 / 调取领域前沿 | `gemini-dr` | 选题阶段、需要外部信息时 |
| 投稿前同行评审 / 学术质量审查 | `paper-peer-review` | 全文完成后的质量门 |

**判断原则**：写作与诊断 → film-tech-paper；调研 → gemini-dr；评审 → paper-peer-review。三者产出形式与评价标准不同，不要混用。

## 三、工作目录约定

```
papertest/
├── CLAUDE.md                  # 本文件
├── passport.json              # 项目状态：已定稿章节 / 章节摘要 / 文献池
├── 00-ideation/               # 前期选题与探索
│   ├── 01-topic-exploration.md
│   ├── 02-dr-prompts/         # 给 gemini-dr 的提示词
│   ├── 03-dr-reports/         # gemini-dr 回传报告
│   ├── 04-candidate-outlines.md
│   └── 05-final-outline.md    # 定稿大纲
├── packages/                  # 各章节写作包（指南，非产出）
├── chapters/                  # 章节起草产出
├── references/library.bib     # Zotero Better BibTeX 同步
├── assets/figures/            # 论文图表
├── assets/diagrams/           # 流程图 SVG（多从 Web UI 生成后拷入）
├── build/                     # Pandoc 输出区（git 忽略）
└── templates/reference.docx   # 期刊 Word 模板
```

## 四、写作流程与命令调度（六阶段）

每个阶段对应的 slash command 如下。命令是工作流的执行单元，本节是调度地图。

| 阶段 | 动作 | 命令 | 产出 |
|------|------|------|------|
| 0 前期选题 | 探索痛点-方案-案例、判断范式、必要时调 gemini-dr，收敛出定稿大纲 | （选题命令待建：/explore-topic、/socratic-challenge） | 00-ideation/05-final-outline.md |
| 1 投影建包 | 把定稿大纲一次性投影成全局规格与全部写作包骨架，两视图机器对账 | /outline-to-packages | paper-spec.md + packages/ 全部包骨架 |
| 2 章节迭代 | 动笔前刷新单包上文摘要 → 起草 → 八维度自查 → 定稿 | /prepare-package NN → /draft NN → /diagnose NN → /finalize-chapter NN | chapters/chapter-NN.md + passport 更新 |
| 3 全文质量门 | 引用诚信核查、全文集成自检、投稿前同行评审 | /integrity-check、/diagnose-full、/peer-review | build/ 下报告（默认不落盘） |
| 4 装配排版 | Obsidian 合并 → Pandoc → Word → Zotero 转引用 | （手动，无命令） | build/ |
| 5 流程图 | Web UI 生成 SVG 后拷入 | （手动，无命令） | assets/diagrams/ |
| 6 投稿后 | 解析审稿意见 → 修订路线图 | （/revision-coach 待建） | — |

**前端投影链（阶段 0→1→2 的数据流）**：定稿大纲是唯一信息源，每个规划事实只写一次。
- /outline-to-packages 读大纲，一次造出 paper-spec（横向聚合视图）+ 全部写作包骨架（逐节炸开视图），二者是兄弟投影、互相对账，不是谁派生谁。
- /prepare-package NN 在动笔前只刷新单包的"一、上文已定稿摘要"栏（读 passport），不读大纲、不造骨架。
- /draft NN 读同一套写作包栏目起草，范式以 paper-spec 声明为准。
- 三命令共用统一写作包模板：一、上文已定稿摘要 / 二、本节写作指导 / 三、本节文献 / 四、本节素材需求 / 五、节间过渡。

## 五、passport.json 维护（硬规则）

每完成一章定稿，必须更新 passport.json：
- finalized_chapters 增加该章节编号
- chapter_summaries 增加该章节 100-200 字摘要
- reference_pool 合并新引入的 @key

下一章动笔前，运行 /prepare-package NN 把 passport.json 中排在本节之前的已定稿摘要注入该写作包的"一、上文已定稿摘要"栏，**不手动复制章节内容**。

## 六、文献与引用约定

- 使用 Zotero 引用关键词，格式 `@关键词`，直接嵌在章节 markdown 中
- 装配阶段由 Pandoc + library.bib 处理为顺序编码制参考文献（手动完成，Claude Code 不自动化此步）
- 参考文献目标：18-22 条，类型多元（期刊 + 政策 + 网络来源）；以 paper-spec.md 第一节声明为准

## 七、全局写作规范（与 film-tech-paper skill 一致，此处仅作提醒）

- 陈述句为主，段落 200-400 字
- 禁止"革命性""颠覆性""必将""彻底""完美"等绝对化表述
- 禁止感叹号、"众所周知"、正文自我评价
- 核心术语首次出现：中文全称（英文全称, 缩写）
- AI 立场三要素：肯定效能 + 辅助定位 + 坦陈局限
- 创作者三重角色：规划者 / 训练者 / 把关人，至少出现一次
- 所有图表须在正文中被引用；图注在图下方，表注在表上方

## 八、给 Claude 的元指令

- 进入本项目，第一动作是读 passport.json 判断进度，再决定下一步
- 写作或诊断任务，必须先判断属于"方案-验证式"还是"流程拆解式"
- 起草前必须 view `~/.claude/skills/film-tech-paper/references/writing-framework.md`
- 向文件写入大段内容时，逐字照搬用户给定内容，不自作主张改写格式或增删
- 所有产出落盘成文件，不仅在对话中输出
- 本项目根目录有 paper-spec.md（论文全局规范与结构总览），凡涉及起草、诊断、定稿的操作，必须先 view paper-spec.md，以其中的结构、字数分配、术语表、视觉清单为准；paper-spec.md 是本篇论文的唯一规格来源，优先级高于 CLAUDE.md 中的通用描述。
- paper-spec.md 由 /outline-to-packages 从定稿大纲投影生成，**请勿手改**；要改规格，改 00-ideation/05-final-outline.md 后重新运行 /outline-to-packages。
