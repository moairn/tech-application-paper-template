---
description: 将指定章节定稿：生成摘要并安全回写 passport.json（finalized_chapters / chapter_summaries / reference_pool）
argument-hint: <章节编号，如 01>
---

# /finalize-chapter — 章节定稿并回写 passport.json

任务：将指定章节标记为定稿，把其编号、摘要、新引入文献写入 passport.json，使下一章的"上文已定稿摘要"能自动带出本章。本命令负责安全维护进度账本；章节摘要的写法遵循 film-tech-paper skill。

## 解析参数
- 从 $ARGUMENTS 取出**章节编号**（两位数字，不足两位左补零）。
- 若 $ARGUMENTS 为空，停下来询问要定稿第几章，不要假设。

## 前置检查
1. 读 chapters/chapter-NN.md。若不存在，停下来提示先 /draft NN，不要继续。
2. 读项目根目录 passport.json，解析其现有内容。
3. **幂等检查**：若 NN 已在 finalized_chapters 中，提示用户该章已定稿，询问是否覆盖更新其摘要与文献；未得到明确同意则停止，不重复追加。

## 生成内容
4. 加载 film-tech-paper skill，依其摘要范式为本章正文写一段 **100–200 字**的中文摘要（概括本章定位、做了什么、得到什么结论，供后续章节衔接参考）。
5. 扫描本章正文中实际出现的文献引用 @key，汇成本章新引入的 @key 列表（仅统计正文里真实使用的，不臆造）。

## 安全回写（硬规则）
6. 在内存中基于"读到的原 passport.json"做最小改动，**只修改三处**，其余字段（如 project_name）原样保留：
   - finalized_chapters：追加 NN（保持有序、不重复）
   - chapter_summaries：加入 "NN" → 本章摘要
   - reference_pool：并入本章 @key 列表（与原有去重合并，不删除既有项）
7. **先展示再落盘**：
   - 扫描正文中是否残留任何占位标注（如 `〔需新增文献：…〕`、`[待补充：…]`、`<待填…>`）；若有，逐一列出并告知用户。
   - 把改动前 → 改动后的对比（至少展示这三个字段的变化）打印给用户看。
   - 明确向用户提出两个确认问题：① 本节是否已经过 /diagnose 诊断并确认达到定稿门槛？② 是否确认写入 passport.json？两问均须得到明确同意，才用 Write 工具落盘；任一未同意则放弃写入，不改动文件。
8. 落盘后报告：本章摘要全文、并入了哪些 @key、finalized_chapters 当前列表。提示用户：下一章运行 /prepare-package 时，本章摘要将自动出现在其"上文已定稿摘要"中。
