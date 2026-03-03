# PaperPal

一个面向**学术论文快速筛读（triage）**的 Agent 技能包：
给定完整论文内容后，输出结构化 `quick brief`，帮助你快速判断“要不要深读、先读哪几节”。

## 1. 项目定位

`PaperPal` 的目标不是替代完整文献精读，而是提供高质量的**第一轮决策摘要**，用于：

- 快速把握论文核心问题、方法与结论
- 识别创新点与潜在局限
- 评估与你当前研究方向的相关度
- 给出是否建议深读的结论与阅读优先级

## 2. 适用场景

- 每周批量筛选会议/期刊新论文
- 组会前快速准备 paper shortlist
- 在新方向调研初期做文献池去噪
- 给导师/同学提供统一格式的初读简报

## 3. 核心能力

技能定义见 `SKILL.md`（`paper-reading-quick-brief`），核心流程包括：

1. 校验输入（必须有论文全文；最好有用户研究方向）
2. 抽取研究问题、方法、实验设置与关键发现
3. 区分“论文原文声明”与“模型推断”
4. 按固定结构输出 quick brief
5. 给出 deep-read 建议及优先阅读章节

## 4. 输入要求

### 必需输入

- 论文完整内容（PDF 转文本、Markdown、笔记整理稿均可）

### 推荐输入

- 你的研究方向
- 当前关注的问题/任务
- 你最关心的维度（如：方法创新、可复现性、SOTA 对比、工程可落地性）

> 如果未提供研究方向，技能应先发起一条简短澄清问题。

## 5. 输出格式（固定）

输出必须严格遵循以下 7 个 section：

1. `ExecutiveSummary`（严格 3 句）
2. `ResearchQuestion`
3. `Methodology`
4. `KeyFindings&Contributions`
5. `RelevancetoMyResearch`
6. `Innovations&Limitations`
7. `Recommendation`

参考模板：`references/report-template.md`

## 6. 相关度判定规则

在 `RelevancetoMyResearch` 中使用：

- `high`：问题、方法、评测设定与用户方向高度重叠
- `medium`：仅部分重叠（如任务相同但数据/方法不同）
- `low`：仅背景层面相关或工具层面相关

## 7. 快速开始

### 目录结构

```
PaperPal/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
	└── report-template.md
```

### 默认调用提示词

`agents/openai.yaml` 中的默认提示词：

> Use $paper-reading-quick-brief to analyze this paper and decide whether I should read it in depth.

### 建议使用方式

将论文正文与背景信息一次性提交，例如：

```text
Use $paper-reading-quick-brief to analyze this paper and decide whether I should read it in depth.

My research focus: 多模态检索增强生成（RAG）中的长期记忆与评测。
What I care about most: 1) 方法创新是否可迁移到工业场景 2) 实验是否充分 3) 可复现性风险。

Paper content:
<在这里粘贴论文全文或可靠摘录>
```

## 8. 质量标准

产出应满足以下要求：

- 证据驱动：避免泛泛而谈，结论要尽量绑定论文事实
- 明确边界：缺失信息时要显式标注，不猜测
- 区分来源：清晰区分“论文主张”与“分析推断”
- 决策导向：服务于“是否深读”的实际决策
- 简洁完整：篇幅可控，但不遗漏关键判断信息

## 9. 维护建议

- 当你调整输出字段时，同步更新：`SKILL.md` 与 `references/report-template.md`
- 当你变更默认调用方式时，同步更新：`agents/openai.yaml`
- 建议在真实论文样本上回归测试，确保格式与判断口径稳定

---

如果你希望，我可以继续补一份 `examples/` 目录（含 1 份输入样例 + 1 份标准输出样例），让这个技能包可直接用于团队 onboarding。
