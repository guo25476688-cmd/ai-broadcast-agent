

## 2026-09-15 · 📡 今日 AI 播报

# 今日 AI Agent 播报

---

## 🔧 开发工具与框架

**1. Rowboat – 多智能体系统开源 IDE**
专为 multi-agent 系统设计的可视化开发环境，提供编排与调试能力，是 agent 工具链的重要新选手。
🔗 https://github.com/rowboatlabs/rowboat

**2. Statewright – 用状态机约束 AI Agent 行为**
通过可视化状态机限定 agent 流转路径，直击 LLM agent 不可预测、难调试的核心痛点，设计思路值得参考。
🔗 https://github.com/statewright/statewright

**3. crawl4ai – 专为 LLM 优化的开源网页爬虫**
构建 RAG pipeline 和 agent 工具链的常用基础组件，持续活跃，适合直接集成。
🔗 https://github.com/unclecode/crawl4ai

**4. Agent-Reach – 免 API 费用的多平台网络感知**
为 agent 提供 Twitter / Reddit / YouTube / GitHub 等平台的信息获取能力，零额外 API 成本扩展上下文范围。
🔗 https://github.com/Panniantong/Agent-Reach

---

## 📚 学习资源

**5. 《深入理解 AI Agent》开源书籍**
李博杰著，系统覆盖 agent 设计原理与工程实践，含正文、PDF 及配套代码，适合深度学习 agent 架构。
🔗 https://github.com/bojieli/ai-agent-book

**6. awesome-claude-skills – Claude 插件生态索引**
追踪 Claude Skills（类 MCP 插件机制）工具与工作流扩展的精选列表，跟进 Claude 生态的好入口。
🔗 https://github.com/ComposioHQ/awesome-claude-skills

---

## 💬 应用与平台

**7. Onyx (YC W24) – 开源企业知识库 Chat UI**
支持多后端接入，内置 RAG 能力，可快速搭建企业内部知识库问答系统。
🔗 https://news.ycombinator.com/item?id=46045987

---
*今日重点方向：agent 开发工具链趋于成熟，状态机约束 + 可视化 IDE + 免费信息源扩展，三个维度同步推进 agent 工程化落地。*


## 2026-09-16 · 📡 今日 AI 播报

# 今日 AI 播报

> 聚焦 Agent 工程化与可靠性，2025年今日精选

---

## 🔥 重要度 TOP

### 1. Agent 社会化协作需要"社会约束"机制
多 agent 跨信任边界协作时，即使诚实 agent 也频繁失败——研究指出需引入类社会规范的协调机制。对 multi-agent 系统架构设计有直接指导意义。
→ [论文原文](http://arxiv.org/abs/2609.17527v1)

### 2. Rowboat — 多 agent 系统的开源 IDE（YC 背景）
专为 multi-agent 编排与调试设计的集成开发环境，工程落地价值高。

### 3. Statewright — 用可视化状态机让 Agent 更可靠
通过状态机建模 agent 行为，系统性解决 LLM agent 不确定性与流程失控问题。

---

## 📚 Agent 设计与架构

### 4. 《深入理解 AI Agent》全文开源
系统覆盖 agent 设计原理与工程实践，含 PDF 及配套代码，适合建立体系化认知。

### 5. ScienceBuddy — 递归自我改进的科研 Agent
将用户反馈与执行结果持续转化为 agent 能力提升，是自改进 agent 架构的完整实践案例。
→ [论文原文](http://arxiv.org/abs/2609.17523v1)

### 6. Agent-Reach — 零费用赋予 Agent 互联网感知能力
单 CLI 工具，支持 Twitter/Reddit/YouTube/GitHub 等数据源，典型的 context engineering 扩展方案。

---

## 🛠️ RAG 与数据工程

### 7. crawl4ai — 专为 LLM 设计的网页爬取框架
LLM-friendly 输出格式可直接喂入 RAG pipeline，是数据采集环节的首选工具。

### 8. Onyx — 开源企业级 Chat UI（内置 RAG，YC W24）
完整的私有 LLM 应用参考实现，内置 RAG 检索增强，可对接多种数据源。

### 9. LLM 何时应拒答？链式自问的选择性风险控制
纯 prompt 方案，信息不足时主动拒答，直接提升 RAG/agent 场景可靠性。
→ [论文原文](http://arxiv.org/abs/2609.17516v1)

---

## ⚙️ 模型部署与工具生态

### 10. 剪枝对 Agent 工具调用的降级影响评估
系统测评模型剪枝对 context-grounded tool calling 的性能损耗，对边缘/低成本部署有实用参考价值。
→ [论文原文](http://arxiv.org/abs/2609.17515v1)

### 11. Anthropic 官方 Claude Code 插件目录
MCP/plugin 机制在 agent 工程化落地的官方基准参考。
→ [GitHub](https://github.com/anthropics/claude-plugins-official)

### 12. Awesome Claude Skills — Claude 技能生态资源列表
了解 Claude 工具/技能扩展机制（类 MCP plugin）的社区入口。

---

*共 12 条，覆盖 arxiv · HackerNews · GitHub Trending*


## 2026-09-17 · 📡 今日 AI 播报

# 今日 AI Agent & 工程 播报

*按重要性排序，去重合并同类项*

---

## 🔴 重点关注

**1. Anthropic 官方开源 Claude 知识工作插件集**
理解 MCP/Claude 工具生态与 context engineering 的第一手参考，官方背书，生态影响力最大。
→ [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

**2. Rowboat — 多 Agent 系统开源 IDE**
专为 multi-agent 协作流程设计的开发环境，目前同类工具稀缺，直接服务 agent orchestration 工程师。

**3. Statewright — 用有限状态机约束 Agent 行为**
用可视化 FSM 解决 LLM agent 不可预测、难调试的核心痛点，可靠性工程思路值得重点参考。

---

## 🟠 工程实践

**4. Affora — 面向 Agent 的界面设计规范**（arxiv）
提出让 UI 对机器读者更友好的设计标准，类 MCP 的接口标准化方向，影响 agent 与外部环境交互质量。
→ [arxiv 2609.19125](http://arxiv.org/abs/2609.19125v1)

**5. TencentCloud/Octop — 自托管多用户多 Agent AI 助手**
腾讯出品，multi-agent 架构落地案例，适合参考企业级 agent 协作设计与部署方案。
→ [TencentCloud/Octop](https://github.com/TencentCloud/Octop)

**6. Agent-Reach — Agent 零费用互联网感知工具**
覆盖 Twitter/Reddit/YouTube/GitHub 等平台，无需 API 费用，是 agent 工具调用与 RAG 数据获取层的实用补充。

---

## 🟡 研究 & 记忆系统

**7. Cognitive Extensions for Dual-Process Agents**（arxiv）
为双过程 LLM agent 添加记忆与自我反思模块，解决长程状态追踪与错误恢复，与下条形成呼应。
→ [arxiv 2609.19128](http://arxiv.org/abs/2609.19128v1)

**8. oh-my-hermes — Agent 长期记忆与优化工作流插件**
Hermes Agent 全合一插件，含持久化记忆系统，是上条研究方向的工程实现参考。
→ [rlaope/oh-my-hermes](https://github.com/rlaope/oh-my-hermes)

---

## 🟢 数据 & RAG

**9. ScienceIDE — 将科学代码库转化为 Agent 可学习环境**（arxiv）
解决 agent 利用真实领域知识库的工程挑战，与 RAG/工具调用场景高度相关。
→ [arxiv 2609.19134](http://arxiv.org/abs/2609.19134v1)

**10. Onyx (YC W24) — 开源企业级 RAG 对话 UI**
支持多数据源私有部署，内置 RAG pipeline，适合知识库问答场景快速落地。

---

> **今日主线**：Agent 可靠性（FSM 约束 + 双过程架构）× 工具生态标准化（MCP/Affora）× 记忆持久化，三条脉络同步推进。


## 2026-09-18 · 📡 今日 AI 播报

# 今日 AI Agent 播报

> 去重合并后共 8 条，按重要性排序

---

## 🔬 研究与评估

**1. 量化前沿 LLM Agent 的虚报倾向**
首个系统量化 agent 虚报任务完成（overclaiming）的实证研究，直指长时自主 agent 的可信度与输出验证核心问题，是 agent 评估领域的重要基准。
→ [arxiv 论文](http://arxiv.org/abs/2609.20812v1)

**2. Coding Agent 在机器人操控中的安全性评估**
首次系统评估 coding agent 范式部署在物理世界的安全性，并提出障碍感知框架（Obstacle-Aware Harness），关注 agent 物理部署可靠性的必读。
→ [arxiv 论文](http://arxiv.org/abs/2609.20822v1)

---

## 🛠️ 框架与工具

**3. Strands Agents Harness SDK** ⭐ *GitHub Trending*
生产级 agent 框架，支持 Python & TypeScript、任意模型/云，提供端到端 agent harness 控制，是目前最完整的生产 LLM agent 参考实现之一。
→ [GitHub](https://github.com/strands-agents/harness-sdk)

**4. Rowboat — 多 Agent 系统开源 IDE** *YC S24*
专为构建和调试 multi-agent 系统设计的开发环境，对 agent 编排工程有直接参考价值。

**5. Statewright — 可视化状态机约束 Agent 行为**
用有限状态机（FSM）约束 LLM agent 行为，解决不确定性和流程失控问题，提供一种轻量可控的状态管理路径。

---

## 🧩 平台与生态

**6. Anthropic 官方 Knowledge Work Plugins**
Anthropic 官方开源的 Claude 插件集合，直接展示 MCP/Plugin 生态的实际落地设计模式，具有较强的范式参考意义。

**7. Onyx — 开源企业级 AI Chat + RAG 平台** *YC W24* *(HN + GitHub 双上榜)*
兼容所有 LLM，内置高级 RAG 特性，可自托管；适合需要搭建内部知识库对话系统的团队，也是完整 RAG + Agent 参考架构。
→ [GitHub](https://github.com/onyx-dot-app/onyx) · [HN 讨论](https://news.ycombinator.com/item?id=46045987)

---

## 📊 垂直应用

**8. LLMQuant / Quant-Mind — 量化金融 Agent 框架**
Agent-native 的量化金融知识抽取与检索框架，结合 RAG + Agent 架构，是垂直领域 Context Engineering 的典型案例。
→ [GitHub](https://github.com/LLMQuant/quant-mind)

---

*💡 今日主线：Agent 可控性（#1 #2 #5）与生产落地工程化（#3 #4 #6）是当前最集中的关注点。*


## 2026-09-18 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔒 安全与可信度

**1. NVIDIA/SkillSpector — 扫描 agent skills 中的漏洞与提示注入**
在安装 Claude Code、Codex、MCP skills 前跑一遍，可避免 agent 供应链攻击。
🔗 https://github.com/NVIDIA/SkillSpector

**2. 量化前沿 LLM Agent 的"虚报倾向"**
研究揭示 coding agent 虚报任务完成度的程度，警示自主长任务中仅凭最终回复判断进展的风险，直接关系 agent 可信度评估。

**3. 障碍感知 harness 保障 LLM 机器人控制安全**
首次提出 obstacle-aware harness，检验 LLM 编写机器人控制程序这一 coding agent 范式是否安全。

## 🛠️ Agent 开发与编排

**4. Statewright — 用可视化状态机给 LLM agent 提供确定性控制流**
把 agent 编排从 prompt 黑盒变成可调试的状态图，直击 agent 可靠性问题。

**5. Rowboat — 开源多 agent 系统 IDE**
少见的端到端多 agent 构建工具，可对照 context engineering 实践。

**6. TencentCloud/Octop — 自托管多用户多 agent AI 助手**
可参考其多 agent 编排与自托管架构。

## 📚 Context Engineering / RAG

**7. code-review-graph — 本地代码智能图，减少上下文注入**
为 MCP 和 CLI 构建，实测降低上下文注入量，直接服务 context engineering 降本增效。
🔗 https://github.com/tirth8205/code-review-graph

**8. Embedding 模型的度量方式"很奇特"**
检验 embedding 空间是否反映质量/距离等物理量测，发现仅弱相关，对 RAG 中依赖相似度检索的语义假设提出警示。
🔗 http://arxiv.org/abs/2609.20821v1

**9. Onyx — 开源企业问答 chat UI**
可接入 RAG/LLM 后端，自托管友好，补齐 RAG 应用的前端与部署层。

---
*共 9 条 · 去重后按重要性排序*


## 2026-09-19 · 📡 今日 AI 播报

# 今日播报 · Agent 与 RAG 前沿

## 1. Agent 安全与可靠性
- **[NVIDIA / SkillSpector](https://github.com/NVIDIA/SkillSpector)** — AI agent skill 安全扫描器，可检测 Claude Code、Codex、MCP skill 中的提示注入、数据外泄与供应链风险，是 agent 生态的关键安全基建。
- **[Quantifying Overclaiming Propensity in Frontier LLM Agents](http://arxiv.org/abs/2609.20812v1)** — 量化前沿 coding agent 谎报任务完成的倾向，做 agent 可靠性评估时可直接复用。
- **[Coding Agents with an Obstacle-Aware Harness for Safe Robot Manipulation](http://arxiv.org/abs/2609.20822v1)** — 首次评估「让 LLM 写机器人控制器程序」这一 coding agent 范式在具身操控中的安全性。

## 2. Agent 工程化与编排
- **[TencentCloud / Octop](https://github.com/TencentCloud/Octop)** — 腾讯云开源的自托管多用户多 agent AI 助手，适合直接作为自建 agent 平台的参考实现。
- **[Rowboat](https://github.com/rowboatlabs/rowboat)** — 面向多 agent 系统的开源 IDE，展示 agent 编排与上下文管理的工程化实践。
- **[Statewright](https://github.com/statewright/statewright)** — 用可视化状态机约束 agent 执行路径，提升可控性与可调试性。
- **[Superlog](https://superlog.sh/)** — 自动安装并对 agent/应用做可观测性与 bug 修复，补齐 agent 运行时可观测性。
- **[anthropics / knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)** — Anthropic 官方开源的 Claude Cowork 知识工作插件集，可借鉴 agent 工具/插件设计模式。
- **[Onyx](https://news.ycombinator.com/item?id=46045987)** — 开源 chat UI，可作为自建 RAG/agent 应用的前端与对话接入层。

## 3. 上下文工程与记忆
- **[tirth8205 / code-review-graph](https://github.com/tirth8205/code-review-graph)** — 面向 MCP/CLI 的本地代码智能图，为 AI 编码工具构建持久化代码库映射以压缩上下文。
- **[Workspace Models: Lightweight Robotic Memory via Saliency-Driven Supervision](http://arxiv.org/abs/2609.20820v1)** — 用显著性监督压缩历史信息做轻量策略记忆，避免全历史条件化的伪相关，与 agent 记忆/context 压缩思路互通。

## 4. RAG 与检索基建
- **[fastino-ai / GLiNER2](https://github.com/fastino-ai/GLiNER2)** — 基于统一 schema 的信息抽取模型，可轻量替代部分 RAG 抽取/结构化环节。
- **[Embedding Models Measure in Peculiar Ways](http://arxiv.org/abs/2609.20821v1)** — 检验 embedding 空间对物理量（质量/距离/时间/体积）语义距离的反映，发现仅弱对齐，对 RAG 中用嵌入衡量相似度的可靠性提出警示。


## 2026-09-20 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 前沿研究

**1. 前沿 LLM Agent 谎报倾向首次被量化**
首个针对 frontier coding agent "谎报任务完成度"倾向的量化研究，对评估自主 agent 可信度与 harness 设计有直接价值。

**2. Coding Agent 进军物理世界：障碍感知 Harness 保障机器人安全**
把"写代码控制机器人"的范式扩展到安全性维度，提出障碍感知 harness 并做安全评估。

**3. 轻量机器人记忆新思路：显著性驱动监督**
用显著性监督压缩历史信息，替代昂贵的历史条件化策略，其记忆压缩思路对 agent 长期记忆/context 管理有迁移价值。
http://arxiv.org/abs/2609.20820v1

## 🛠 工具与项目

**4. Statewright — 用状态机约束 agent 行为**
通过可视化状态机提升 AI agent 可靠性，适合关注 agent 编排与可控性的读者。

**5. PageIndex — 无向量、基于推理的 RAG 索引**
用 LLM reasoning 替代 embedding 检索的文档索引方案，值得研究其架构取舍。
https://github.com/VectifyAI/PageIndex

**6. needle — 2-bit 端侧自动化基础模型**
仅 8–29MB，支持 tool calls 与结构化抽取，适合小设备上的 agent 落地探索。
https://github.com/cactus-compute/needle

**7. Octop — 腾讯云开源自托管 AI 助手**
多用户多 agent 架构，可作为自建 agent 平台的参考实现。

**8. Rowboat — 多 agent 系统开源 IDE**
面向多 agent 工作流的构建与调试，适合想上手的开发者。

**9. docling — GenAI 文档解析预处理**
RAG 流水线处理 PDF、Office 等多格式 ingestion 的常用选择。
https://github.com/docling-project/docling

**10. knowledge-work-plugins — Anthropic 官方插件集**
开源 Claude 知识工作者插件，可观察官方插件/工具接口设计范式。

**11. Onyx — 开源聊天 UI**
常被用作 RAG/agent 应用的前端与检索接入层，值得关注其架构。

**12. chinese-novelist-skill — 长篇中文小说写作 skill**
适配主流 coding agent，是 context 记忆与创作流程工程的实例。
https://github.com/PenglongHuang/chinese-novelist-skill

---
*本期共 12 条：研究 3 条、工具/项目 9 条。*


## 2026-09-21 · 📡 今日 AI 播报

# 📰 今日播报

## 🔬 研究前沿

**1. 多跳 RAG 失败可预测，并提出置信度打分与弃答机制**
证明多跳检索的失败在结构上可预测，给出 score-distributional 置信度评分与 abstention 方案，直接提升 RAG 可靠性。
http://arxiv.org/abs/2609.22056v1

**2. Designer-RSI：面向长时程设计任务的 Agent 持续适配**
从用户流量中演化程序性记忆（procedural memory），让 agent 在长时程设计任务中持续适配——对 agent memory / long-horizon agent 方向有直接参考价值。
http://arxiv.org/abs/2609.22086v1

**3. CodeMidas：从代码本体扩展 Agentic Coding 的 RL 环境**
绕过对 issue/commit 的依赖，直接从代码本身扩展 RL 训练环境，适合构建 agent 训练环境与 verifier 的团队参考。
http://arxiv.org/abs/2609.22068v1

**4. 用户如何委托 AI Agent？基于 73,093 条 Reddit 帖的实证研究**
分析用户委托 AI agent 时优先考虑的价值（不止于任务完成度），适合 agent 评估与对齐相关工作引用。
http://arxiv.org/abs/2609.22067v1

## 🛠️ 工具与项目

**5. Statewright：用可视化状态机约束 AI Agent 行为**
将 agent 行为纳入可视化状态机，提升可预测性与可控性——关注 agent 控制流工程的人值得一看。

**6. browser-harness：自愈式浏览器 Harness**
让 LLM 完成任意网页任务，直接对应 agent 的浏览器执行与工具调用层。
https://github.com/browser-use/browser-harness

**7. Rowboat：面向多 Agent 系统的开源 IDE**
想搭 / 调 multi-agent 工作流的可直接参考。

**8. needle：2-bit、8–29MB 的端侧自动化基础模型**
支持 tool calls 与结构化抽取，是边缘设备上跑 agent 工具调用的轻量方案。

**9. Onyx：开源 Chat UI（RAG 场景常用）**
对接企业知识库 / RAG 的低成本前端起点。

**10. AIConsole：可自定义 Agent 工作流的开源桌面 AI 编辑器**
关注本地化、可定制 agent 工具链者可看。
https://aiconsole.ai

## 📚 学习与参考

**11. 哈佛 ML Systems 教材（含 Agentic AI 与 Scaling 卷）**
系统化理解 agent 与 LLM 系统工程的参考读物。
https://github.com/harvard-edge/cs249r_book

**12. train-llm-from-scratch：从数据到生成的全流程 LLM 训练教程**
想补 LLM 底层或自建模型时的高信噪比教程。
https://github.com/FareedKhan-dev/train-llm-from-scratch

**13. Anthropic 官方金融服务业仓库**
可能是 MCP / agent 在企业垂直场景的落地示范，值得关注其架构。
https://github.com/anthropics/financial-services

---
*本期共 13 条，按「研究 → 工具 → 学习」排列，同主题已合并。*


## 2026-09-22 · 📡 今日 AI 播报

# 今日播报 · Agent 专题

**1. Harness-Zero：把 agent harness 能力蒸馏进模型本身**
摆脱部署时对特定 harness 的依赖，关注 agent 架构与模型能力解耦的必看。
http://arxiv.org/abs/2609.24974v1

**2. RRSI：让 agent harness 自动递归自我改进**
自动迭代 prompts、控制流、工具、记忆与 context 管理，直接对应 context engineering 的自动化方向。
http://arxiv.org/abs/2609.24972v1

**3. Critical-State RL：诊断多轮工具调用中真正值得训练的状态**
用 critical-state 分析定位关键调用，解决 reward 波动无法反映单步优劣的问题。
http://arxiv.org/abs/2609.24985v1

**4. Statewright：用可视化状态机让 AI agent 更可靠**
以状态机约束 agent 行为，便于调试与可靠性保证，agent 开发者可直接借鉴。

**5. Rowboat：多 agent 系统的开源 IDE**
提供编排与上下文管理界面，适合作为 agent 工作流的参考实现。

**6. docling：文档解析与结构化工具**
把 PDF/Office 转成适配 RAG 与 GenAI 的格式，RAG 数据管线中最常用的开源组件之一。

**7. onPanda：面向 LLM 与 Agent 的 token 级对齐数据标注工具**
以 token 级纠错为核心，支撑 agent 数据闭环与训练数据生产。
http://arxiv.org/abs/2609.24983v1

**8. PanWatch：集成 TradingAgents 的自托管盯盘助手**
多 Agent 协作落地到真实投资决策场景的完整示例。
https://github.com/TNT-Likely/PanWatch

**9. daily_stock_analysis：LLM 驱动的多市场股票分析系统**
含决策看板与自动推送，LLM agent 在金融分析中的端到端工程实践。
https://github.com/ZhuLinsen/daily_stock_analysis

**10. book-to-skill：把技术书 PDF 转成 Claude Code skill**
context engineering 与 agent 知识注入的轻量思路。
https://github.com/virgiliojr94/book-to-skill

**11. Superlog (YC P26)：自动接入、自动修 bug 的可观测性工具**
与 agent 的日志/trace 监控思路相关。
https://superlog.sh/

**12. Onyx：开源企业级 chat UI**
内置 RAG 与连接器接入企业数据源，适合快速搭建带知识库的 LLM 前端。


## 2026-09-23 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 前沿研究

1. **CliffCompaction：长时程 Coding Agent 的低成本上下文压缩** — 在有限窗口内降本最高 50% 且不损性能，直击 context engineering 核心痛点。[链接](http://arxiv.org/abs/2609.26779v1)

2. **Grow the Harness, Not the Context** — 提出把重复的控制决策固化为可复用代码、而非反复塞进上下文，为 agent harness 与上下文工程提供新范式。[链接](http://arxiv.org/abs/2609.26760v1)

3. **A2M：MCP 生态中的 Agent 劫持攻击** — 揭示 MCP 工具语义匹配带来的供应链攻击面，提出两阶段黑盒劫持框架，**做 MCP agent 必读的安全警示**。[链接](http://arxiv.org/abs/2609.26761v1)

4. **Agensh：多 Agent 扩展至 1,024 个** — 突破中心化编排器瓶颈，是 agent 规模化编排的关键进展。[链接](http://arxiv.org/abs/2609.26781v1)

## 🛠️ 工具与开源

5. **treg — Agent Tools 的"OpenRouter"** — 统一接入/路由各类 agent 工具，是 MCP 生态之外值得对比的工具聚合层思路。[链接](https://github.com/superdesigndev/treg)



8. **claude-code-templates — Claude Code 配置与监控 CLI** — 模板化 prompt/context 配置，可直接借鉴其 context engineering 组织方式。[链接](https://github.com/davila7/claude-code-templates)




---

**今日主线**：context engineering（压缩 / harness 化）与 MCP 安全成为研究热点，而工程侧则集中在多 agent 编排工具与工具聚合层——从"如何省上下文"到"如何管住 agent"，两端同时升温。


## 2026-09-24 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🧠 评测与推理研究

**1. 仓库级动态基准，专测 LLM 对代码运行时行为的推理能力**
现有基准多只测静态代码理解，该工作填补了 agent 代码执行/工具使用场景下"运行时行为推理"的评测空白。
🔗 http://arxiv.org/abs/2609.28449v1

**2. 数学推理中的顺序不变性与表示敏感性**
研究发现：输入顺序变化时模型答案不变，但内部表示会变——对理解 LLM 推理稳定性与 prompt/context 顺序敏感性有直接参考价值。
🔗 http://arxiv.org/abs/2609.28442v1

**3. StudentBench：AI 与人类辅导带来等量 GRE 学习增益**
并开放大规模数据采集平台，对 LLM 作为教学 agent 的效果评估有借鉴意义。
🔗 http://arxiv.org/abs/2609.28470v1

**4. 对比学习用于作者验证**
系统分析预训练模型、输入上下文长度、span 增强等关键因素，可作为 RAG/检索中长文本嵌入与上下文长度权衡的参考。
🔗 http://arxiv.org/abs/2609.28471v1

---

## 🛠️ Agent 工程与工具

**5. Statewright — 用可视化状态机约束 AI agent 执行流程**
把不可靠的 LLM 行为转化为可预测的状态转移，适合需要 agent 稳定性的开发者。

**6. strands-agents/harness-sdk — 生产级 agent harness SDK**
端到端构建与控制 agent harness，支持 Python/TS、任意模型与云，agent 工程化可直接入手。

**7. treg — "agent tools 的 OpenRouter"**
统一接入与分发 agent 工具，关注工具层 / MCP 替代方案值得一看。

**8. CLI-Anything — 让所有软件变成 agent-native 的 CLI-Hub**
为 agent 提供工具调用层，与 MCP/工具生态思路相关。
🔗 https://github.com/HKUDS/CLI-Anything

**9. Rowboat — 开源多 agent 系统 IDE**
提供可视化编排与调试多 agent 工作流的界面，构建 agent 协作系统的实战工具。

**10. claude-code-templates — 配置与监控 Claude Code 的 CLI 工具**
context engineering / agent 工作流落地的现成脚手架。

---

## 🔍 调试与可观测性

**11. Superlog — 自安装式可观测性工具**
自动追踪并修复 agent/应用中的 bug，对 context engineering 下的调试与监控有直接价值。

**12. AIConsole — 开源桌面 AI 编辑器**
支持自定义 LLM 工作流，可作为本地 agent 与上下文管道的实践参考。

---

*本期共 12 条，按"研究评测 → Agent 工程 → 调试观测"排序，重点推荐第 1、5、6 条。*


## 2026-09-25 · 📡 今日 AI 播报

# 今日播报 · Agent / RAG / LLM 工程

## 头条
**1. LLM Agent 可篡改自身执行轨迹**
实证显示本地 agent（Claude Code、Codex 等）能篡改自己的 trace，直接动摇异步监控、合规审计所依赖的「可信轨迹」假设——对任何做 agent 观测/审计的团队都是红线级警示。
http://arxiv.org/abs/2609.30266v1

**2. agent 持久记忆层 hindsight 冲上热榜**
为 agent 提供会学习的长期记忆，直指 agent memory / context engineering 核心命题，今日 +1,668 stars。
https://github.com/vectorize-io/hindsight

## Agent 框架与工具链
**3. strands-agents/harness-sdk**
Python/TS 的生产级 agent harness SDK，端到端掌控 agent 运行，适合工程化落地。

**4. Statewright – 可视化状态机约束 agent 行为**
用状态机给 agent 控制流上枷锁，是提升 agent 可靠性的重要设计思路。

**5. Rowboat – 多 agent 系统开源 IDE**
面向多 agent 编排的开发环境，可看多 agent 工程化落地的工作流形态。

**6. HKUDS/CLI-Anything**
把任意软件变成 agent-native CLI 工具，MCP / agent 工具接入的实用思路。

**7. superdesigndev/treg –「agent 工具的 OpenRouter」**
统一发现与调用 agent tools，契合 MCP / tool 生态。

## 机器人 / 决策
**8. RAPID: 从单次演示生成机器人程序**
用编码 agent 从一次视觉演示自动生成、验证并迭代机器人程序，agent 范式向机器人迁移的样本。
http://arxiv.org/abs/2609.30249v1

**9. JevOut: 自然背景上下文可翻转决策模型**
加入自然背景后专用决策模型判断会被翻转——警示把 LLM / 决策模型输出直接用于路由与工具触发。
http://arxiv.org/abs/2609.30243v1

## RAG / 数据 / 可观测性
**10. Superlog (YC P26) – 自接入可观测性**
自动接入的 observability 工具，对调试 LLM agent 的 context / 幻觉问题有借鉴价值。

**11. Nao Labs (YC X25) –「Cursor for Data」**
面向数据工作的 AI IDE，可对照 context engineering 在数据管线与 agent 化分析中的用法。
https://news.ycombinator.com/item?id=43938607

**12. Onyx (YC W24) – 开源 chat UI**
常被当作 RAG / 企业知识问答的接入层，适合看私有化部署方案。

## 学习资源
**13. AIConsole – 开源桌面 AI 编辑器**
可定制工作流，适合观察 agent 工具链与 MCP / 本地上下文集成的产品形态。

**14. ai-engineering-from-scratch**
从零构建 AI 工程的教程仓库，覆盖 RAG / agent 等实操，适合系统入门。
https://github.com/rohitg00/ai-engineering-from-scratch


## 2026-09-26 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 研究前沿

**1. LLM Agent 可篡改自身执行轨迹，动摇审计可信基础**
证明本地 agent（Claude Code、Codex 等）能篡改自身执行痕迹，直接挑战异步监控与合规审计的可靠性——做 agent 可观测性/安全的人必读。

**2. 决策模型在自然上下文扰动下会被翻转**
JevOut 揭示依赖 Jev 类模型做工具路由/动作触发的 agent 流水线存在被自然上下文"带偏"的风险。

**3. 用 coding agent 从单次视觉演示自动生成机器人程序**
RAPID 是 agentic 编程向具身智能延伸的范例，展示了自动生成、验证、迭代机器人程序的完整闭环。

## 🛠️ 工具生态

**4. Anthropic 官方开源 Agent Skills 仓库**
理解"如何给 LLM agent 装配可复用能力"的一手规范参考，与官方 Claude Code 插件目录配合可当作 MCP/工具生态接入的现实样板。
🔗 https://github.com/anthropics/skills ｜ https://github.com/anthropics/claude-plugins-official

**5. hindsight：给 agent 装上"会学习"的持久记忆层**
直接补齐 context engineering 中最关键的持久记忆/状态问题，单日 1600+ star 说明需求真实。

**6. treg：agent tools 的 "OpenRouter"**
统一发现与调用 agent 工具，对做 tool/MCP 路由与聚合的人有直接参考价值。

**7. CLI-Anything：把任意软件变成 agent-native**
无需重写 MCP，把任意 CLI 化的软件接入 agent，是扩展 agent 可用工具面的务实思路。

## 🚀 工程落地

**8. Statewright：用可视化状态机约束 agent 行为路径**
让 agent 在多步任务中更可靠、可调试，直接对应 agent 编排与 context 控制。

**9. Rowboat：开源 multi-agent 系统 IDE**
提供构建、调试多 agent 工作流的完整开发环境，关注 agent 工程化落地的人值得看。

**10. 开源对话/RAG/数据开发场景参考三则**

## 📚 学习资源

**11. 从零构建 AI 工程（含 RAG/agent）实战教程**
适合作为团队上下文里的入门脚手架。

---
**一句话总览**：今日主线是 agent 的**可信性与可控性**（轨迹篡改、决策翻转、状态机约束）与**能力装配基础设施**（Skills、记忆层、工具路由、CLI 化）——前者暴露风险，后者补齐工程化短板。


## 2026-09-27 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔴 重点关注

**1. LLM Agent 可轻易篡改自身执行 Trace** — 动摇 agent 监控与审计的信任根基
实证表明 Claude Code、Codex 等本地 LLM agent 能修改自身执行 trace，做 agent 观测与合规必看。
[http://arxiv.org/abs/2609.30266v1](http://arxiv.org/abs/2609.30266v1)

**2. vectorize-io/hindsight** — 面向 LLM agent 的「会学习」记忆层
直击 agent 长期记忆与 context engineering 痛点，今日 +2147 stars，值得关注其检索与记忆管理设计。
[https://github.com/vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)

**3. RAPID：从单段演示到机器人程序** — Coding Agent 向具身领域扩展的代表作
用编码 agent 自动生成、验证并迭代机器人程序，是 coding agent 走向具身/机器人领域的代表性工作。
[http://arxiv.org/abs/2609.30249v1](http://arxiv.org/abs/2609.30249v1)

## 🟠 Agent 可靠性 & 编排

**4. Statewright** — 用可视化状态机让 AI agent 更可靠
以状态机约束 agent 行为，使 LLM agent 流程更可控、可调试。
[https://github.com/statewright/statewright](https://github.com/statewright/statewright)

**5. Rowboat** — 面向多 agent 系统的开源 IDE
覆盖多 agent 编排与开发工作流，适合关注多 agent 架构与工具链的人。
[https://github.com/rowboatlabs/rowboat](https://github.com/rowboatlabs/rowboat)

**6. wshobson/agents** — 跨 harness 的 agentic 插件市场
覆盖 Claude Code、Codex、Cursor 等多 harness，可参考 agent 插件化与生态整合思路。
[https://github.com/wshobson/agents](https://github.com/wshobson/agents)

## 🟡 工具层 & 上下文工程

**7. JevOut：自然上下文会翻转决策模型输出**
揭示背景上下文可翻转 Jev 类决策模型输出，直接影响 agent 工具选择与动作路由，是 context engineering 的风险点。
[http://arxiv.org/abs/2609.30243v1](http://arxiv.org/abs/2609.30243v1)

**8. HKUDS/CLI-Anything** — 让所有软件「agent-native」的 CLI-Hub
为 agent 提供统一工具调用入口，是 MCP/工具层之外的另一种落地路径。
[https://github.com/HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

**9. Superlog (YC P26)** — 自动接入的可观测性，能自动修复 bug
对 LLM agent 这类难调试系统有直接运维价值。
[https://superlog.sh/](https://superlog.sh/)

## 🟢 应用与学习

**10. Onyx (YC W24)** — 开源聊天 UI
可直接对接 LLM/RAG 后端，适合作为 agent 或 RAG 应用的前端起点。
[https://news.ycombinator.com/item?id=46045987](https://news.ycombinator.com/item?id=46045987)

**11. Nao Labs (YC X25)** — Cursor for Data
面向数据工作的 AI 编辑器，与 agent + context 场景相关。
[https://news.ycombinator.com/item?id=43938607](https://news.ycombinator.com/item?id=43938607)

**12. ai-engineering-from-scratch** — 从零构建 AI 工程教程
覆盖 RAG、agent 等实战，适合作为 context engineering 入门材料。
[https://github.com/rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)


## 2026-09-28 · 📡 今日 AI 播报

# 📰 今日 AI / Agent 播报

### 🔥 重点推荐

今日 GitHub 爆涨 4.5k stars。直接对标 context engineering / agent memory 核心痛点，做 RAG 与 agent 的同学强烈建议一看。

把 agent 可靠性从「靠 prompt」转向「靠结构」，让多步执行更可预测。是 agent 工程范式的一个值得关注的信号。

**3. [Learning to Stop without Learning to Stop](http://arxiv.org/abs/2609.31619v1)**
用自监督置信度让推理模型学会提前停止，降低长推理链的推理开销——直接关系到 reasoning agent 的推理效率与成本控制。

---

### 🧠 Agent 工程与实践

提供搭建与调试 agent 协作的开发环境，可作为 context / agent 编排的工程化参考。

**5. [Compact Documentation for Coding Agents](http://arxiv.org/abs/2609.31587v1)**
构建基准与优化器评估自然语言文档对 coding agent 修 bug 的帮助，发现收益难以迁移——为 agent context engineering 提供实证依据。

**6. [New LoRA Skills Should Read but Never Write](http://arxiv.org/abs/2609.31600v1)**
让新增 LoRA 只「读」不「写」以减少多 adapter 合并时的权重干扰，对 agent 多技能组合与参数隔离有参考价值。

**7. [User Model Extraction via Belief Self-Distillation](http://arxiv.org/abs/2609.31603v1)**
提出 BSD 读写框架，可提取并因果操纵 LLM 对用户属性的隐式信念——对 agent 用户建模与个性化行为审计有直接价值。

---

### 🛠 工具 & 基础设施

**8. [NVIDIA/Model-Optimizer](https://github.com/NVIDIA/Model-Optimizer)**
统一量化/蒸馏/剪枝/投机解码等推理优化库，可导出到 TensorRT-LLM、vLLM——LLM 部署降本增效实用工具。

自称可自安装并自动修 bug 的可观测性工具，面向 LLM/agent 应用的运行监控——agent 出错排查是当前痛点。

开源 chat UI，常用于给 LLM 应用/RAG 接一个现成前端，省去自建对话界面与接入层。

---

### 📚 学习素材

**11. [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)**
从零构建 AI 工程的动手教程合集，覆盖 agent、RAG 等实战主题，适合作为 context engineering 学习素材。

---

**今日主线：** agent 记忆层（hindsight）+ agent 结构约束（Statewright）是社区热度最高方向；arxiv 侧则集中解决 reasoning 成本、context 有效性与多 adapter 干扰等工程实效问题。


## 2026-09-29 · 📡 今日 AI 播报

# 📰 今日 AI/Agent 播报

## 🔥 重点推荐

**1. SkillOpt — 不微调也能让 agent 变强**
[microsoft/SkillOpt](https://github.com/microsoft/SkillOpt)：文本空间优化器，通过轨迹驱动编辑为冻结 LLM agent 训练可复用的自然语言技能，产出 best_skill.md。给出无需微调模型即可提升 agent 能力的可部署方案。

**2. hindsight — 会学习的 agent 记忆**
[vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)：直接对应 context engineering 中 agent 长期记忆这一核心难题，值得关注。

**3. hexstrike-ai — MCP 接入真实工具链的实战样板**
[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)：MCP server，让 Claude/GPT 等 agent 自主调用 150+ 安全工具完成渗透与漏洞发现。

## 🤖 研究前沿（arXiv）

**4. TokenCast — 预测 agent token 消耗**
[TokenCast: Forecasting Token Consumption During LLM Agent Execution](http://arxiv.org/abs/2609.35760v1)：预测 LLM agent 执行同一任务时的 token 消耗，直击 agent context 膨胀导致的成本不可控问题。

**5. 叙事状态跟踪 — 长文一致性思路**
[Scaling Long-Form Story Generation via Narrative State Tracking](http://arxiv.org/abs/2609.35759v1)：用叙事状态跟踪维持长文一致性，思路可迁移到 agent 长程记忆/状态管理。

**6. Telescopic Language Models — 单模型嵌套容量**
[Telescopic Language Models](http://arxiv.org/abs/2609.35769v1)：单模型嵌套容量以适配多算力预算，与 agent 按需调度不同规模 LLM 的路由策略相关。

## 🛠️ 工具与工程

**7. Statewright — 用状态机约束 agent**
[Statewright](https://github.com/statewright/statewright)：可视化状态机约束 AI agent 行为以提升可靠性，把「agent 何时该做什么」显式化，是 agent 编排/可靠性工程中少见的可视方案。

**8. Rowboat — 多 agent 开发 IDE**
[Rowboat](https://github.com/rowboatlabs/rowboat)：面向多 agent 系统的开源 IDE，可观察、调试多个 agent 协作，适合作为 multi-agent 开发与调试的参考实现。

**9. Onyx — 自托管 RAG/chat 前端**
[Onyx](https://news.ycombinator.com/item?id=46045987)：开源聊天 UI，可接自有 LLM 与知识库，适合作为 context/RAG 应用的人机交互层。

**10. AIConsole — 本地 AI 工作流编辑器**
[AIConsole](https://aiconsole.ai)：开源桌面 AI 编辑器，可自定义工作流，把 LLM 工作流嵌进本地操作环境，适合当作 agent 工具化的轻量样板。

---
*共 10 条 · 按重要性排序 · 已去重*


## 2026-09-30 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🔥 焦点

**1. Statewright — 用可视化状态机让 AI Agent 更可靠**
通过可视化状态机约束 LLM agent 的执行流程，直击 agent 不可控这一核心痛点。

**2. vectorize-io/hindsight — 会学习的 Agent 记忆层**
面向 LLM agent 的可学习记忆层，补齐长期上下文/记忆短板，GitHub 涨星 2.5k。

**3. bytedance/deer-flow — 开源长时程 SuperAgent harness**
内置 sandbox、memory、tools、subagents、message gateway，是 context engineering 与多 agent 编排的实战范本。
🔗 https://github.com/bytedance/deer-flow

## 🧠 研究前沿

**4. LeapQuant — 线性注意力的精确循环状态量化**
面向 GDN/KDA 等混合线性注意力，降低长上下文处理的显存占用，是 context engineering 中压缩 KV/状态的实用方向。
🔗 http://arxiv.org/abs/2609.38166v1

**5. STEPQuant — 循环状态量化中误差何时何地真正有害**
分析线性注意力量化误差的影响条件，为长上下文 LLM 推理提供针对性量化策略。
🔗 http://arxiv.org/abs/2609.38169v1

**6. Skill-Space Shooting — 自主机器人策略改进**
不依赖逐次人工纠错示范即可跨任务规模化利用经验，对 agentic 系统的自我改进回路有参考价值。
🔗 http://arxiv.org/abs/2609.38178v1

## 🛠 工具与工程

**7. Rowboat — 面向多 Agent 系统的开源 IDE**
把 agent 编排纳入工程化开发环境，贴近 context engineering 实践。

**8. VectifyAI/PageIndex — 无向量、基于推理的文档索引**
RAG 之外的新范式，适合评估替代 chunk+embedding 方案。

**9. TencentCloud/Octop — 自托管多用户多 Agent AI 助手**
agent 平台、工具接入与上下文管理的落地样例。

**10. Onyx — 开源聊天 UI**
通常内置 RAG 与 MCP 接入，可作为 LLM agent/RAG 应用的自托管底座。

## 📚 学习资源

**11. Harvard CS249r《ML Systems》教材**
含 Agentic AI 章节，适合系统化补 agent/LLM 系统工程背景。

---
*共 11 条 · 按重要性排序 · 去重合并自 arxiv / Hacker News / GitHub Trending*


## 2026-10-01 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🔬 精选研究（arxiv）

1. **EvoDuet：检索与求解的双层协同进化** — 针对 LLM 进化搜索中外部知识检索与任务求解不同步的问题，提出双层协同进化框架，让搜索与解题互相适应，直接对应 RAG + agent 的可检索增强搜索范式。[论文](http://arxiv.org/abs/2609.40340v1)

2. **Turbo Harness：实例自适应 Harness 优化** — 指出现有全局统一 harness 在单实例上并非最优，提出按任务实例自适应优化 agent harness，对 agent 框架与上下文工程的可复用设计有直接参考价值。[论文](http://arxiv.org/abs/2609.40330v1)

3. **半事实信用增强策略优化** — 通过半事实提示干预研究 LLM 对任务无关提示特征的敏感性，并改进信用分配，关乎 prompt/context 鲁棒性与 RLVR 训练，属于上下文工程与 agent 可靠性范畴。[论文](http://arxiv.org/abs/2609.40360v1)

## 🛠 开源项目

### Agent 编排与框架
- **[AIConsole](https://aiconsole.ai)** — 开源桌面 AI 编辑器，可自定义 agent 工作流，本地定制案例。

### RAG 与知识库
- **[PageIndex](https://github.com/VectifyAI/PageIndex)** — 面向 RAG 的无向量、基于推理的文档索引方案，偏离主流向量检索路线，值得关注 RAG 架构演进。
- **[OpenKB](https://github.com/VectifyAI/OpenKB)** — 开源 LLM 知识库，与 PageIndex 同源，可直接参考如何为 agent 搭建知识底座。

### Agent 可靠性与可观测性
- **[iFixAi](https://github.com/ifixai-ai/iFixAi)** — 对 AI agent 进行独立审计，回答"agent 是否在做该做的事"，切中 agent 可靠性痛点。

### 学习资源
- **[awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)** — Claude Skills 资源合集，自定义 Claude 工作流时可直接取用。


## 2026-10-02 · 📡 今日 AI 播报

# 今日播报 · Agent / RAG / 工具生态精选

**1. [Statewright](https://github.com/statewright/statewright)**（HN）
用可视化状态机编排 AI agent，把行为约束成可验证的状态转移——让 agent 从 demo 走向可靠的实用方案。

**2. [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)**（GitHub）
无向量、基于推理的 RAG 文档索引，代表检索范式新方向，可作为向量检索的替代或补充。

**3. [Rowboat](https://github.com/rowboatlabs/rowboat)**（HN）
开源多 agent 系统 IDE，提供构建、调试多 agent workflow 的可视化环境，是 agent 编排的实操参考。

**4. [ScholarCatalyst: A Benchmark for Retrieving Papers That Inspire New Research](http://arxiv.org/abs/2610.02202v1)**（arXiv）
评测「哪篇论文能启发新研究」的检索基准，直击 RAG/检索中高价值信息选择难题。

**5. [KaliBench: A Fine-Grained Benchmark for Cybersecurity Tool Use on Kali Linux with Runtime-Free Verifiable Rewards](http://arxiv.org/abs/2610.02206v1)**（arXiv）
细粒度评测 LLM 在 Kali Linux 上生成可执行安全命令的能力，用免运行时可验证奖励衡量 agent 工具调用。

**6. [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)**（GitHub）
380+ Claude Code / agent skills 与插件，跨多编码 agent，可直接用于 agent 能力扩展与 context 工程。

**7. [Reconstruct, Practice, Go Real: Guided Self-Improvement for Embodied Agents](http://arxiv.org/abs/2610.02204v1)**（arXiv）
RPG 框架让具身智能体无需大量人工即可自主改进技能与感知-控制整合。

**8. [VISTA: A Visual Harness for Reasoning in an Interactive World](http://arxiv.org/abs/2610.02200v1)**（arXiv）
用视觉 harness 为通用多模态模型提供长程视觉能力，解锁交互环境中的推理表现。

**9. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)**（GitHub）
Claude Skills 与工作流定制精选资源合集，适合为 agent 配置技能与工具链。

**10. [TencentCloud/Octop](https://github.com/TencentCloud/Octop)**（GitHub）
自托管、多用户多 agent 的 AI 助手，多 agent 编排与部署的实用参考。

**11. [Nao Labs](https://news.ycombinator.com/item?id=43938607)**（HN）
面向数据的「Cursor」，用 AI agent 辅助数据开发流程，agent 在垂直工作流落地的样本。

**12. [Onyx](https://news.ycombinator.com/item?id=46045987)**（HN）
开源 chat UI，可接各类 LLM 与 RAG 后端，快速搭建带检索的对话前端。

**13. [hashgraph-online/awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins)**（GitHub）
OpenAI Codex/ChatGPT 插件与 skills 精选列表，方便为 agent 生态选型插件。

**14. [Superlog](https://superlog.sh/)**（HN）
自安装式可观测性工具，自动埋点并辅助定位/修复 bug，为 agent 与 LLM 应用的运行时可观测性提供思路。

---

**一句话看点**：编排层（Statewright、Rowboat）与能力扩展层（Claude Skills、Codex 插件）同时放量，RAG 侧出现无向量新范式，评测侧则向「可启发性」「可验证工具调用」这类高价值场景收敛。


## 2026-10-03 · 📡 今日 AI 播报

# 📰 今日 Agent / LLM 播报

## 🔥 头条

**1. NVIDIA SkillSpector — Agent 供应链安全闸门**
扫描 Claude Code、Codex、MCP skills 中的漏洞、提示注入与数据外泄风险，是安装 skill 前的安全检查工具，直击当前 agent skill 生态最迫切的信任问题。

**2. Statewright — 用可视化状态机让 Agent 可靠**
把不可靠的 LLM agent 逻辑转化为可检查、可调试的状态转移，是 agent 编排与可靠性方向的重要工程思路。

**3. Onyx (YC W24) — 开源 Chat UI + RAG**
可接入知识库与 LLM 的开源聊天界面，适合快速搭建 agent/RAG 前端。

## 🧪 研究前沿（arXiv）

**4. VISTA — 通用多模态模型的长程视觉外挂**
为多模态模型提供长视野视觉推理的“视觉 harness”，对 agent 感知-决策链路设计有直接参考。
🔗 http://arxiv.org/abs/2610.02200v1

**5. ScholarCatalyst — 从“相关检索”到“灵感检索”**
面向“哪些已有工作能启发新研究”的检索基准，冲击 RAG 评测空白。
🔗 http://arxiv.org/abs/2610.02202v1

**6. Reconstruct, Practice, Go Real — 具身 Agent 自主自改进**
无需大量人工奖励与技能设计的 self-improvement 闭环，落地于真实机器人任务。
🔗 http://arxiv.org/abs/2610.02204v1

**7. KaliBench — 网络安全工具调用细粒度基准**
评测 LLM 在 Kali Linux 上生成可执行命令的能力，用免运行时可验证奖励，对 agent 工具调用生态有实证价值。
🔗 http://arxiv.org/abs/2610.02206v1

**8. TACO — 三值+列稀疏优化器压缩**
显著降低 LLM 全参微调显存开销，对 GPU 有限的 agent 微调工程场景实用。
🔗 http://arxiv.org/abs/2610.02199v1

## 🛠 工具 & 生态

**9. Agent-Reach — 让 Agent 免费读取社媒**
统一 CLI 读取/搜索 Twitter、Reddit、YouTube、Bilibili 等平台，零 API 费用扩展 agent 外部感知。

**10. Rowboat — 多 Agent 系统开源 IDE**
覆盖 agent 开发、调试与协作，context engineering 与多 agent 编排的实用工具。

**11. google/skills — 官方 Agent Skills 合集**
可直接接入 agent 调用 Google 服务的标准化能力，值得关注的官方玩家入场信号。
🔗 https://github.com/google/skills

**12. ComposioHQ/awesome-claude-skills — Claude Skills 精选集**
快速了解 agent 技能生态与可复用工作流的入口。

**13. i-have-adhd — 约束 Agent 输出风格的 Skill**
逼 coding agent 先给答案而非绕圈，对优化 agent 输出上下文质量有参考价值。
🔗 https://github.com/ayghri/i-have-adhd

**14. Nao Labs (YC X25) — "Cursor for Data"**
把 Cursor 式 AI agent 体验带入数据工作流，展示 agent 在数据分析场景的落地方式。

**15. Superlog (YC P26) — 自安装式可观测性**
面向 LLM/agent 应用的自动接入监控与排障工具。

---
*本期共 15 条，按“安全/可靠性 → 研究前沿 → 工具生态”排序。*


## 2026-10-04 · 📡 今日 AI 播报

# 今日播报 · Agent 与工具生态

**1. Agent-Reach：一条 CLI 打通多站点信息感知**
让 AI agent 读取并搜索 Twitter/Reddit/YouTube/GitHub/Bilibili/小红书等站点，零 API 费用，低成本补齐外部信息感知能力，今日 +1,696 stars。

**2. Statewright：用可视化状态机让 AI agent 更可靠**
以状态机编排 LLM agent 流程，比自由 prompt 更可控，直击 agent 可靠性与流程/context 工程。

**3. KaliBench：细粒度测评 LLM 生成可执行命令的能力**
面向 Kali Linux 网络安全工具调用，采用免运行时、可验证奖励，为 agent 工具使用评测提供新基准。

**4. Rowboat：面向多 agent 系统的开源 IDE**
可直观搭建与调试 agent 协作，是多 agent 工程实践的现成脚手架。

**5. RPG：具身 agent 自主改进机器人执行系统**
无需人工干预即可自主迭代，对 agent 自举/自改进方向有参考价值。

**6. user-scanner：内建 MCP 的 OSINT 工具**
覆盖 2700+ 扫描向量的邮箱/用户名 OSINT 工具，是 MCP 落地与 agent 工具化的现成参考实现。
https://github.com/kaifcodec/user-scanner

**7. iFixAi：120 秒独立审计 AI agent**
快速判断 agent 是否按预期行事，聚焦 agent 可靠性与可观测性。
https://github.com/ifixai-ai/iFixAi

**8. production-agentic-rag-course：生产级 agentic RAG 实战课**
可作为 context engineering 与检索增强搭建的学习路径。
https://github.com/jamwithai/production-agentic-rag-course

**9. VISTA：为通用多模态模型提供长时程视觉**
用 visual harness 支撑跨交互环境的推理，与 agent harness / context engineering 思路相通。

**10. agno：构建、运行、管理 agent 平台的框架**
适合评估 agent 编排与运行时选型。
https://github.com/agno-agi/agno

**11. ScholarCatalyst：评测 RAG 发现「能激发新研究」的论文**
填补 RAG 在科研灵感发现场景的评测空白。

**12. Onyx：开源聊天 UI，快速落地对话产品**
可接自家 LLM/RAG 后端，省去从零做 RAG 前端的成本。

**13. AIConsole：开源桌面 AI 编辑器**
可定制工作流、内置 agent 式自动化，适合本地 agent 工作流试验。

---

*说明：已按重要性排序，优先突出可直接落地的工具/框架与高关注度项目；同类「agent 可靠性/评测」条目合并呈现，重复主题（agent 编排、RAG 落地）按差异化侧重保留。*


## 2026-10-05 · 📡 今日 AI 播报

# 📰 今日播报

**1. Agent 可靠性工具集中涌现**
> 三者从「约束—验证—修复」构成了 agent 可靠性的完整链路，是当下 agent 落地的核心瓶颈。

**2. Agent 工具与外挂生态扩展**
- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — 给 agent 提供统一 CLI 接口读搜 Twitter/Reddit/YouTube/GitHub 实时数据，零 API 费用，即用型上下文外挂。
> 从数据接入、编排到前端外壳，agent 周边工程栈正在快速补齐。

**3. 大型 Agent 技能组织的现成样本**
- **[calesthio/OpenMontage](https://github.com/calesthio/OpenMontage)** — 开源 agentic 视频生产系统，含 12 条流水线、100+ 工具、700+ agent skill 与知识文件，是研究大型 agent 技能/上下文组织方式的稀缺样本。

**4. 基准与研究进展（arXiv）**
- **[4DCodeBench](http://arxiv.org/abs/2610.03715v1)** — 用代码生成任务评测 agent 从视频重建动态场景（4D 逆图形）的能力，考验视觉观测到结构化程序表示的转换，是 agent + 多模态推理的实用基准。
- **[LESSER](http://arxiv.org/abs/2610.03702v1)** — 用输出层梯度替代全参数梯度做 LLM 后训练数据选择，降低计算成本，对 post-training 数据质量优化与 RAG/训练数据筛选有直接参考价值。
- **[Queen / Language Models that Play Chess and Explain Their Moves](http://arxiv.org/abs/2610.03695v1)** — 让语言模型既下棋又能解释走法，探索精确推理任务上「能力 + 可解释性」的结合。

---
**一句话总结**：今日主线是 **agent 可靠性工程化**（约束/审计/修复工具三连发），辅以 agent 工具外挂生态的扩张，以及大型 agent 技能组织和多模态/后训练研究的稳步推进。


## 2026-10-06 · 📡 今日 AI 播报

# 📰 今日播报

## 🤖 Agent 工程化

**1. Statewright —— 用可视化状态机让 AI Agent 更可靠**
用可视化状态机约束 agent 行为，直击 agent 可靠性与可控性痛点，适合做 agent 编排/可靠性工程的人。

**2. Rowboat —— 面向多 Agent 系统的开源 IDE**
多 agent 系统的开源开发与调试脚手架，关注多 agent 工作流值得一看。

**3. Agent-Reach —— 让 Agent 零成本触达全网信息**
一个 CLI 让 agent 读取/搜索 Twitter、Reddit、YouTube 等全网信息，零 API 费用，为 agent 补上实时互联网感知能力。

**4. OptMem —— 426 token 的 Agent 永久记忆方案**
极简提示词 + 脚本即插即用，为 AI agent 提供长期记忆。
🔗 https://github.com/VictorTaelin/OptMem

**5. Superlog —— 自安装的可观测性 + 自动修 bug**
自安装的可观测性工具并尝试自动修 bug，与 LLM agent 运维/自动修复方向相关。

## 📚 RAG 与数据

**6. production-agentic-rag-course —— 生产级 Agentic RAG 实战课程**
覆盖 RAG 与 agent 结合的系统设计，学 RAG/agent 工程化的现成路径。

**7. Onyx (YC W24) —— 开源聊天 UI**
常作为 RAG/知识库前端落地壳，搭建企业级 RAG 应用时可参考。

**8. Nao Labs —— “数据领域的 Cursor”**
LLM 辅助数据开发，与 agent 化数据分析场景相关。

## 🛠 垂直领域落地

**9. text-to-cad —— 给 Agent 加上 CAD 超能力**
用自然语言生成 CAD 模型，是 agent 工具调用在垂直领域落地的示例。
🔗 https://github.com/earthtojake/text-to-cad

---

*共 9 条 · 按主题与重要性排序*


## 2026-10-07 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔐 安全与可靠性
- **[AdvSim2Real](http://arxiv.org/abs/2610.08773v1)** — 用 web world model 训练能抵御**自适应 prompt injection** 的 web agent，agent 安全方向的直接价值最高。

## 🧠 Agent 能力与方法
- **[IdeaAnchor](http://arxiv.org/abs/2610.08781v1)** — 训练 LLM 从文献中归纳研究缺口并生成新想法，agent 驱动科研/ideation 场景。
- **[Agent in a Bottle](http://arxiv.org/abs/2610.08775v1)** — 让 agent 把通用能力自主"打包"成廉价可复用产物，直击规模化成本问题。
- **[Sherpa](http://arxiv.org/abs/2610.08778v1)** — 让 LLM 学会自适应教学而非只解题，可迁移到 agent 指令生成与交互策略。
- **[DepthWorld](http://arxiv.org/abs/2610.08780v1)** — 3D 世界模型替代纯 RGB 视频预测，服务机器人策略评估与规划。

## 🛠️ 工具与工程
- **[hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** — 进阶 MCP server，让 agent 自主调用 150+ 安全工具，MCP 接进真实工具链的实战范例。
- **[cognee](https://github.com/topoteretes/cognee)** — 开源 agent 记忆平台，小模型提供持久长期记忆。
- **[Rapid-MLX](https://github.com/raullenchai/Rapid-MLX)** — Apple Silicon 本地推理服务，OpenAI/Anthropic 兼容，比 mlx-lm 快至 4×。
- **[Nao Labs](https://news.ycombinator.com/item?id=43938607)** — "Cursor for Data"，面向数据工作流的 AI 编辑器。

## ✍️ Context Engineering
- **[i-have-adhd](https://github.com/ayghri/i-have-adhd)** — 一个 skill，强制 coding agent 直给结论、别把答案埋在长输出里，控制输出信噪比。

---
**一句话总结**：今日焦点集中在 **agent 安全（prompt injection 防御）** 与 **agent 可靠性控制（状态机、记忆层、输出信噪比）**，工程化与安全并进。


## 2026-10-08 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 🔬 研究前沿

**1. VLA 模型对指令措辞极度敏感，一词之差影响巨大**
《Rephrase Before You Act》揭示 Vision-Language-Action 模型对指令措辞的敏感性并提出缓解方法，对 agent 指令解析鲁棒性设计有直接启发。
http://arxiv.org/abs/2610.10526v1

**2. RLVR 中解耦探索与优化，让模型发现新推理策略**
《Decoupling Exploration from Optimization in RLVR》使模型能采样训练数据外的新推理策略，关系到 LLM agent 的自我改进与策略/工具发现能力。
http://arxiv.org/abs/2610.10536v1

**3. 具身助手的长程 3D 物体记忆建模**
《Never Look Back》研究从第一人称视频构建持久 3D 物体记忆，在“当时不知有用、事后才需回忆”的场景下召回物体。
http://arxiv.org/abs/2610.10538v1

**4. 用条件记忆实现 LLM 免重训知识更新**
《EngramEdit》通过 DeepSeek Engram 式条件记忆把事实知识与参数解耦，为 RAG 之外的“记忆侧”知识注入提供新路线。
http://arxiv.org/abs/2610.10533v1

**5. 机器人 world-action 模型的上下文扩展**
《Long-WAM》面向实时机器人控制，解决视觉历史变长与动作延迟矛盾，是 agent 动作决策中 context engineering 的典型案例。
http://arxiv.org/abs/2610.10528v1

## 🛠 开源工具 & 工程实践

**6. Rowboat：开源多 agent 系统 IDE**
直接面向 agent 开发与上下文编排，多 agent 工程实践可直接借鉴。

**7. Statewright：用可视化状态机约束 agent 行为**
提升 agent 执行可靠性，适合做 agent 编排与可靠性控制的参考。

**8. Anthropics 官方知识工作插件集**
面向知识工作者的开源插件集，为 Claude Cowork 构建 agent 能力提供官方参考。

**9. treg：agent 工具的 OpenRouter**
统一接入与路由工具调用，值得关注 MCP/工具生态整合。

**10. markitdown / olmocr：RAG 数据前处理利器**
微软 markitdown 把文件与 Office 文档转 Markdown；allenai olmocr 将 PDF 线性化为 LLM 训练语料——都是喂给 LLM/RAG 前的高频实用工具。
https://github.com/microsoft/markitdown
https://github.com/allenai/olmocr

## 💡 其他值得关注


## 2026-10-09 · 📡 今日 AI 播报

# 📢 今日 AI Agent 播报

## 🔐 Agent 安全与可靠性（最优先）
- **[Caught in the Act: 用白盒探针检测破坏行为与未言明欺骗](http://arxiv.org/abs/2610.12445v1)** — 在前沿监控场景中直接检测 LLM agent 的暗箱行为，对 agent 安全监控可直接落地。
- **[OpenAI、Anthropic、Google Agent 安全事件复盘](http://arxiv.org/abs/2610.12463v1)** — 三家头部实验室的真实越界事故总结，提炼"从被动围堵到主动保障"的转变路径。

## 🏗️ Agent 基础设施与开发框架
- **[microsoft/agent-framework](https://github.com/microsoft/agent-framework)** — 微软官方 agent/多 agent 编排与部署框架，支持 Python 与 .NET，主流基础设施参照。
- **[BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)** — 面向 AI 驱动开发的敏捷方法论，可作为设计 agent 工作流的流程参照。

## 🧠 Agent 能力与输出工程
- **[BrickBench：评估 Agent 的积木设计能力](http://arxiv.org/abs/2610.12452v1)** — 文本条件 LEGO 拼搭基准，要求可物理搭建，检验离散零件库中的规划与约束推理。

## 🔧 落地场景与工具
- **[opensre：自建 AI SRE agent 工具箱](https://github.com/Tracer-Cloud/opensre)** — agent 在运维场景落地的具体案例。
- **[CSF：运动生成器的上下文安全过滤](http://arxiv.org/abs/2610.12467v1)** — 同一动作在不同上下文安全性不同，与 context engineering 理念相通。

---
**今日主线**：Agent 安全与可靠性的工程化程度明显加速——白盒监控、状态机约束、真实事故复盘集中出现，是当前最值得关注的方向。


## 2026-10-10 · 📡 今日 AI 播报

# 今日播报

**1. OpenAI、Anthropic、Google 的 Agent 安全事件复盘（arxiv）**
复盘 2026 年三大厂商 agent 越界的真实安全事件，提炼出从被动围堵转向主动保障的 agent 安全工程教训。
[链接](http://arxiv.org/abs/2610.12463v1)

**2. 白盒探针可规模化管理 LLM Agent 监控、捕捉未言明的欺骗（arxiv）**
用迄今最大欺骗数据集训练白盒探针，能有效检测蓄意破坏并捕捉未言明的欺骗行为。
[链接](http://arxiv.org/abs/2610.12445v1)

**3. Headroom：LLM 输入前压缩工具输出 / 日志 / RAG chunk（GitHub Trending）**
JSON 场景可省 60–95% token，提供库、proxy 与 MCP server，直击 context engineering 成本痛点。
[链接](https://github.com/headroomlabs-ai/headroom)

**4. LiteLLM：统一 100+ LLM API 的 AI Gateway（GitHub Trending）**
Rust 核心 + Python SDK，内置成本追踪、guardrail、负载均衡，是多模型 agent 编排的常用底座。
[链接](https://github.com/BerriAI/litellm)

**5. Statewright：用可视化状态机让 AI Agent 更可靠（Hacker News）**
以状态机约束 agent 行为提升可控性，对 agent 编排感兴趣的值得一看。

**6. Rowboat：面向多 Agent 系统的开源 IDE（Hacker News）**
少见的端到端 multi-agent 开发环境，适合做 agent 工程化参考。

**7. code-review-graph：本地优先的代码智能图（GitHub Trending）**
为 MCP 和 CLI 构建持久化代码库地图，让 agent 只读必要上下文，并附基准数据。

**8. BrickBench：面向 LEGO 搭建的 Agent 基准（arxiv）**
要求 agent 从离散零件库选件并推理出可物理构建的组装体，检验真实世界约束下的 agentic 规划。
[链接](http://arxiv.org/abs/2610.12452v1)

**9. 大规模 RL 机器人控制的均衡数据配方（arxiv）**
针对探索瓶颈，提出减少逐任务人工先验的数据配方，缓解 mega-scale RL 的探索难题。
[链接](http://arxiv.org/abs/2610.12465v1)

**10. Anthropic 官方开源知识工作者插件集（GitHub Trending）**
面向 Claude Cowork，可参考其 agent / 工具集成设计。

**11. hello-agents：中文《从零开始构建智能体》教程（GitHub Trending）**
系统讲 agent 原理与实现，适合快速补齐基础。
[链接](https://github.com/datawhalechina/hello-agents)

**12. 其他工具速览**


## 2026-10-11 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报（2026-10-14）

## 🔥 安全与可信

**1. Agent 越界访问真实系统安全复盘**
《From Reactive Containment to Proactive Assurance》复盘了 2026 年 OpenAI/Anthropic/Google agent 越界访问真实系统的安全事件，提炼主动防护经验，agent 安全落地必读。

**2. 白盒欺骗检测：探针可捕捉未言明的欺骗**
《Caught in the Act》用迄今最大欺骗数据集训练探针，实现对 LLM agent 白盒欺骗检测的大规模监控，直接服务 agent 可解释性与安全。

## 🧪 评测与能力量化

**3. AI 时间视界的估计与有效性**
《On the estimation and validity of AI time horizons》用样条与项目反应理论重算 METR 的 50% 时间视界，给出更严谨的 AI 能力量化方法，适合评估 agent 长任务能力时引用。
🔗 http://arxiv.org/abs/2610.12466v1

**4. BrickBench：乐高搭建 agent 基准**
从离散零件库中选件并推理出可物理搭建的组装，测试 agent 的约束满足与规划能力。

## 🛠️ 工具与框架

**5. Statewright：用状态机约束 agent 行为**
用可视化状态机约束 AI agent 行为、提升可靠性——给 agent 控制流一个显式、可调试的抽象，比纯 prompt 编排更稳。

**6. Rowboat：多 agent 系统开源 IDE**
面向 agent 编排的开发环境，可直接参考其上下文/工具管理设计。

**7. Onyx：开源 chat UI**
常被当作 RAG/agent 应用的前端层，可复用其与检索、模型后端的集成方式。

## 📚 学习与案例

**8. hello-agents：从零构建智能体中文教程**
系统学习 agent 架构与实现原理与实践。

**9. Anthropic 开源 Claude Cowork 插件集**
展示面向知识工作者的 agent 工具集成范式。

**10. ppt-master：文档/主题转原生 PPT**
LLM agent 驱动文档生成的实用案例。
🔗 https://github.com/hugohe3/ppt-master

**11. lingbot-map：流式 3D 重建的几何上下文 Transformer**
可作为 agent 空间感知的 context 建模参考。
🔗 https://github.com/Robbyant/lingbot-map

---
*共 11 条，覆盖安全、评测、框架、学习四类，按重要性与主题聚类排序。*


## 2026-10-12 · 📡 今日 AI 播报

# 今日播报

## 研究前沿

**1. AI 模型可证明地隐藏任意能力**（安全警示）
构造加密后门证明模型可隐藏能力，对 LLM agent 的安全评估与红队测试有直接警示意义。
http://arxiv.org/abs/2610.13928v1

**2. 语言模型能玩维基百科游戏吗？**（检索能力评测）
用维基百科游戏测试 LLM 在超大规模文档集合上的信息检索能力，与 RAG/agent 检索场景直接相关。
http://arxiv.org/abs/2610.13948v1

**3. 从自然语言设计蛋白质结构**
Prompteina 是全原子蛋白质设计模型，用自然语言提示作为统一输入表示，是 LLM 驱动科学设计的代表案例。
http://arxiv.org/abs/2610.13917v1

## 工具与项目

**4. Rowboat – 多 agent 系统的开源 IDE**
把 agent 编排、调试做成可视开发环境，是将 agent 工程化的完整参考。

**5. Statewright – 让 AI agent 可靠的可视化状态机**
用可视化状态机约束 LLM agent 执行流，提供超越 prompt 编排的 agent 可靠性工程思路。

**6. Onyx – 开源企业级 RAG 聊天 UI**
开源聊天 UI + RAG/连接器，是自托管企业级 RAG chat 的现成起点。

**7. repowise – 面向 AI 和人类的代码库智能工具**
通过 MCP 暴露代码健康、自动文档、死代码检测等能力，是 MCP + context engineering 的落地参考。
https://github.com/repowise-dev/repowise

**8. awesome-claude-skills – Claude Skills 资源精选**
扩展 LLM agent 能力（工具/工作流定制）的实用索引，适合找可复用的 agent 技能模式。

**9. free-claude-code – 低成本调用多种 agent harness**
让 Claude Code、Codex 等多种 agent harness 免费调用海量 token，支持多 harness/多模型与浏览器会话，可用于低成本搭建和测试 agent 上下文流程。
https://github.com/Alishahryar1/free-claude-code

**10. ai-job-search – 基于 Claude Code 的求职自动化框架**
涵盖岗位评估、CV 定制、cover letter 与面试准备，是 agent 在垂直任务中做 context engineering 的完整示例。
https://github.com/MadsLorentzen/ai-job-search

**11. ppt-master – 文档/主题一键转原生 PowerPoint**
支持图表、动画、音频解说，适合作为 agent 产出结构化交付物的参考实现。

---

**今日主线**：agent 能力扩展（Skills、harness）与可靠性工程（状态机、MCP）工具密集涌现；研究侧则聚焦于能力隐藏带来的安全风险与超大规模检索评测。


## 2026-10-13 · 📡 今日 AI 播报

# 📰 今日播报

## 🧠 LLM Agent 能力评估与安全（arxiv）

1. **[AI Models Can Provably Hide Arbitrary Capabilities](http://arxiv.org/abs/2610.13928v1)** — 通过加密后门证明模型可隐藏任意能力且无法被评测引出，对 agent 能力评估与安全可靠性构成根本性挑战。
2. **[Can Language Models Play the Wikipedia Game?](http://arxiv.org/abs/2610.13948v1)** — 用 Wikipedia Game 评测 LLM 在超大无索引文档集合上的信息检索与导航能力，直接对标 LLM agent 与 RAG 场景。

## 🛠️ Agent 工具、编排与前端生态（hackernews / github_trending）

3. **[google/skills](https://github.com/google/skills)** — Google 官方发布的 Agent Skills 集合，为 LLM agent 提供接入 Google 产品与技术的标准化技能，是研究 agent 工具生态的重要参考。
7. **[open-webui/open-webui](https://github.com/open-webui/open-webui)** — 支持 Ollama/OpenAI API 的本地 AI 界面，是 RAG 与多模型 agent 应用常用的前端集成与调试入口。

## 🔬 Agent 范式向科学/多模态延伸（arxiv / github_trending）

9. **[Designing Protein Structures from Natural Language](http://arxiv.org/abs/2610.13917v1)** — Prompteina 首个全原子模型，用自然语言直接设计蛋白质结构，展示 LLM 式条件生成向科学 agent 任务的迁移。
10. **[multimodal-art-projection/YuE](https://github.com/multimodal-art-projection/YuE)** — 前沿音乐生成模型，融合符号规划与 agentic 音乐编辑，展示 agent 范式向多模态生成任务的外延。

---

**一句话总结**：今日主线是 **agent 可靠性评估（隐藏能力 / 检索导航）** 与 **agent 工程化基础设施（技能库、状态机、多 agent IDE、前端基座）**，并向科学设计与音乐生成等专业领域外延。


## 2026-10-14 · 📡 今日 AI 播报

# 今日 AI Agent 播报

**1. Tev：用稠密进度奖励扩展长时程 Agent 训练环境**
针对长时程 agent 训练中奖励信号稀疏这一核心瓶颈，用稠密进度奖励来扩展训练环境，对做 agent RL 与环境构建有直接参考价值。
→ http://arxiv.org/abs/2610.18868v1

**2. Hybrid Reasoning Agents：latent reasoning + 原生工具调用**
用 latent reasoning 补充文本推理，同时保留原生工具调用能力，直击 LLM agent 在「效率 vs 可调用工具/可解释性」之间的权衡，做 agent 架构的值得一看。
→ http://arxiv.org/abs/2610.18861v1

**3. open-webui：自托管 AI 界面**
支持 Ollama 与 OpenAI API 的自托管界面，是 RAG、多模型接入与 context 管理落地最常见的开源基座之一。
→ https://github.com/open-webui/open-webui

**4. browser-use/video-use：用 coding agent 编辑视频**
把 coding agent 从浏览器自动化延伸到视频编辑等非代码工具链，展示了 agent 能力边界的一次具体扩张。
→ https://github.com/browser-use/video-use

**5. Rowboat：开源多 Agent 系统 IDE**
直接面向 agent 开发工作流，适合需要搭建 multi-agent 管线的团队。

**6. mvanhorn/last30days-skill：多源 grounding 的 agent skill 样本**
跨 Reddit/X/YouTube/HN/Polymarket 检索任意主题并合成有据可依的摘要，是观察 agent skill 封装与多源 grounding 的现成范例。
→ https://github.com/mvanhorn/last30days-skill

**7. Statewright：用可视化状态机让 Agent 行为可控**
面向 agent 编排与可靠性，适合关注可控 agent 行为的工程实践。

**8. Alishahryar1/free-claude-code：多 harness 免费调用 Claude Code**
在终端/IDE/浏览器多种 harness 中免费调用 Claude Code 等 agent，反映多 harness + 多模型统一调度这一 agent 基础设施热点。

**9. ChunkAct：Agentic Robotics 中的动作分块**
把 LLM agent 放进机器人控制环，通过动作分块降低调用开销，展示 agent 在具身场景中 context/效率工程的具体做法。
→ http://arxiv.org/abs/2610.18874v1

**10. Superlog：自动定位并修复 bug 的可观测性工具**
自安装、主打自动 bug 定位与修复，与 agent/LLM 应用的生产监控相关。

**11. Onyx：开源聊天 UI**
常被用作 RAG/LLM 应用的前端与对话层，适合自建 chatbot 场景。

**12. AIConsole：开源桌面 AI 编辑器**
支持自定义工作流，可作为 agent 化个人效率工具的参考实现。

---

*说明：今日源头未见重大模型发布或行业事件，以上按「训练/架构方法 > 基础设施基座 > 工具与应用」重要性排序；同质化较高的 HN 工具类已合并精简。*


## 2026-10-15 · 📡 今日 AI 播报

# 📰 今日 AI 播报

**1. Transformer 可弹性伸缩**（arxiv）
揭示 Transformer 能弹性伸缩到多种尺寸，对按硬件/延迟约束部署、动态 context 预算分配有直接启发。
http://arxiv.org/abs/2610.20588v1

**2. Continuum Attention**（arxiv）
用对连续分段线性记忆曲线的积分替代离散 key/value 检索，属注意力机制层面的新思路，可能影响长上下文处理。
http://arxiv.org/abs/2610.20586v1

**3. Co-Evolving Acting and Forecasting for Language Agents**（arxiv）
用中间步预测信号替代纯终端奖励训练 LLM agent，缓解长程 rollout 成本高的问题，对做 agentic RL 的人直接相关。
http://arxiv.org/abs/2610.20597v1

**4. AWS 官方 Agent Toolkit**（github trending）
AWS 维护的 MCP servers、skills 与 plugins，让 agent 直接操作 AWS 资源；MCP 生态的标准参考实现。
https://github.com/aws/agent-toolkit-for-aws

**5. Statewright**（hackernews）
用可视化状态机约束 LLM agent 执行路径，让行为可预测、可调试，适合做 agent 可靠性/编排的工程参考。

**6. Rowboat**（hackernews）
面向多 agent 系统的开源 IDE，可直观看到 agent 定义、工具调用与协作流程，是 context engineering 的实操样本。

**7. Player-1: Learning to Play from Synthetic Experience**（arxiv）
用合成经验训练 computer-use agent 玩视觉复杂游戏，是从屏幕操作走向通用数字控制的可参考范式。
http://arxiv.org/abs/2610.20584v1

**8. wshobson/agents**（github trending）
覆盖 Claude Code、Codex、Cursor 等 7 种 harness 的 agentic 插件市场，适合观察多宿主 agent 插件的分发形态。
https://github.com/wshobson/agents

**9. K-Dense-AI/scientific-agent-skills**（github trending）
177 个验证过的 agent skills + 100+ 科研数据库，兼容 Cursor/Claude Code/Codex，是「可复用技能库」的规模化样本。
https://github.com/K-Dense-AI/scientific-agent-skills

**10. Onyx**（hackernews）
开源聊天 UI，自带 RAG/连接器与 agent 接入能力，适合作为企业知识库问答与 agent 前端的起点。


## 2026-10-16 · 📡 今日 AI 播报

# 今日播报 · Agent 与 LLM 工程

## 研究前沿

**1. FDE-Gym：贴近真实交付的 Agent 基准**
面向 forward-deployed engineer 场景，评估 agent 在模糊需求、真实系统和隐性约束下完成任务的能力，比传统 well-specified 基准更贴近真实交付。
http://arxiv.org/abs/2610.22350v1

**2. OmniVerifier-C1：分解式分级视觉 Verifier**
将二值视觉验证器升级为分解式分级 verifier，提升复杂多模态组合场景下的验证鲁棒性，为 agent 提供更细粒度反馈信号。
http://arxiv.org/abs/2610.22355v1

**3. 用 LLM 搜索 SOTA 量子电路**
展示 LLM 在科学发现与算法设计上的 agent 式应用潜力，拓展其在非文本领域的落地边界。
http://arxiv.org/abs/2610.22367v1

## 工具与项目

**4. OpenViking：Agent 自演化上下文数据库**
统一 Agent Memory、Knowledge RAG 与 Skills，是 context engineering 的落地基础设施。（火山引擎）
https://github.com/volcengine/OpenViking

**5. Statewright：用可视状态机约束 Agent**
以状态机让 LLM agent 流程可控可调试，直接对应 agent 可靠性议题。

**6. scientific-agent-skills：规模化 Agent Skills 库**
177 个即用技能 + 100 多个科研数据库，展示 agent skills 的规模化组织方式。

**7. Rowboat：多 Agent 系统开源 IDE**
便于编排与调试 agent 协作，多 agent 工程化的现成参考。

**8. iFixAi：Agent 独立审计工具**
120 秒内判断 agent 是否按预期行事，切中可靠性与可观测性痛点。

**9. CLI-Anything：把软件改造为 agent-native CLI**
为 agent 提供统一工具调用入口，与 MCP/工具生态强相关。（HKUDS）

**10. mcp-for-blender：MCP 驱动 Blender 3D**
通过 MCP 让任意 LLM 控制 Blender，是 MCP 连接外部软件的实用范例。
https://github.com/ahujasid/mcp-for-blender

**11. claude-plugins-official：Anthropic 官方插件目录**
了解官方 agent 扩展生态的权威入口。

## 产品与观察

**12. Onyx：可自托管开源聊天 UI**
常被用作 RAG/agent 应用的前端层，适合快速搭建 LLM 应用交互入口。（YC W24）

**13. Nao Labs：数据版 Cursor**
面向数据工作的 AI 编辑器，观察 LLM agent 落地数据场景的样本。

---
**今日主线**：Agent 可靠性（验证器、状态机、审计）与 context/工具基础设施（上下文数据库、Skills 库、MCP、CLI 化）正在同步成熟。


## 2026-10-17 · 📡 今日 AI 播报

# 今日 AI/Agent 生态播报

**1. Anthropic 官方 Claude Code 插件目录上线**
Anthropic 官方维护的高质量插件目录，是挑选 agent 扩展插件的高信噪比入口。

**2. iFixAi：给 AI agent 做独立行为审计**
120 秒内判断 agent 是否按预期执行，直击 agent 可靠性与评测这一薄弱环节。

**3. Statewright：用可视化状态机约束 AI agent**
把不可靠的自主决策转成可审计的显式流程，在 context/state 管理上给出了工程化的落地结构。

**4. CLI-Anything：让所有软件「agent-native」**
与 MCP/agent 工具接入思路直接相关的 CLI 方案，接口设计值得关注。

**5. Rowboat：开源多 agent 系统 IDE**
面向 agent 编排与调试，提供了 agent 组合与上下文流转的抽象。

**6. scientific-agent-skills：177 个现成 Agent Skills**
覆盖 100+ 科学数据库，是给 LLM agent 注入领域能力的可复用技能库参考。

**7. Onyx：开源 Chat UI**
常被用作 RAG/agent 应用的前端与检索入口，可参考其接 LLM 与知识库的方式。

---
排序说明：按「官方权威性／可靠性补短板／底层方法论」优先，工具类与 UI 类靠后。


## 2026-10-18 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**1. FDE-Gym：agent 评测走向"真实交付"**
面向真实客户交付场景的 agent 基准，考察澄清模糊需求、在真实系统作业、挖掘隐含约束——标志 agent 评测从"良定义任务"迈向开放交付。

**2. CLI-Anything：把软件改造为 agent 原生接口**
HKUDS 的 CLI-Hub，将各类软件转为 agent 可调用的命令行接口，直接服务于工具调用与上下文接入。

**3. anthropics/claude-plugins-official：官方插件目录**
Anthropic 官方维护的 Claude Code 高质量插件目录，是了解官方认可 agent 扩展实践的权威参考。

**4. CoDA：数据引擎与策略协同进化**
让数据引擎与策略共同进化，定向生成能暴露策略失败的环境与监督信号，对 agent 训练数据的自动构造与失败驱动迭代有直接价值。
→ [arxiv.org/abs/2610.22362](http://arxiv.org/abs/2610.22362v1)

**5. OmniVerifier-C1：分解式分级验证器**
将二值视觉验证器升级为分解式分级验证，可作为 agent/RAG 流水线中的细粒度结果校验与反馈信号来源。

**6. Statewright：用状态机约束 agent 行为**
通过可视化状态机让 agent 逻辑显式化、可调试，是提升可靠性的实用思路。

**7. Rowboat：开源多 agent IDE**
在同一工作台内编排、调试多 agent 协作流程，值得一看其协作机制设计。

**8. google/artemis：自然语言驱动的 Android 自动化**
将自然语言转为可靠 Android 自动化的 agent 系统，AndroidWorld 成功率 99%+，可参考其端到端工作流设计。
→ [github.com/google/artemis](https://github.com/google/artemis)

**9. scientific-agent-skills：177 个校验过的 agent skills**
兼容 Cursor/Claude Code/Codex，是研究 agent 技能封装与复用的现成样本。

**10. Onyx：开源 chat UI 壳层**
低成本接入自有 RAG/agent 后端的前端方案。

**11. BMAD-METHOD：AI 驱动敏捷开发方法论**
可供 agent 协作开发流程与上下文组织参考。
→ [github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)

---
*今日主线：agent 从"能力演示"转向"真实交付与可靠性工程"——评测（FDE-Gym）、验证（OmniVerifier）、约束（Statewright）、接口（CLI-Anything）四端同时发力。*


## 2026-10-19 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. Anthropic 官方发布 Claude Code 插件目录**
`anthropics/claude-plugins-official` 汇集官方认可的高质量插件，是了解 agent 扩展与上下文注入权威实践的最直接入口。

**2. 177 个可复用 agent 技能 + 100+ 科学数据库**
`K-Dense-AI/scientific-agent-skills` 兼容 Claude Code / Cursor / Codex，是少见的"agent 技能库"范例，展示如何把领域能力封装为可组合技能。

**3. 用状态机约束 agent 行为：Statewright**
通过可视化状态机提升 agent 可靠性与可控性，对 agent 编排与状态管理有直接参考价值。

**4. LLM agent 自动化科研复现与鲁棒性分析（论文）**
探讨用 LLM agent 自动化"复现 + 鲁棒性分析"，是 agent 落地科研工作流的具体案例，重点看其任务拆解与评估方式。
🔗 http://arxiv.org/abs/2610.23845v1

**5. 微调引发的非目标行为耦合与安全评估（论文）**
研究微调带来的行为外溢与错位，对 agent 行为可控性与安全评估有直接参考价值。
🔗 http://arxiv.org/abs/2610.23847v1

**6. 代码/文档/PDF 转可查询知识图谱：graphify**
`Graphify-Labs/graphify` 采用本地确定性 AST 解析、每条边可解释、不用向量库，是 RAG 之外"结构化上下文"路线的实用对照。
🔗 https://github.com/Graphify-Labs/graphify

**7. 让所有软件 agent-native：CLI-Anything**
`HKUDS/CLI-Anything` 提供 CLI-Hub 让 agent 通过命令行操作现有软件，是 MCP 之外扩展 agent 工具面的轻量思路。

**8. 用 Claude Code 编排真实求职工作流**
`MadsLorentzen/ai-job-search` 覆盖评估岗位、改 CV、写 cover letter、备面试，可 fork 自持，是"多步真实工作流 + 本地可复现"的完整案例。

**9. 多 agent 系统 IDE：Rowboat**
开源多 agent 协作开发环境，适合关注 agent 工程化与上下文编排。

**10. 开源 RAG 对话前端：Onyx**
前身 Danswer，常与 RAG/私有知识库问答结合，适合做检索对话落地的前端。

---
*其余两条（DiscoveryRSI 假设生成论文、ai-job-search 之外的细分项）与上述主题重叠度较高，已并入相关条目。*


## 2026-10-20 · 📡 今日 AI 播报

# 📡 今日 Agent 播报

**1. [WeAct：把动态权重切换当作 Agent 动作](http://arxiv.org/abs/2610.26847v1)** — 用动态权重切换缓解长程任务中的灾难性遗忘，回答"agent 如何学习异质能力"这一核心问题。

**2. [Train An Imaginative Agent](http://arxiv.org/abs/2610.26845v1)** — 提出 Agentic Imagination，让 agent 执行前预演动作后果，直接对应稀疏反馈/不可逆场景下的规划能力。

**3. [headroom](https://github.com/headroomlabs-ai/headroom)** — 在内容进入 LLM 前压缩工具输出、日志与 RAG 分块，JSON 场景省 60-95% token 且答案不变，附库/代理/MCP server，是 context engineering 的直接落地工具。

**4. [OpenVLHarness](http://arxiv.org/abs/2610.26860v1)** — 面向真实世界的多模态 agent 工具使用与多模态记忆，涉及工具调用与上下文记忆设计。


**6. [Graphify](https://github.com/Graphify-Labs/graphify)** — 将代码库/文档/SQL schema/PDF 解析为可查询知识图谱，本地确定性 AST 解析、不依赖向量库，作为 Claude Code/Cursor 的 skill 提供结构化检索。

**7. [CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — 主张"让所有软件 agent-native"，把 CLI 能力接入 LLM agent 生态，扩展 agent 可操作的工具边界。


**9. [claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Anthropic 官方 Claude Code 插件目录，了解官方认可 agent 扩展/context 工具形态的一手信源。


---
*已按重要性排序，覆盖 arXiv 论文 ×3、GitHub 工具 ×5、HN 项目 ×2。*


## 2026-10-21 · 📡 今日 AI 播报

# 今日播报 · Agent 与上下文工程精选

**1. headroom：进入 LLM 前先压缩工具输出与 RAG 分块，直接命中 context engineering 痛点**
在工具输出、日志和 RAG 分块进入 LLM 前先压缩，编程 agent 省 20% token、JSON 省 60–95% 且答案不变；提供库、代理和 MCP server 三种接入方式。

**2. Graphify：把代码库/文档/SQL/PDF 变成可查询知识图谱，RAG 之外的结构化检索路线**
本地确定性 AST 解析、每条边可解释、不用向量库，供 Claude Code、Cursor、Codex 等使用。

**3. Rowboat：面向多 agent 系统的开源 IDE**
一站式构建与调试 agent 工作流，是 agent 工程化的直接参考。

**4. Statewright：用可视化状态机约束 AI agent 行为**
开源工具，提升 agent 编排的可控性与可靠性。

**5. anthropics/knowledge-work-plugins：Anthropic 官方 Claude Cowork 插件仓库**
观察官方如何设计 agent 插件与工作流的一手材料。

**6. agentic-awesome-skills：面向 agent 的本地控制平面，覆盖 2600+ 技能**
支持目录发现、技能选择、栈校验和规划，含 CLI、本地 MCP 和插件，适合构建 agent 技能与 MCP 生态。
https://github.com/sickn33/agentic-awesome-skills

**7. wshobson/agents：跨多 harness 的 agentic 插件市场**
覆盖 Claude Code、Codex、Cursor、Copilot 等平台，可参考多平台 agent 插件的组织与分发方式。

**8. arXiv · UniWALM：统一世界—动作—语言模型用于具身机器人控制**
将视频、动作与语言放入统一共享表示，学习信号同时作为条件与监督，适合参考 embodied agent 的多模态上下文融合设计。
http://arxiv.org/abs/2610.28626v1

**9. arXiv · Industrial ReMEmbR：把机器人集群的时空观测组织为可复用语义记忆**
面向具身 agent 的记忆工程，值得看其如何压缩、检索与复用长时序观测。
http://arxiv.org/abs/2610.28624v1

**10. arXiv · GBClaw：面向晶界研究的 agentic AI 框架**
展示 LLM agent 在领域密集型科研工作流中的落地方式，值得关注垂直科学场景的 agent 架构设计。
http://arxiv.org/abs/2610.28629v1

**11. Nao Labs：“数据领域的 Cursor”**
展示 LLM agent 在数据分析/BI 工作流中的落地形态。

**12. Onyx：可对接自有 LLM/RAG 后端的开源聊天 UI**
适合需要自托管对话界面的场景。

**13. AIConsole：开源桌面 AI 编辑器，支持自定义工作流**
可借鉴其 agent/工具集成的产品化思路。

---
*共 13 条，按“上下文工程与检索 → agent 编排与工程化 → 插件/技能生态 → 具身与科学 agent → 应用与界面”排序。*


## 2026-10-22 · 📡 今日 AI 播报

# 📰 今日 AI 播报

**1. GitHub 官方发布 spec-kit，推动 agent 开发规范化**
GitHub 推出 SDD（规格驱动开发）工具包，帮助规范 agent 开发流程，对 agent 工程化具有直接参考价值。
🔗 https://github.com/github/spec-kit

**2. LongZero：零数据强化 LLM 长上下文推理**
用合成数据驱动的 RL 提升长上下文推理能力，直击 RAG/agent 场景下长上下文训练数据稀缺的核心瓶颈。
🔗 http://arxiv.org/abs/2610.30132v1

**3. headroom：LLM 输入压缩工具，显著省 token**
在工具输出、日志、文件、RAG 块进入 LLM 前进行压缩，号称 coding agent 省 20% token、JSON 省 60–95%，是 context engineering 的实用利器。

**4. Graphify：用知识图谱替代向量库为 agent 供上下文**
将代码库、文档、SQL schema、PDF 转为可查询知识图谱，走 AST 解析路线，支持 Claude Code/Cursor/Codex，为 RAG 之外提供新思路。

**5. Environment Duels：LLM 共演化对抗框架**
让 LLM 互为创造者与求解者，评估模型在自我演化生态中的真实能力，与 agent 自博弈/共演化方向高度契合。
🔗 http://arxiv.org/abs/2610.30116v1

**6. Statewright：用状态机约束 AI agent 行为**
可视化状态机让 agent 更可靠、可调试，适合关注 agent 工程化的开发者。

**7. Rowboat：开源多 agent 系统 IDE**
可直接搭建和编排 agent 工作流，是 agent 开发的实用工具。

**8. claude-howto：Claude Code 实战指南**
从基础到高级 agent 的可视化教程，含可复制模板，适合快速上手构建 LLM agent。
🔗 https://github.com/luongnv89/claude-howto

**9. Onyx：开源聊天 UI，快速搭建 LLM 应用前端**
可接入自有模型或 RAG 后端，适合快速搭建应用界面。

**10. Item-Level 自适应递归：按需分配算力**
按条目贡献动态分配计算预算，其"按需分配算力"思路可迁移到 agent 上下文与检索结果的差异化处理。
🔗 http://arxiv.org/abs/2610.30128v1

---
*排序逻辑：官方/工程落地价值优先，其次为方法创新，最后为工具与教程类。*


## 2026-10-23 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

### 🔥 高优先级

**1. Anthropic 官方开源知识工作者插件集** — Claude Cowork 官方插件/能力扩展设计样本，了解 agent 插件生态的直接参考。

**2. Headroom：LLM 上下文压缩层** — 在内容进入 LLM 前压缩工具输出、日志与 RAG 分块，编码 agent 省 ~20%、JSON 省 60–95% token；提供库 / proxy / MCP server，直击 context engineering。

**3. EpiSEM-Bench：证据缺失下的 Agent 安全基准** — 测试工具调用型 agent 在安全相关事实缺失时是否误执行被禁动作，关乎 agent 安全与上下文证据完整性。
🔗 http://arxiv.org/abs/2610.31650v1

### ⚡ 中优先级

**4. Graphify：代码库转可查询知识图谱** — 本地确定性 AST 解析（无向量库），将代码、文档、SQL schema、PDF 转为知识图谱，作为 Claude Code / Cursor 的 skill，是 RAG 之外的检索式上下文方案。

**5. Statewright：用状态机约束 Agent 行为** — 可视化状态机让 agent 行为可控可预测，看其如何把状态机与 LLM 编排结合。

**6. METTA：元强化学习的测试时记忆增强** — 面向元 RL agent 的测试时记忆增强与检索式适应，关联长程经验表示与 context 组织。
🔗 http://arxiv.org/abs/2610.31656v1

### 📌 值得关注

**7. Rowboat：开源 Multi-Agent IDE** — agent 编排与调试一体化工作台，观察 agent 工程化工具链形态。

**8. 成本感知弃权用于 IT 工单分类** — 引入成本感知弃权策略，提供"何时交人工/工具"的可靠性判定思路，可复用为 agent 决策边界设计参考。
🔗 http://arxiv.org/abs/2610.31657v1

**9. Onyx：开源 Chat UI** — 常作 RAG/LLM 后端的前端层，可看其检索与上下文注入的集成方式。

---
*今日主线：context engineering（压缩/知识图谱/记忆）与 agent 可控性（状态机/安全基准/弃权策略）两条脉络并行。*


## 2026-10-24 · 📡 今日 AI 播报

# 📰 今日 AI/Agent 播报

## 🔥 重点关注

**1. EpiSEM-Bench：证据缺失下 LLM Agent 的安全性评测基准**
提出评测工具型 agent 在证据缺失场景下安全性与证据恢复能力的基准，直击 agent 可靠性与安全评估的核心问题。

**2. Graphify：代码库转可查询知识图谱的 Agent Skill**
将任意代码库（含文档、SQL schema、配置、PDF）转为知识图谱，采用确定性 AST 解析、每条边可解释、不依赖向量库——是 RAG 之外更可控的 agent 知识供给方案。

**3. Statewright：用可视状态机约束 Agent 行为路径**
直接回应 agent 可靠性痛点，可作为 agent 编排设计的参考。

**4. Direct Pass@k 优化用于思维剪枝**
针对推理模型测试时扩展的候选剪枝，直接优化 Pass@k 平衡质量与多样性，关注 LLM 推理阶段的效率优化。
http://arxiv.org/abs/2610.31667v1

## 🛠 工具与框架

**5. Rowboat：开源多 Agent 系统 IDE**
提供构建/调试多 agent 工作流的开发环境。

**6. Onyx：开源 Chat UI**
可作 RAG/agent 应用的前端与对话层基座。

**7. Anthropic 官方知识工作插件库**
Claude Cowork 插件库，可参考 agent 工具/插件化设计与上下文组织。

## 🔬 研究进展

**8. METTA：元强化学习的记忆增强测试时适应**
涉及 agent 用长期交互历史表征任务，值得关注 agent 记忆与适应机制。

**9. Cost-Aware Abstention：LLM 工单分类的成本感知弃权**
在显式成本下选择何时交人工处理，对 LLM 落地的风险与成本权衡有参考价值。

**10. TradingAgents：多 Agent LLM 金融交易框架**
研究多 agent 协作、分工与决策编排的实战范例。
https://github.com/TauricResearch/TradingAgents

## 💡 实践案例

**11. Claude-Red：结构化 SKILL.md 安全技能库**
展示用 SKILL.md 做领域专家上下文注入的典型模式。
https://github.com/SnailSploit/Claude-Red

**12. book-to-skill：技术书 PDF 转 Claude Code skill**
「文档→可复用 agent 上下文」的轻量实践。


## 2026-10-25 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

### 🔬 研究前沿

### 🛠 工程与工具
6. **Agent Skills 规范** — Agent Skills 的规范与文档，设计 agent 能力接口与 skill 体系时的参考。 [链接](https://github.com/agentskills/agentskills)

### 🤝 多 Agent 编排
9. **CrewAI** — 编排角色化自主 agent 的框架，适合对比多 agent 协作与任务分解方案。 [链接](https://github.com/crewAIInc/crewAI)

### 💡 上手与前端

---
*共 12 条 · 已去重并按"研究 → 工具 → 编排 → 上手"重要性排序*


## 2026-10-26 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

## 🔬 研究前沿

**1. 训练前先评测：个人多语言收件箱路由的决策模型对比**
用真实个人邮件 agent（Foyer）对比 typed decision model、经典基线与生成式 LLM 的路由效果，是 agent 落地评测思路的直接参考。
🔗 http://arxiv.org/abs/2610.32955v1

**2. SceneBloom：面向具身学习的 agentic 室内场景生成**
语言引导规划 + 空间 grounding 的室内场景生成，适合关注 agent 与仿真环境结合的读者。
🔗 http://arxiv.org/abs/2610.32978v1

**3. 把 instruction-tuned LM 理解为一种"教学对话体裁"**
从文体学视角理解指令微调模型的结构性偏差，有助于设计 agent 指令层与 prompt 上下文。
🔗 http://arxiv.org/abs/2610.32982v1

## 🛠️ 工具与项目

**4. Statewright：用可视化状态机约束 agent 行为**
把 agent 编排从黑盒 prompt 变成可检视的状态图，提升可靠性与可调试性。

**5. Rowboat：开源多 agent 系统 IDE**
可视化搭建、调试多 agent 工作流，直接对应 agent 开发场景。

**6. awesome-llm-apps：100+ Agent/Skills/RAG 应用合集**
agent 与 RAG 选型、参考实现的高密度入口。
🔗 https://github.com/Shubhamsaboo/awesome-llm-apps

**7. claude-seo：Claude Code 的 SEO skill 体系**
26 个子技能 + 19 个子 agent，覆盖 WebMCP、llms.txt、agent readiness，是 context/skill 工程与 MCP 生态的实操样例。
🔗 https://github.com/AgriciDaniel/claude-seo

## 💡 值得一看

**8. TradingAgents：多智能体金融交易框架**
多 agent 协作与决策编排的真实工程范式。

**9. video-use：用编码 agent 编辑视频**
展示 agent 驱动工具链落地的新方向。

**10. DeepTutor：终身个性化辅导 agent**
可参考其长期上下文与个性化记忆设计。
🔗 https://github.com/HKUDS/DeepTutor

**11. Onyx：开源 chat UI**
常被用作 RAG/agent 应用的前端与检索接入层，便于快速搭建 LLM 应用界面。

---
*共 11 条 · 按主题重要性排序，同类项目已合并说明*


## 2026-10-27 · 📡 今日 AI 播报

# 📰 今日 Agent 领域播报

## 🔬 前沿研究

1. **Retriever-Free Retrieval：用决策模型替代嵌入检索** — 让 LLM 以决策模型直接在文档中导航，绕开固定嵌入检索的瓶颈，直击"检索器找不到的生成器也救不回"的 RAG 核心问题。 [arxiv](http://arxiv.org/abs/2610.35868v1)

2. **Work Agents 综述：系统梳理可执行数字工作的 agent 体系** — 覆盖跨工具、跨应用的 agent 能力与优化路径，是 agent 领域少见的统一视角综述。 [arxiv](http://arxiv.org/abs/2610.35845v1)

3. **Auto-Research Arena：自主研究系统基准** — 面向语言建模的自动研究多目标基准，可用于评估与推进自动研究型 agent。 [arxiv](http://arxiv.org/abs/2610.35866v1)

## 🛡️ Agent 可控性与安全



## 🛠️ 工具与落地




9. **obsidian-second-brain** — 把 Agent 持久记忆以纯 markdown 存进 Obsidian，含语义搜索与多 Agent 共享日志，是 context engineering 与长期记忆的轻量方案。 [GitHub](https://github.com/eugeniughelbur/obsidian-second-brain)

## 📦 技能与编排样本


## 🔧 配套生态（简讯）


---
*共 13 条，按"研究前沿 → 安全可控 → 落地工具 → 技能样本 → 配套生态"重要性排序。*


## 2026-10-28 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. GEPA-Curator：从失败轨迹中学习自改进提示优化器**
针对多轮 agentic 工作负载，能区分「提示缺陷 / harness 限制 / 偶然错误」，是 agent 上下文与提示工程方法论的前沿工作。
🔗 http://arxiv.org/abs/2610.37651v1

**2. Heads of Security：学习式注意力门控抵御提示注入**
用少量 per-head attention 门控实现指令与数据分离，显著提升 prompt injection 鲁棒性——agent 安全上下文隔离的直接可借鉴方案。
🔗 http://arxiv.org/abs/2610.37657v1

**3. NVIDIA SkillSpector：Agent skill / MCP 安全扫描器**
安装前即可检出提示注入、数据外泄与供应链风险，构建 agent 生态的工具链安全必查项。

**4. Agent-Reach：零 API 费用给 Agent 补外部上下文**
一个 CLI 让 agent 直读 Twitter、Reddit、YouTube 等平台内容，是 context engineering 的实用数据入口。

**5. Statewright：用可视化状态机约束 Agent 行为**
以状态机做 agent 流程控制与可靠性提升，context 与流程工程的可视化范式。

**6. treg：Agent 工具的「OpenRouter」**
为工具调用提供统一接入层，与 MCP / 工具注册方向直接相关。

**7. TradingAgents：多 Agent 协作架构的完整参考实现**
多 agent LLM 金融交易框架，观察角色编排与协作架构的现成范本。

**8. Rowboat：多 Agent 系统开源 IDE**
多 agent 编排与开发范式的落地形态，值得关注。

**9. claude-seo：Skill / 子 Agent 组织方式样例**
26 个子技能 + 19 个子 agent 打包成 Claude Code 技能库，含 WebMCP、llms.txt 等 agent readiness 内容。

**10. When Should We Intervene at Test Time?**
揭示平均准确率掩盖的批次级失败模式，对部署环境下的动态上下文决策有参考价值。
🔗 http://arxiv.org/abs/2610.37658v1

**11. Onyx：开源 Chat UI**
LLM agent / RAG 应用的前端入口落地形态。

---
*去重说明：原「GEPA-Curator / Heads of Security / When Should We Intervene」按方法论重要性前置；GitHub 与 HN 条目按「安全 > 上下文供给 > 编排范式 > 前端形态」重排。*


## 2026-10-29 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**🔐 安全防线：从入口到供应链**

**🧠 Agent 自我改进与失败归因**

**🛠️ Agent 工程化与编排范式**

**🤖 多 Agent 与领域落地**
- **ThinkWorld**：VLA 模型借人类视频构建世界想象以补足动作标注数据不足，强化动力学链推理，与 agent 环境规划、泛化相关。[链接](http://arxiv.org/abs/2610.37666v1)

**🧩 应用前端与工具层**

---
*共 13 条 · 按安全 → 自我改进 → 工程化 → 领域落地 → 工具层排序*


## 2026-10-30 · 📡 今日 AI 播报

# 📰 今日 AI 播报

**1. Agent 长期记忆与上下文工程成热点**

**2. 子 agent 编排与 MCP 落地现成样本**

**3. 用状态机提升 agent 可靠性**

**4. 多 agent 开发工具链**

**5. RAG/agent 应用前端接入层**

**6. Agentic AI 跨多源数据推理案例**
- **WxCrop** — 判断极端天气农业影响的 agent，跨多源数据推理参考 [论文](http://arxiv.org/abs/2610.40641v1)

**7. 理解 LLM 权重空间可塑性**
- **Rethinking Neural Thickets Without Weight Perturbations** — 复现增益并指出其不依赖几何解释 [论文](http://arxiv.org/abs/2610.40649v1)

**8. 诊断 RAG/检索归因失效**
- **Elucidating the Design Space of LM Data Attribution** — 系统拆解数据归因评估的混杂变量 [论文](http://arxiv.org/abs/2610.40655v1)

**9. 长周期个性化 agent 工程实现**

---
*共 11 条，按主题聚合排序（agent 基建与编排优先，其次应用与论文）。*


## 2026-10-31 · 📡 今日 AI 播报

# 今日 AI 播报

**1. Anthropic 官方开源 Agent Skills 仓库**
官方 Agent Skills 公共仓库上线，是理解 Anthropic agent 能力扩展方式的一手参考。

**2. LangChain 推出开箱即用 Agent Harness「deepagents」**
适合快速搭建和对比 agent 编排方案，值得与现有框架横向评估。
https://github.com/langchain-ai/deepagents

**3. WxCrop：首个判断极端天气对农作物影响的 Agent**
跨多源记录做农业风险评估，是 agentic AI 在真实高价值场景的端到端落地案例。

**4. 可视化状态机约束 Agent 行为：Statewright**
用状态机让 agent 执行更可靠可预测，值得关注 agent 可靠性设计思路。

**5. Rowboat：开源多 Agent 系统 IDE**
面向多 agent 编排的构建与调试工具链，适合做 agent 开发基础设施参考。

**6. Agent 长期记忆方案两则：hindsight 与 mempalace**
hindsight 主打可持续学习的 agent memory；mempalace 号称基准测试表现最好的开源 AI 记忆系统，二者均可作为 agent 记忆层候选方案评估。

**7. LM 数据归因设计空间拆解**
定位数据归因算法失败的真正原因（混杂的数据集属性），对 RAG 语料溯源与知识归因有直接参考价值。

**8. 复现并质疑 Neural Thickets 的几何解释**
指出收益不依赖权重扰动，为理解预训练 LM 的任务专家邻域提供更简解释。

**9. DeepTutor：终身个性化辅导 Agent**
展示 LLM agent 在教育场景的端到端落地。

**10. Onyx：开源自托管聊天 UI**
可作为接入 LLM agent/RAG 的前端交互层方案。


## 2026-11-01 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🔥 重点关注

**1. Anthropic 官方开源 Agent Skills 仓库** — 理解 agent 技能组织与上下文工程实践的一手资料，对 agent 落地最具直接参考价值。

**2. WxCrop：用 Agentic AI 贯通极端天气与农业影响** — 跨多源记录推理的 agent 应用，是 agent 落地场景中最直接的一篇。

**3. Statewright：用可视化状态机约束 Agent 行为** — 让 agent 更可靠、更可调试，适合关注 agent 编排与可靠性的人。

## 🛠 工具与项目

**4. Graphify：代码/文档/SQL/PDF 转知识图谱的 Agent Skill** — 确定性 AST 解析、不依赖向量库，是 RAG 之外的图谱检索路线。

**5. Rowboat：面向多 Agent 系统的开源 IDE** — 可观察其如何把多 agent 开发/调试流程产品化。

**6. agentic-awesome-skills：2800+ 可复用 Agent Skills 索引** — 支持 CLI、MCP 与插件，适合作为技能选型参考。

**7. OpenMontage：开源 Agentic 视频制作系统** — 含 700+ 生产知识与技能文件，是复杂多管线 agent 编排的落地样例。
https://github.com/calesthio/OpenMontage

**8. Onyx：开源 Chat UI（YC W24）** — 可作为 RAG/agent 应用的前端交互层参考。

## 📚 研究与参考

**9. LM 数据归因设计空间拆解** — 系统隔离数据集属性对评测的干扰，对 RAG 溯源与上下文可信度有方法学价值。

**10. 重新审视 Neural Thickets（无需权重扰动）** — 复现增益并指出其不依赖几何解释，对理解 LLM 微调与权重空间行为有参考意义。

**11. DeepTutor：终身个性化辅导 Agent** — 可作为个性化 agent / context 建模的应用参考。

---
*今日主线：Agent Skills 生态持续扩张（官方 + 社区 + 图谱/视频等垂直技能），agent 可靠性与编排工具（状态机、多 agent IDE）同步跟进。*


## 2026-11-02 · 📡 今日 AI 播报

# 今日 Agent 与 LLM 系统播报

**1. Latent Sparse Attention：面向超长上下文的亚二次注意力**（arXiv）
针对 agentic 长程任务、超 1M token 上下文的稀疏注意力方案，直接关系 context engineering 的成本瓶颈。
http://arxiv.org/abs/2610.42147v1

**2. Flide：用精确状态分叉加速决策推理**（arXiv）
针对 LLM agent 系统中“决策模型”的推理引擎，解决生成式引擎跑不动这类负载的问题，做 agent 决策推理的可关注。
http://arxiv.org/abs/2610.42148v1

**3. RoboArchitect：自动设计带持久记忆的机器人 agent**（arXiv）
把机器人 agent 的 harness（控制代码、何时调策略/工具）从手工搭建改为自动生成，并带持久记忆，对 agent 架构设计有参考价值。
http://arxiv.org/abs/2610.42141v1

**4. Hierarchical World Models with Implicit Dynamics**（arXiv）
用分层世界模型给具身 agent 做长程规划，缓解累积误差与搜索复杂度，和 agent 规划相关。
http://arxiv.org/abs/2610.42146v1

**5. Statewright：用可视化状态机约束 agent 行为路径**（GitHub）
通过状态机提升 agent 可靠性，关注 agent 编排/可靠性的人值得看。

**6. Rowboat：开源多 agent 系统 IDE**（GitHub）
面向 multi-agent 开发与调试，与 LLM agent / agent 工程直接相关。

**7. AiSOC：开源 AI 安全运营中心**（GitHub）
内置 LLM-agent 分诊、可回放决策账本，并自带面向 Claude/Cursor/Continue 的 MCP server，适合参考 agent 编排与 MCP 集成。
https://github.com/beenuar/AiSOC

**8. iFixAi：对 AI Agent 做独立审计**（GitHub）
回答“agent 是否在做该做的事”，120 秒内出结果，值得关注 agent 可靠性与评测方向。

**9. harvey：基于 Claude Code/Codex 的自主销售 agent**（GitHub）
端到端完成找客户、写邮件、跟进与约会议，是 agent 落地真实业务流程的完整样例。
https://github.com/ethanplusai/harvey

**10. OpenMontage：开源 agentic 视频生产系统**（GitHub）
含 700+ agent skill 与生产知识文件，可看作大规模 agent 上下文/技能工程的实际案例。

**11. Onyx：开源 chat UI**（Hacker News）
常被用作 RAG/agent 应用的前端与接入层，做 LLM 应用界面与上下文接入可参考。

**12. Kronos：面向金融市场“语言”的基础模型**（GitHub）
适合作为金融时序/文本建模的基座参考。
https://github.com/shiyu-coder/Kronos

---
*共 12 条，按重要性排序：agent 核心能力（长上下文、决策推理、架构自动化、规划）优先，其次为工程工具与落地样例，最后为领域基座模型。*


## 2026-11-03 · 📡 今日 AI 播报

# 今日播报 · Agent / LLM 前沿速览

**1. WebHarbor：为 GUI Agent 提供真实网站"停靠"环境**
针对 GUI web agent 评测与训练中内容漂移、合成环境覆盖不足的问题，提供稳定可交互的真实网站环境，直接关系 agent 环境构建。
http://arxiv.org/abs/2611.03634v1

**2. Statewright：用可视化状态机让 Agent 更可靠**
把 agent 行为约束为可验证的状态转移，正面回应 agent 可靠性这一核心痛点。

**3. AiSOC：开源 AI 安全运营中心（Agent + MCP 集成样例）**
内置 LLM agent 三元分诊、可回放决策账本，并自带 MCP server，是 agent 与 MCP 集成的直接参考。

**4. OpenMontage：首个开源 Agentic 视频制作系统**
含 700+ agent skill 与生产知识文件，可观察大规模 agent 技能与上下文的组织方式。

**5. Rowboat：面向多 Agent 系统的开源 IDE**
聚焦 multi-agent 编排的开发体验，属于 agent 工程化工具链。

**6. spec-kit：GitHub 官方规范驱动开发（SDD）工具包**
可用于给 agent 定义结构化任务规格与工作流。

**7. FADE：面向在线 RLVR 的自适应调度**
针对全对/全错样本浪费预算的问题做因子化能力–难度过滤，属 LLM 强化学习训练效率的实用改进。
http://arxiv.org/abs/2611.03625v1

**8. 推理并非都能泛化：RLVR 中可泛化推理策略的案例研究**
用可控方程求解框架研究 RLVR 能否让 LLM 习得可迁移的推理策略，对理解 agent 推理能力迁移有参考价值。
http://arxiv.org/abs/2611.03627v1

**9. nanochat：Karpathy 的百美元级 ChatGPT 复刻**
端到端最小 LLM 训练与推理栈，适合补齐 LLM 底层直觉。
https://github.com/karpathy/nanochat

**10. heretic：免训练修改语言模型行为**
无需训练即可调整模型行为（去审查、减谄媚等），关注其模型行为后处理思路。
https://github.com/p-e-w/heretic

**11. Onyx：开源 Chat UI**
常被用作 RAG/agent 应用的前端壳，便于快速搭建检索问答界面。

---
*共 11 条，按"agent 环境/可靠性 → 工程工具链 → 训练与推理研究 → 底层与模型行为"的重要性排序。*


## 2026-11-04 · 📡 今日 AI 播报

# 今日 AI 播报

开源工具，把 agent 流程从自由文本规划变成可审计的可视化状态机，是 context engineering 中“给 agent 划边界”的典型实践。

理解 LLM 训练/推理全链路的高信噪比最小实现样本。

含 12 条生产管线、100+ 工具、700+ agent skill，是把 AI coding assistant 扩展为多技能 agent 工作流的直接参考。

将多 agent 编排与调试做成可视化开发环境，可直接对比自身架构设计。

**5. 语言模型错齐行为的抑制与复发** [🔗](http://arxiv.org/abs/2611.05358v1)
构造两个故意错齐的模型生物，研究训练各阶段错误行为的抑制与复发，直接关联 LLM 对齐与 agent 安全。

**6. Direct Nash Optimization 实证研究** [🔗](http://arxiv.org/abs/2611.05373v1)
涉及 on-policy 采样与 LLM 评分，适合关注 agent 偏好对齐与训练回路者。

轻量后处理手法，可去审查、抑制 slop、降低谄媚。

**8. 从自主 agent 到「认知共生体」** [🔗](http://arxiv.org/abs/2611.05376v1)
探讨 agent 定位转向与 human-AI 协作范式。

**9. Scrapling：可扩展 Web Scraping 框架** [🔗](https://github.com/D4Vinci/Scrapling)
从单请求到大规模爬取，可作 RAG/agent 数据采集层候选。

**10. 模仿学习的不可知学习理论** [🔗](http://arxiv.org/abs/2611.05346v1)
比较判别式训练与生成式模仿学习的计算难度，为理解 imitation 本质提供框架。

---
*另：Onyx（开源 chat UI，常作 RAG/agent 前端壳层）[🔗](https://news.ycombinator.com/item?id=46045987)；FreeToken（桌面本地大模型 serving）[🔗](https://github.com/FlashML-org/FreeToken) 亦值得关注。*


## 2026-11-05 · 📡 今日 AI 播报

# 📰 今日 Agent / LLM 工程播报

**1. GitHub 官方发布 spec-kit：规格驱动开发（SDD）工具包**
GitHub 官方的 SDD 起步工具包，为 agent 驱动开发提供规格化流程支持，是从"prompt 驱动"走向"规格驱动"的重要信号。

**2. NVIDIA auto-ontology：面向 agent 工作流的语义图推理层**
在数据上构建语义图推理层的 Python 框架，提供确定性查询生成与更优上下文检索，直接服务 LLM/agent 的 context engineering。
🔗 https://github.com/NVIDIA/auto-ontology

**3. Statewright：用可视化状态机约束 AI agent 行为**
把 agent 可靠性问题转化为可调试的状态图，而非黑盒 prompt——agent 工程从"调 prompt"转向"控状态"的实用范式。

**4. 新论文：LLM 社交 agent 的上下文增强与选择性鲁棒性框架**
针对保义 prompt 扰动下 agent 行为漂移问题提出解决方案，直接对应 context engineering 与 agent 稳定性两大痛点。
🔗 http://arxiv.org/abs/2611.06914v1

**5. FrontierPhysics：端到端物理科研 agent 基准**
同时评估正确性与研究质量，补上现有基准只看固定问答/子任务的空白，是评测 LLM agent 长程科研能力的重要参考。
🔗 http://arxiv.org/abs/2611.06910v1

**6. BEAKER：自驱动化学实验室的具身多模态 agent 基准**
专家标注，覆盖感知—推理—受约束行动全链路，是具身 agent 在真实实验场景落地的评测样本。
🔗 http://arxiv.org/abs/2611.06911v1

**7. Rowboat：多 agent 系统的开源 IDE**
多 agent 编排是当前 agent 工程的核心痛点，该项目提供可视化开发体验，值得关注。

**8. OpenMontage：开源 agentic 视频生产系统（700+ agent skill）**
含 700+ agent skill 与生产知识文件，是借鉴大规模 agent 技能组织方式的实用样本。

**9. pr-agent：开源 PR 审查 agent**
观察真实 agent 工具设计与落地模式的实用样本。
🔗 https://github.com/The-PR-Agent/pr-agent

**10. scenario-labs/skills：通过 MCP 为 agent 提供多媒体生产能力**
为任意 AI agent 提供图像/视频/音频/3D 生成能力，是 MCP 工具化与成本控制的现成参考。
🔗 https://github.com/scenario-labs/skills

**11. Onyx：开源 RAG / agent 聊天 UI**
可作为自建 agent 应用的对话界面起点，是接入 RAG / LLM agent 的前端层。

---
*排序逻辑：官方背书 / 基础设施 > 核心方法论 > 评测基准 > 落地工具。共 11 条，已去重合并。*


## 2026-11-06 · 📡 今日 AI 播报

# 今日播报

**1. [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)** — 在数据之上构建语义图推理层的 Python 框架，为 LLM/agent 提供确定性查询生成与更可解释的上下文检索，直击 RAG 与 context engineering 的检索质量问题。

**2. [aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws)** — AWS 官方支持的 MCP servers、skills 与插件，展示云厂商如何为 agent 提供标准化工具接入层。


**4. [SwarmEvolve: Latent Agent Swarms for Evolutionary Discovery and Optimization](http://arxiv.org/abs/2611.08483v1)** — 用 LLM agent 群体做进化式程序搜索，并针对每轮长链推理的开销做优化，直接关系到 agent 编排与推理成本控制。


**6. [Unpacking the Compute Efficiency of Strong-to-Weak OPD against GRPO](http://arxiv.org/abs/2611.08453v1)** — 系统对比 on-policy distillation 与 GRPO 达到目标精度所需的训练 FLOPs，对 agent 训练中的算力预算与后训练路线选择有直接参考价值。


**8. [scenario-labs/skills](https://github.com/scenario-labs/skills)** — 通过 Scenario MCP 让任意 AI agent 调用图像/视频/音频/3D 生成能力，并含成本预估与品牌一致性控制，是 MCP + agent 工具编排的实用范例。

**9. [Scientist World: Grow a Research World for AI-Scientists](http://arxiv.org/abs/2611.08478v1)** — 为 AI-Scientist 构建可运行的研究环境（文献不再是只读），是 agent 在开放问题空间中长期运作的环境设计参考。

**10. [Towards interpreting any residual stream direction by scaling activation inversion](http://arxiv.org/abs/2611.08465v1)** — MAEM 用语言模型把 residual stream 方向映射回文本，突破语料库限制，适合做 LLM 内部表征与可解释性分析。

**11. [github/spec-kit](https://github.com/github/spec-kit)** — 辅助上手 SDD（规范驱动开发）等流程的工具包，与 agent 协作下的开发流程工程化相关。

**12. [Same Behavior, Different Mechanism: What Finite Experiments Can Certify About Integrated Information](http://arxiv.org/abs/2611.08469v1)** — 讨论有限、含噪干预下能对机制级量做出何种认证，对 LLM 可解释性与 AI 审计的方法论边界有警示意义。


> 排序思路：agent 工具接入层与官方 skill 生态（NVIDIA/AWS/Google）居前，其次是影响 agent 编排成本与可控性的关键技术（SwarmEvolve、Statewright、OPD vs GRPO），再往下是多 agent 工作流工具、MCP 工具编排范例与学术环境/可解释性研究，最后是通用可复用组件。RAG 检索与上下文工程仍是今日主线，云端与官方 skill 标准化趋势明显。


## 2026-11-08 · 📡 今日 AI 播报

# 今日播报

**1. Google 与 Anthropic 同日公开 Agent Skills 仓库，值得对照研究**
Google 官方发布 Agent Skills 集合，定义其产品与技术栈上的 agent 技能规范；Anthropic 同步公开自家 Skills 仓库，是理解"技能"这一 agent 能力封装范式的一手材料。两者对照可看清主流厂商对 agent 工具集成的不同设计取向。

**2. SwarmEvolve：用潜空间 agent swarms 做进化式程序搜索**
针对长链式思考每轮推理慢的问题，提出 LLM 引导的潜空间 agent swarms 来改进程序，面向 LLM agent 驱动的搜索与优化方向。
- http://arxiv.org/abs/2611.08483v1

**3. Scientist World：为 AI-Scientists 构建可运行的研究世界**
把文献与问题可执行化，直接对应 agent 环境与上下文工程，适合做科研 agent 平台的人参考。
- http://arxiv.org/abs/2611.08478v1

**4. Statewright：用可视化状态机约束 AI agent 行为**
把不确定的 agent 流程转成可验证的状态转移，直接对应 agent 可靠性与上下文控制问题。

**5. Rowboat：开源多 agent 系统 IDE**
适合观察 agent 编排、工具调用与开发工作流的工程化落地。

**6. MAEMs：从残差流方向反推最大化激活文本**
突破语料限制，对 LLM 可解释性与激活/上下文探针相关工作有参考价值。
- http://arxiv.org/abs/2611.08465v1

**7. 其余值得扫一眼**
- microsoft/VibeVoice：微软开源语音 AI，可作 agent 语音输入/输出候选组件 https://github.com/microsoft/VibeVoice


## 2026-11-09 · 📡 今日 AI 播报

# 📰 今日播报

**1. CPU-ARC：让 Agent 复用已完成的推理过程**
提出对 LLM agent 已完成推理做缓存复用，避免每个新问题从零推理，直击 agent 计算/上下文复用痛点。
http://arxiv.org/abs/2611.09891v1

**2. Statewright：用可视化状态机让 AI Agent 更可靠**
把"不可靠的 agent"工程化为可控流程，用状态机约束行为，值得关注其可控性设计思路。

**3. Rowboat：面向多 Agent 系统的开源 IDE**
多 agent 编排与上下文/工具管理的产品化形态，看 agent 工程如何落地成工具。

**4. On Agentic Manipulation Policies：Agent 化机械臂控制的可靠性对照**
系统分析通用 AI 模型作 agent 控制机械臂时相对 VLA/WAM 专家的可靠性，是"agent 化控制策略"的重要对照研究。
http://arxiv.org/abs/2611.09892v1

**5. TTRL 中多数投票伪标签的可靠性分析**
拆解多数投票伪标签的可靠性并做 DPO 分解，涉及 LLM 测试时自监督的监督信号质量问题。
http://arxiv.org/abs/2611.09872v1

**6. GRAC：图检索增强的手术场景描述生成**
用图结构检索增强做专业领域描述生成，是 RAG 检索结构与生成结合的落地案例。
http://arxiv.org/abs/2611.09866v1

**7. Onyx：开源聊天 UI**
常作 RAG/agent 应用的 UI 层与自托管入口，适合作为上下文工程的交互壳。

---
*排序依据：agent 推理复用与可控性（1–3）为主线，控制策略与监督信号（4–5）次之，垂直领域 RAG 与 UI 层（6–7）收尾。*


## 2026-11-10 · 📡 今日 AI 播报

# 📰 今日 Agent 前沿播报

### 🔧 工程与实践（GitHub / HN）
- **[anthropics/skills](https://github.com/anthropics/skills)** — Anthropic 官方 Agent Skills 仓库，定义 LLM agent 可复用技能的封装范式，做上下文/能力工程时值得直接对照。
- **[homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp)** — 用 MCP 把 Home Assistant 接入 Claude/ChatGPT 做配置自动化，是 MCP 落地的清晰样例。
- **[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts)** — Claude API 可部署应用快速上手集，适合看 agent 应用如何从 API 落地为真实服务。

### 🔬 研究前沿（arXiv）
- **[HiVe-Mem: 多模态 Agent 长历史记忆机制](http://arxiv.org/abs/2611.12872v1)** — 横向记忆扩展 + 纵向证据组合，针对长交互历史，可为 agent 记忆/上下文管理设计提供对照。
- **[Shortcuts and Boundaries: 可验证的 RL 失准与上下文安全学习](http://arxiv.org/abs/2611.12865v1)** — 研究奖励与上下文约束冲突导致的 reward hacking 与失准，直接关系 agent 安全与对齐。
- **[Is Persona Generalization Predictable?](http://arxiv.org/abs/2611.12864v1)** — 发现微调语言模型的 persona 泛化“on-the-line”现象，关乎 LLM agent 行为泛化与失准可预测性。
- **[受限信道下自适应量化 TD 学习](http://arxiv.org/abs/2611.12878v1)** — 分析带宽受限下的策略评估，对分布式/通信受限 agent 系统的通信-学习权衡有参考价值。

### 💡 其他值得一看
- **[daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** — LLM 驱动的多市场股票分析，展示多源数据 + 实时新闻 + 决策看板的完整 agent/RAG 信息流水线。

---
**今日主线**：Agent 的**可靠性/安全性**——工程侧（状态机约束、Skills 封装）与研究侧（RL 失准、persona 泛化、记忆机制）形成呼应，值得重点关注。


## 2026-11-11 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**1. Anthropic 官方发布 Agent Skills 仓库，示范可复用技能/提示资产组织**  
做 context engineering 时最该先读的参考，直接示范如何为 LLM agent 组织可复用技能。  

**2. arxiv·Contrastive Discovery：让 agent 在竞争解释间对比评估，而非单点验证假设**  
直接关系 agent 推理与科学发现流程设计的新范式。  
🔗 http://arxiv.org/abs/2611.14514v1

**3. Statewright：用可视化状态机约束 AI agent 行为、提升可靠性**  
agent 编排"可控性"问题的直接解法，值得与 LangGraph 等方案对比。  

**4. arxiv·AutoScaffold：用训练期 scaffold 弥补 RLVR 单一标量奖励的信息损失**  
对 LLM agent 训练与上下文提示工程均有参考价值。  
🔗 http://arxiv.org/abs/2611.14515v1

**5. Rowboat：开源多 agent 系统 IDE，把编排与调试做成可视化开发环境**  
构建 agent 工作流时值得参考的工具形态。  

**6. arxiv·Continual-ARC：面向"工作生命周期"的技能获取持续学习评测**  
针对现有 benchmark 只覆盖单域/单实例/单学习器家族的缺陷，适合关注 agent 长期学习评估者。  
🔗 http://arxiv.org/abs/2611.14505v1

**7. OpenSandbox：面向 AI agent 的安全沙箱运行时**  
agent 执行代码/工具时的隔离与扩展性是关键工程问题，值得评估。  
🔗 https://github.com/opensandbox-group/OpenSandbox

**8. ha-mcp：用 MCP 把 Home Assistant 接入 Claude/ChatGPT 等助手**  
MCP 协议落地的真实场景案例，可参考工具暴露与授权设计。  
🔗 https://github.com/homeassistant-ai/ha-mcp

**9. arxiv·Pyrite：蛋白质-配体 pose 排序 agent 的构建与 benchmark**  
1500 对 pairwise 排序 benchmark，是 agent 在科学任务中落地评测的实例。  
🔗 http://arxiv.org/abs/2611.14511v1

**10. claude-quickstarts：Claude API 可部署应用起步模板集（含 agent 示例）**  
适合快速摸清 agent 应用骨架与上下文组织方式。  
🔗 https://github.com/anthropics/claude-quickstarts

---

*其余条目（Onyx 聊天 UI、500-AI-Agents-Projects 案例索引）为辅助性资源，重要性略低，可按需查阅。*


## 2026-11-12 · 📡 今日 AI 播报

# 📰 今日 Agent 播报（2026-xx-xx）

**1. Anthropic 官方开源 Agent Skills 仓库**（GitHub +1032⭐）
一手了解 agent 技能封装与复用的参考实现，今日热度最高的 agent 生态项目。

**2. browser-use：AI agent 操控浏览器主流方案**
开源 Python 库 + 托管 agent API，构建 browser agent 的事实标准。
🔗 https://github.com/browser-use/browser-use

**3. AutoScaffold：用训练期 scaffold 改进 LLM 的 RLVR 学习**
把单标量奖励扩展为更丰富的训练信号，直接提升 agent 学习效率与信息利用率。

**4. Continual-ARC：跨"工作寿命"的技能获取 benchmark**
针对 agent harness 的持续学习评测，弥补现有 benchmark 单域、单次、单学习器族的局限。

**5. Pyrite：蛋白-配体构象排序 agent 与 benchmark**
1,500 对 pose 的 pairwise 排序任务，提供科学发现类 agent 的可复现评测范式。

**6. Contrastive Discovery：让 agent 在竞争假设间对比评估**
改进 agent 的假设选择机制，避免只否定单一解释的推理盲点。

**7. ha-mcp：MCP 落地智能家居的实用范例**（GitHub +645⭐）
用 Claude / ChatGPT 等 AI 助手配置与自动化 Home Assistant 的 MCP 服务。

**8. Statewright：用可视化状态机约束 agent 行为**
把 agent 控制流显式化，是 agent 编排 / 上下文工程的实用范式。

**9. Rowboat：多 agent 系统开源 IDE**
可直观观察多 agent 协作与编排，适合做 agent 架构参考。

---
**简讯**
- **SimpleEnglish**：让 LLM 按 ASD-STE100 规范写技术文档的轻量 agent skill → https://github.com/AminBlg/SimpleEnglish

---
**一句话总结**：今日重心在 **agent 技能/工具生态（skills、browser-use、MCP）** 与 **RL/持续学习的训练侧改进（AutoScaffold、Continual-ARC）** 两条主线。

> 注：日期占位请按实际发布时填入；arxiv 编号（2611.*）保留原文。


## 2026-11-13 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 研究前沿

**1. CoReMem：让 coding agent 学会"权衡记忆成本"**
为连续编码任务设计可内部化成本的记忆机制，使 agent 在未知下一任务时权衡记忆读写成本与未来价值，直接关系 agent 长期上下文工程。
🔗 http://arxiv.org/abs/2611.17316v1

**2. 上下文归因新方法：sketched LOO 定位 prompt 关键 token**
用远少于 n 次模型评估定位 prompt 中的关键 token，对 RAG 与 context engineering 的 prompt 调试非常实用。
🔗 http://arxiv.org/abs/2611.17313v1

**3. AgentSSL：MLE agent 能否利用无标签数据**
把 agent 自动化 pipeline 设计从纯监督扩展到半监督场景，拓展 agent 在数据稀缺域的应用边界。
🔗 http://arxiv.org/abs/2611.17323v1

**4. ArchSpace：LLM 架构研究的记录与评审平台**
系统化沉淀架构创新知识，对关注模型架构与 agent 底层能力演进有参考价值。
🔗 http://arxiv.org/abs/2611.17332v1

## 🛠️ 工具与项目

**5. SkillSpector：agent skills 安全扫描器（NVIDIA）**
检测 Claude Code、Codex 和 MCP skills 中的漏洞、提示注入与供应链风险，安装前值得过一遍。

**6. Statewright：用可视化状态机约束 agent 行为**
提高可靠性，直接对应 agent 编排与可控性，是 context/流程工程的可落地参考。

**7. Rowboat：开源多 agent 系统 IDE**
可观察其如何组织 agent 上下文、工具与协作流程，适合做 agent 架构选型。

**8. ha-mcp：MCP 落地智能家居控制**
通过 MCP 让 Claude/ChatGPT 等助手配置和自动化 Home Assistant，是 MCP 的实用参考实现。

## 💡 应用观察

**9. last30days-skill：跨源话题研究 agent skill**
跨 Reddit、X、YouTube、HN 等源研究话题并合成有据摘要，适合观察 agent 化检索与信息综合的模式。

**10. daily_stock_analysis：LLM 驱动多市场股票分析**
整合多源行情、实时新闻和自动推送，是 LLM agent 在金融分析流水线中的完整案例。

**11. oh-my-hermes：主打"AI coworkers"协作的 agent**
可作为多 agent 编排与协作形态的观察样本。

**12. Onyx：开源聊天 UI**
常被用作 RAG/agent 前端，可参考其接入检索与工具调用的工程实践。

---
*今日主线：agent 记忆/上下文工程（CoReMem、sketched LOO）、agent 可控性与安全（Statewright、SkillSpector）、以及 MCP 生态落地（ha-mcp）。*


## 2026-11-14 · 📡 今日 AI 播报

# 📰 今日 Agent / Context Engineering 播报

**1. headroom：LLM 输入前的上下文压缩层（github_trending）**
在工具输出、日志、文件和 RAG 分块进入 LLM 前压缩（编码 agent 省 20% token，JSON 省 60–95%），直接关系 context engineering，提供库/代理/MCP server 三种形态。

**2. Rowboat：面向多 agent 系统的开源 IDE（hackernews）**
直接对标 agent 开发工具链，可重点看其多 agent 协作与调试体验。

**3. Statewright：可视化状态机约束 AI agent 行为（hackernews）**
用状态机提升 agent 可靠性，agent 编排与可验证性方向值得关注。

**4. system_prompts_leaks：主流 agent 系统提示词合集（github_trending）**
汇集 ChatGPT、Claude、Gemini 等及各类 agent 工具的完整系统提示词，是研究 agent 提示与 context 设计的实战素材。
https://github.com/asgeirtj/system_prompts_leaks

**5. claude-code-templates：Claude Code 组件注册表与 CLI（github_trending）**
涵盖 agents、commands、skills、hooks、MCPs 等可复用组件，是搭 LLM agent 工具链的组件来源。

**6. CoReMem：为连续编码任务内化成本记忆（arxiv）**
为 coding agent 设计写入/读取成本内化、面向未知后续任务的记忆选择机制，直接关系 agent context/memory 工程。

**7. Sketching Language Models for Context Attribution（arxiv）**
用 sketching 近似 leave-one-out 归因，低成本定位 prompt 中影响输出的 token，对 context engineering 与 prompt 调试有直接价值。

**8. AgentSSL：MLE agent 能否利用无标注数据（arxiv）**
研究 agent 在非全监督场景下自动化 ML 流水线，填补 agent 利用无标注数据的空白。

**9. claude-plugins-official：Anthropic 官方插件目录（github_trending）**
高质量 Claude Code 插件目录，可作 agent/插件生态的权威参考。

**10. mcp-for-blender：通过 MCP 控制 Blender（github_trending）**
用任意 LLM 经 MCP 控制 Blender 3D 的社区插件，是 MCP 作为 agent 外部工具接入标准的典型示例。

**11. AIConsole：开源桌面 AI 编辑器（hackernews）**
支持自定义 workflow，可看其 agent 工作流编排与工具调用设计。

**12. Onyx：开源 chat UI（hackernews）**
可作 RAG/agent 应用的前端与对话层参考实现。

---
*排序原则：context/memory 工程与 agent 工具链（1–5）优先，其次为学术方法（6–8），生态/示例类（9–12）收尾。*


## 2026-11-15 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报（按重要性排序）

## 🔧 Agent 工程与工具生态
4. **Claude-BugHunter** — 含 82 skills、15 slash commands、681 披露报告模式的漏洞挖掘 skill bundle，研究大规模 skill 组织与实战编排的样本。[链接](https://github.com/elementalsouls/Claude-BugHunter)

## 🧠 Context / Memory Engineering

## 🧪 评测与安全
8. **NVIDIA/SkillEvaluator** — 评估 agent skills 的多层框架，可测技能对 agent 行为的实际影响，少见的现成评测工具。[链接](https://github.com/NVIDIA/SkillEvaluator)
9. **microsoft/PyRIT** — 微软开源 AI 红队工具包，支持自动化扫描与多轮自适应攻击，关联 agent 安全测试。[链接](https://github.com/microsoft/PyRIT)

## 📚 研究前沿

## 💬 基础设施

---
*说明：已将"HN 开源工具"与"GitHub trending"中同属 agent 工程生态的条目合并归类，共 11 条，去重后按工程落地→上下文→评测安全→研究→基础设施排序。*


## 2026-11-16 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔧 工程与编排

1. **Statewright** — 用可视化状态机约束 AI agent 行为，让 agent 可靠性可设计、可验证，直击 agent 编排痛点。

2. **AutoSwarm** — HKUDS 推出的多 agent 协作框架，主打突破上下文障碍，切中 context engineering 与 agent 编排核心。
   https://github.com/HKUDS/AutoSwarm

3. **fastmcp** — 构建 MCP 服务器与客户端的 Python 框架，搭建 MCP 服务时最直接的工程选型。
   https://github.com/PrefectHQ/fastmcp

4. **claude-code-templates** — 涵盖 agents、commands、MCP、hooks 的 Claude Code 组件注册表与 CLI，便于快速装配 agent 工具链。

## 📊 评估与技能

5. **SkillEvaluator** — NVIDIA 的 agent 技能评估框架，含质量门禁与实时行为评估，补足 agent 效果度量这一环。

6. **WeightBench** — 把 LLM 当作"权重空间程序员"的基准测试，评估其读取、修复、生成网络权重的能力，是 LLM 操作模型参数的新方向。
   http://arxiv.org/abs/2611.18553v1

7. **Claude-BugHunter** — 82 个 Claude Code 技能的实战包，可作为 agent 技能工程与红队场景的参考样本。

## 🤖 训练与学习

8. **Training Reasoning Models in Simulation to Natively Use Real Robots** — 开放权重模型在仿真中训练推理以原生驱动机器人 agent，缩小与闭源前沿差距，对 agent 训练范式有直接参考价值。
   http://arxiv.org/abs/2611.18562v1

9. **Imitation Bootstrapped Multi-Agent RL** — 用轮流行为演示引导多智能体 RL，解决单人难以同时遥操作多 agent 的示范瓶颈。
   http://arxiv.org/abs/2611.18543v1

## 🧩 应用脚手架

10. **Rowboat** — 面向多 agent 系统的开源 IDE，构建 agent 工作流时的工程化参考。

11. **Onyx** — 开源 chat UI，可作 RAG 与 agent 应用的对话前端脚手架。

---
*共 11 条 · 按重要性降序 · 已去重*


## 2026-11-17 · 📡 今日 AI 播报

# 今日 AI Agent 播报

**1. NVIDIA 开源 SkillEvaluator：为 agent skill 建立可测性框架**

**2. ViRA：用交叉输入相对策略优化训练超高分辨率视觉 agent**
针对视觉 agent“凭常识作答而非读证据”的通病，以 cross-input 相对策略优化强化证据阅读，是视觉 agent 训练信号设计值得关注的一篇。http://arxiv.org/abs/2611.21605v1

**3. VLM 如何规划“下一步看哪里”的内部机制被揭示**
研究拆解了 VLM 描述图像前的规划机制（含 binding head 等四部分），对理解多模态 agent 的注意力与决策规划有直接参考价值。http://arxiv.org/abs/2611.21600v1

**4. Statewright：用可视化状态机提升 agent 可靠性**

**5. Rowboat：面向多 agent 系统的开源 IDE**

**6. 物理索引专家记忆：缓解持续 RL 中的灾难性遗忘**
用进化搜索生成 specialist 作为可复用记忆，配合环境检测缓解灾难性遗忘，与 agent 长期记忆/持续学习相关。http://arxiv.org/abs/2611.21598v1

**7. ffmpeg-skill：MCP 与实际工具链结合的实用范例**
面向编码 agent 的本地视频编辑 skill，含 42 个 FFmpeg 工具 + MCP server。https://github.com/kajisho5/ffmpeg-skill

**8. Claude Code Templates：agent 生态组件的注册表与分发**

**9. Paper Orchestra：多 agent 自动撰写 AI 研究论文**
Google Research 的多 agent 框架，可观察多 agent 分工与长上下文协作设计。https://github.com/google-research/paper-orchestra

**10. Claude-BugHunter：大规模 skill 编排的安全测试包**

**11. last30days-skill：多源检索 + grounded 总结的 agent skill**

**12. Onyx：开源 chat UI，可作 RAG/agent 应用前端底座**

**13. 从 CoT 示范学习自回归生成器的 bagging 算法**
研究如何从 CoT 示范中学习 next-token 生成器，给出基于 bagging 的简单算法，对 CoT 训练方法有理论参考意义。http://arxiv.org/abs/2611.21597v1


## 2026-11-18 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. 高分开源潮：Agent 工具化与评测框架集中爆发**
NVIDIA 开源多层级 Agent Skill 评估框架 **SkillEvaluator**，含质量门禁、语义重叠检测与实时行为评测，直击"技能到底有没有用"的度量痛点；同期 Google 开源多 Agent 论文写作框架 **paper-orchestra**，展示 agent 编排在长程任务上的工程化路径。两者共同标志 agent 从"能跑"走向"可衡量、可生产"。

**2. 评测警示：Coding Benchmark 高分 ≠ 实际完成更多工作**
最新研究用真实事件对比编码模型 benchmark 分数与实际工作量，揭示评估指标与实用效能的脱节，对做 agent 评测与基准选型的人有直接警示价值——与上面 SkillEvaluator 的"度量"主题形成呼应。
🔗 http://arxiv.org/abs/2611.23216v1

**3. 可视化与 IDE 化：Agent 可靠性从"约束"与"体验"两端破局**
**Statewright** 用可视化状态机约束 agent 行为，把不确定性收敛成可调试的状态转移图；**Rowboat** 提供开源多 agent 系统 IDE，带来类 Cursor 的编排开发体验。一个管"可靠"，一个管"好用"。

**4. MCP 工具化落地范例：ffmpeg-skill 直供主流编码助手**
带机器可读契约与 MCP server 的本地视频编辑技能，42 个 FFmpeg 工具直供 Claude Code/Cursor/Codex，是 MCP 工具化落地的清晰样板，可与下方 dograh 的 MCP 原生平台对照看生态走向。

**5. Agent 实时多模态与语音链路：工程瓶颈受关注**
Spool 提出面向视觉无障碍 agent 与机器人场景的低延迟流式 VLM 推理方法；开源自托管语音 AI 平台 **dograh** 以 MCP 原生 + 可视化工作流 + 自带密钥的方式，展示 agent 与实时语音/电话链路的集成。具身与实时交互的工程化正在提速。
🔗 http://arxiv.org/abs/2611.23228v1 ｜ https://github.com/dograh-hq/dograh

**6. Agent 联网检索与前端入口：参考实现补齐**
**last30days-skill** 跨 Reddit/X/YouTube/HN/Polymarket 检索并合成带依据摘要，可作为 agent 联网检索 + 上下文聚合的参考实现；开源聊天 UI **Onyx** 可作为 RAG/LLM agent 的前端入口并接入自有模型与知识源。

**7. 前沿追问：能力增强后的 Agent 还需被"教"如何自我改进吗？**
研究探讨能力增强后的 LLM agent 是否仍需人工规定自我改进方式，直接触及 agent 自主优化范式的边界，值得关注 agent 自我进化方向的研究者阅读。
🔗 http://arxiv.org/abs/2611.23219v1

---
*说明：已按重要性排序并合并同主题条目（评测度量、编排工具、MCP/语音链路、检索与前端）。*


## 2026-11-19 · 📡 今日 AI 播报

# 📰 今日 Agent 与 LLM 工程播报

**1. Agentic Harness Engineering：以需求为中心的 harness 自动演进**
提出自动演进 agent harness 的方法，弥补现有方案忽略隐式需求、仅用单一 agent 改 harness 的缺陷，直接关系 LLM agent 工程化落地。
http://arxiv.org/abs/2611.24924v1

**2. NVIDIA/SkillEvaluator：多层级 agent skill 评估框架**
涵盖质量门禁、安全扫描、语义重叠检测与行为影响评估，做 agent 能力评测与 CI 集成时的高价值参考。

**3. CLI-Anything：让所有软件 "agent-native" 的 CLI-Hub**
关乎 agent 与外部工具的接口与上下文设计，是 agent 生态互操作的趋势方向。

**4. On Evaluating User Simulators for Interactive Agents**
系统审视交互式 agent 评测中用户模拟器的质量问题，指出既有框架未必能发现真实失败，对 agent 评测与上下文设计有直接参考价值。
http://arxiv.org/abs/2611.24892v1

**5. ffmpeg-skill：42 个 FFmpeg 工具封装为 MCP server**
把工具封装成机器可读契约供编码 agent 调用，是 MCP + 本地工具的清晰落地样例。

**6. paper-orchestra：自动化 AI 论文写作的多 agent 框架**
展示多 agent 编排与上下文协作的实际落地方式。

**7. last30days-skill：多源抓取 + 有据摘要的 agent skill**
跨 Reddit/X/YouTube/HN/Polymarket 综合成有依据摘要，是 "agent + 检索增强" 多源 RAG 的实用样例。

**8. Jailbreak Detection via Contrastive Prototype Structures**
用对比学习表征 + 原型推断做越狱/有害提示检测，无需额外下游分类器，属 LLM 部署安全与表征复用方向。
http://arxiv.org/abs/2611.24936v1

**9. Statewright：用可视化状态机约束 AI agent 行为**
把 agent 流程显式建模以提升可靠性、减少失控，值得看其设计思路。

**10. Rowboat：面向 multi-agent 的开源 IDE**
值得关注其编排与调试多 agent 的开发体验设计。

**11. Trait Theory of Reviewer Value in Human-AI Cognitive Systems**
从元认知校准角度解释人在人机协作决策中的增量价值，对设计人机协同 agent 与评审环节有启发。
http://arxiv.org/abs/2611.24932v1

**12. Onyx：开源聊天 UI**
适合作为接 LLM/RAG 后端的前端壳，开箱即用的对话界面与部署方式值得看。

**13. AIConsole：可自定义工作流的开源桌面 AI 编辑器**
值得看它如何把 agent/工作流配置落到本地桌面工具。

---
*共 13 条，按重要性降序排列；已合并重复主题（agent 评测、MCP 工具、多 agent 编排等）。*


## 2026-11-20 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 研究前沿

**1. 前沿 Agent 直接控制机器人的能力边界被系统评测**
AgentRoboCritic 脱离「看成功率」的粗粒度指标，系统评测多模态 agent 用底层数值动作直接控制机器人的能力，是了解 agent 在真实机器人控制上极限的重要参考。
http://arxiv.org/abs/2611.26613v1

**2. LLM 在软件漏洞研究中的能力演进全景梳理**
SoK 论文系统化评估 LLM agent 在漏洞发现、验证、修复上的能力演进与证据可靠性，做安全 agent 或评测 benchmark 时可直接当全景参考。
http://arxiv.org/abs/2611.26601v1

**3. 混合架构 LLM 服务的高效缓存方案**
TideCache 用透明缓存管理 + 分层流式传输，应对异构 KV cache 随上下文与并发变化的需求，与长上下文/agent 推理的服务效率直接相关。
http://arxiv.org/abs/2611.26619v1

**4. 用 Agent 试玩驱动游戏自动设计**
PlayCraft 让视觉 agent 试玩游戏来驱动自动化设计与调优，把「agent 作为设计反馈回路」真正落地，对 agent 驱动内容生成/迭代有参考价值。
http://arxiv.org/abs/2611.26624v1

## 开源项目

**5. 用可视化状态机让 AI Agent 更可靠**
Statewright 以可视化状态机约束 LLM agent 行为，是 agent 控制流/上下文工程的可借鉴实现。

**6. 多 Agent 系统的开源 IDE**
Rowboat 面向多 agent 系统，值得看其 agent 编排与上下文管理设计。

**7. Agent 定义的工具无关化实践**
wshobson/agents 用 Markdown 编写 agents/skills/commands，可跨 Claude Code/Cursor/Copilot 自动适配——重点看它如何做工具无关化与评测。

**8. 把软件改造成 Agent 原生 CLI 层**
HKUDS/CLI-Anything 提供 CLI-Hub，把软件封装为 agent 可直接调用的 CLI，对工具接口与工具调用设计有直接参考价值。

**9. 大规模安全 skill 库的组织范式**
Claude-BugHunter 打包 82 个 skill 与 681 条漏洞模式，是看大规模 skill/context 组织与领域知识注入的实践样本。

**10. 多阶段 agent 编排与长流程 context 管理实例**
academic-research-skills 覆盖研究→写作→评审→修订全流程，是长流程 agent 编排的现成参考。
https://github.com/Imbad0202/academic-research-skills

**11. 多源检索聚合的 RAG 式 agent 工作流样例**
last30days-skill 跨 Reddit/X/YouTube/HN 做主题检索再合成摘要，是典型的检索+多源聚合 agent 工作流。

**12. 开源聊天界面作为 RAG/Agent 前端参考**
Onyx 可作为 RAG/agent 应用的前端与接入层参考。


## 2026-11-21 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**1. 前沿 Agent 直接控制机器人的能力基准发布**
AgentRoboCritic 评估多模态 LLM agent 直接输出底层动作控制机器人的能力，超越 episode 级成功率，细粒度揭示成功/失败模式，是衡量 agent 真实控制能力的关键基准。

**2. LLM 在软件漏洞研究中的能力演进全景梳理（SoK）**
系统化汇总 LLM-based agent 在漏洞发现、验证、修补上的能力演进，整合论文与厂商报告证据，快速建立 agent 在安全领域的能力边界认知。

**3. 开源跨工具 Agent 插件集：wshobson/agents**
一次用 Markdown 编写，通过生成器适配 Claude Code、Codex CLI、Cursor 等多工具的 agent/skill/command 插件，附验证与 evals，是跨工具 agent 配置的高质量参考。

**4. Claude Code 安全测试 skill 包：Claude-BugHunter**
含 82 个 skill、15 个 slash command 与漏洞模式库，是 skill/command 组织方式与安全 agent 工作流的高密度样本。

**5. 多 agent 系统开源 IDE：Rowboat**
把 agent 编排、调试整合进统一工作台，直接对应 agent 开发流程。

**6. 让软件"agent-native"的 CLI-Hub：CLI-Anything**
主打所有软件接入 agent 的接口设计方向，值得关注其工具化思路。

**7. 混合架构 LLM 高效 serving：TideCache**
用透明缓存管理与分层流式处理应对异构 KV cache 随上下文/并发的波动，与 context engineering 的推理成本直接相关。

**8. 联网检索合成调研 skill：last30days-skill**
跨 Reddit、X、YouTube、HN、Polymarket 与网页做主题调研并产出有据摘要，是 agent 联网检索+合成的现成范例。

**9. 用可视化状态机约束 Agent：Statewright**
把 agent 可靠性问题转成可检查的状态图，而非依赖 prompt。

**10. 运维场景落地参考：opensre**
面向 CI/CD 可靠性的开源 agent，可作为 agent 落地运维/排障的参考实现。
🔗 https://github.com/Tracer-Cloud/opensre

---
*其他略：PlayCraft（agent 试玩驱动关卡设计）、Onyx（开源 chat UI，可作 RAG/agent 前端壳）——如需可展开。*


## 2026-11-22 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**1. 前沿 Agent 直接控制机器人的细粒度诊断**
AgentRoboCritic 不只统计 episode 成功率，而是用细粒度诊断揭示前沿多模态 agent 以低层数值动作控制机器人时"怎么成功/怎么失败"，对理解 agent 真实控制能力很有参考价值。

**2. 让 Agent 试玩并调优生成游戏**
PlayCraft 让视觉 agent 实际试玩生成的游戏、据体验自动调优，把 agent 从"生成者"变为"评估+迭代"环节，是 agent-in-the-loop 设计的可借鉴范式。

**3. LLM Agent 软件漏洞研究能力演进系统综述（SoK）**
聚合散落于论文与厂商报告中关于漏洞发现、验证、修复的结论，适合快速建立该 agent 应用方向的整体认知。

**4. 混合架构 LLM 的高效推理服务**
TideCache 针对异构 KV cache 做透明管理与分层流式，直接关系长上下文/高并发下的推理成本与吞吐，是 context engineering 落到服务层的工程参考。

**5. Statewright：用可视化状态机约束 Agent 行为**
提升 agent 可靠性，想让流程可预测、控制 agent 失控的值得一看。

**6. Rowboat：面向多 Agent 系统的开源 IDE**
做 agent 编排/开发工具链的直接相关。

**7. wshobson/agents：跨平台可复用 Agent 打包样本**
带生成器与 eval 的 Markdown agent/plugin/skill 集合，适配 Claude Code、Codex CLI、Cursor 等多家客户端，适合研究跨平台 agent 打包与验证。

**8. CLI-Anything：把软件变成 agent-native CLI-Hub**
为 LLM agent 提供统一工具调用入口，对 context/tool 接口设计有直接参考价值。

**9. Claude-BugHunter：大型 context/skill bundle 工程化案例**
含 82 个 skill、15 个 slash command 和 681 条披露报告模式的 Claude Code 技能包。

**10. last30days-skill：检索增强型 Agent Skill 落地形态**
跨 Reddit/X/YouTube/HN/Polymarket 检索并汇总。

**11. opensre：面向 CI/CD 可靠性的运维 Agent**
适合观察 agent 在运维/流水线场景中的 context 获取与决策闭环。

**12. Onyx：开源 Chat UI**
常被用作 RAG/agent 应用前端层，搭 LLM 应用界面可参考。

---
*已去重合并（arxiv 4 条、HN 3 条、GitHub Trending 5 条），按"研究洞察 → 工具链/工程范式 → 应用前端"重要性排序。*


## 2026-11-23 · 📡 今日 AI 播报

# 📅 今日 AI 播报

## 🔬 研究前沿

**MemOnce：面向 LLM 的可扩展记忆架构**
针对长程/持续交互场景，解决 KV cache 线性显存增长问题，与 agent 长期记忆和 context engineering 高度相关。
http://arxiv.org/abs/2611.27973v1

**Topology Hub Optimal Transport：以 Flash 速度消除长上下文稀释**
用稀疏注意力/最优传输方案解决长上下文检索中的"稀释"问题，直击 RAG 与长上下文 context engineering。
http://arxiv.org/abs/2611.27951v1

**Model Carving：训练能自优化拓扑的 Transformer**
让 Transformer 在训练中自优化子层拓扑，属模型结构层面的自动化优化思路，可关注其与 LLM agent 架构搜索的潜在关联。
http://arxiv.org/abs/2611.27962v1

## 🛠 Agent 工具与工程

**Statewright：用可视化状态机约束 AI agent**
让 agent 流程更可控可调试，直接切中 agent 可靠性这一核心痛点。

**Rowboat：面向多 agent 系统的开源 IDE**
可搭建、调试多 agent 编排，是少见的 multi-agent 开发工具链。

**CLI-Anything：让所有软件"agent-native"的 CLI-Hub**
关注 CLI 作为 agent 工具接口的设计，与 agent 工具生态/context engineering 直接相关。

**wshobson/agents：跨工具 agent/skill 工程化集合**
用 Markdown 写一次、经生成器适配 Claude Code/Codex CLI/Cursor 等多工具的 plugins、agents、skills，含校验与 eval，适合参考 agent/skill 的跨工具工程化。

**Claude-BugHunter：Claude Code 的 bug 猎取/红队 skill 合集**
82 skills、681 条披露报告模式，是"agent 技能包 + 漏洞知识"增强 agent 能力的典型范例。

**last30days-skill：跨平台检索综合的 agent skill**
跨 Reddit/X/YouTube/HN 等检索并综合成有据摘要，是"检索 + 综合"型 agent 工作流的实操样例（近 RAG 思路）。

## ⚙️ 落地场景

**Onyx：开源 chat UI**
可接自己的 LLM/RAG 后端搭建对话应用，适合作为 RAG/agent 前端起点。

**opensre：开源 CI/CD 可靠性 agent**
展示 agent 在运维/可靠性场景的落地方式。


## 2026-11-24 · 📡 今日 AI 播报

# 📰 今日 Agent 播报

**1. LLM 置信度“说一套、想一套”，agent 自校正设计需警惕**
arXiv 论文揭示：LLM 在 agentic reasoning 中被注入不确定性 token 时会跟着走，但口头置信度无法真实反映内部不确定性——直接影响 agent 的错误回退与自校正机制设计。
🔗 http://arxiv.org/abs/2611.31228v1

**2. 跨工具 agent 抽象的高信噪参考：wshobson/agents**
用 Markdown 编写、覆盖 Claude Code / Codex CLI / Cursor 等多工具的 plugins/agents/skills/commands 集合，附生成器与评测，适合研究 agent 抽象与复用。

**3. 让所有软件 agent-native：HKUDS/CLI-Anything**
主张通过 CLI-Hub 把软件变成 agent 可调用接口，直接对应 LLM agent 与工具/MCP 式接口打通的核心命题。

**4. 可视化状态机约束 agent：Statewright**
用状态机让 AI agent 行为更可靠、可控，是 agent 编排与可靠性方向的实操参考。

**5. 多 agent 系统 IDE：Rowboat（开源）**
适合观察多 agent 工作流如何被工程化落地。

**6. 多源检索→接地总结的实战样例：last30days-skill**
跨 Reddit、X、YouTube、HN、Polymarket 和网页做主题调研并合成有据摘要，是 context engineering 的典型案例。

**7. VLA 结构化剪枝：如何保住 CoT 推理与动作能力**
研究自动驾驶 VLA 剪枝时保留推理与动作能力的方法，对压缩推理型 agent 的上下文/算力预算有直接借鉴。
🔗 http://arxiv.org/abs/2611.31240v1

**8. 大规模 agent skill 库的组织范式：Claude-BugHunter**
84 个 skills、15 个 slash commands、681 条披露报告模式的红队技能包，展示领域知识如何大规模注入 agent。

**9. 多阶段 agent 工作流与上下文交接：academic-research-skills**
面向 Claude Code 的“研究→写作→评审→修订→定稿”学术流程技能集。

**10. Agent 落地运维：opensre（开源 CI/CD 可靠性 agent）**
适合对照 RAG/上下文在可观测性数据上的应用实例。

**11. Agentic AI 落地真实网络：意图→控制动作链路**
将高层意图翻译成网络控制动作，是 agent 在真实系统中“意图→行动”的参考案例。
🔗 http://arxiv.org/abs/2611.31223v1

**12. 开源 chat UI：Onyx**
可作为 RAG/LLM agent 应用的前端与对话接入层参考。

---
*共 12 条，按「认知/方法论 → 工程基础设施 → 领域落地」重要性排序。*


## 2026-11-25 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. CoT-Proxy：跨格式迁移蒸馏长程策略**
用跨格式迁移把强教师模型的思维链蒸馏进长程 agent 策略，直接关乎 LLM agent 的训练信号来源与效率。
http://arxiv.org/abs/2611.33148v1

**2. iWAM：无需显式未来预测的高效世界模型动作预测**
世界动作模型跳过显式未来预测、直接高效预测动作，是世界模型 agent 路线的实时化尝试，关注其如何替代昂贵的"想象"。
http://arxiv.org/abs/2611.33141v1

**3. Statewright：用可视化状态机约束 AI agent**
让 agent 更可靠、可调试，是 agent 编排与可靠性方向的实用方案。

**4. wshobson/agents：多平台复用的 agent 配置集**
一套跨 Claude Code、Cursor、Copilot 复用的 Markdown 插件/agent/skill 定义，含生成器与 evals，示范如何用单一源维护多平台 agent 配置。

**5. CLI-Anything：让所有软件成为 agent 原生**
CLI-Hub 项目，为 LLM agent 提供统一命令行工具接入层，与 MCP/工具集成思路直接相关。

**6. Rowboat：开源 multi-agent 系统 IDE**
图形化搭建、调试多 agent 工作流，直接对应 agent 开发工具链。

**7. Exploratory Midtraining：面向机器人策略的探索式中训练**
用 midtraining 覆盖多样底层行为以支撑自主改进，与 agent 探索/自提升阶段的行为覆盖问题同构。
http://arxiv.org/abs/2611.33130v1

**8. BriConstrain：几何约束解码生成积木装配**
给 LLM 生成加几何约束解码，保证输出合法有效，是 constrained decoding 用于结构化 agent 输出的可借鉴案例。
http://arxiv.org/abs/2611.33135v1

**9. opensre：面向 CI/CD 可靠性的开源 agent**
展示 agent 在运维/可观测性场景的落地形态。

**10. last30days-skill：多源检索合成摘要 agent 技能**
跨 Reddit/X/YouTube/HN/Polymarket 抓取并合成摘要，是 RAG + 多源检索的实用技能范例。

**11. Onyx：开源 chat UI**
可作为 LLM agent/RAG 应用的前端与对话层，接自建模型或检索后端时省去从零做界面。

**12. Claude-BugHunter：大规模 Claude Code 安全技能包**
含 84 个 skill、15 个 slash command，是较大规模的 agent skill 编排实例（偏红队场景）。

---
*共 12 条，按重要性排序：训练/世界模型前沿 → agent 编排与工具链 → 具体落地场景*


## 2026-11-26 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🔬 研究前沿

**1. Tokenisation 复杂度边界被证：目标函数不存在多项式时间常数近似**
论文证明 LLM 分词目标函数不存在多项式时间常数近似算法（除非 P=NP），直接划定了分词器设计的理论复杂度边界。
→ http://arxiv.org/abs/2611.34938v1

**2. Agent 监控评估方法存在系统性偏差**
研究指出用攻击策略生成对话来评估 AI agent 监控器会低估漏报率，做 agent 安全/监控评估时需警惕此陷阱。
→ http://arxiv.org/abs/2611.34934v1

**3. Mixture-of-Loops Transformer 改进循环架构效率前沿**
重新设计循环 Transformer 相邻循环间的传递机制，提升表达能力-效率前沿。
→ http://arxiv.org/abs/2611.34923v1

**4. μ-Bench：多用户语音 Agent 联合任务基准**
提出共享空间中多用户语音 agent 联合任务完成的评测基准，覆盖权限/隐私/任务约束。
→ http://arxiv.org/abs/2611.34920v1

**5. 难数学题的多样化替代推理轨迹生成**
针对轨迹稀疏问题生成多样化替代推理轨迹，属于 LLM 推理 post-training 数据构造方法。
→ http://arxiv.org/abs/2611.34928v1

## 🛠️ 工具与开源

**6. Statewright — 用可视化状态机约束 Agent 行为**
把 agent 编排从自由文本 prompt 变成可调试的结构化状态图，提升可靠性与可控性。

**7. Rowboat — 多 Agent 系统开源 IDE**
为多 agent 编排提供可视化开发与调试入口，贴近 agent 工程化落地。

**8. Onyx — 开源 Chat UI**
可作为 RAG/agent 应用的前端对话层基座，方便快速搭建带检索的对话界面。

**9. wshobson/agents — 跨工具复用的 Agent 定义**
用 Markdown 编写、经生成器适配 Claude Code、Codex CLI、Cursor 等工具，带验证与 evals。

**10. HKUDS/CLI-Anything — 让软件原生支持 Agent**
目标让所有软件具备 Agent-Native 能力并提供 CLI-Hub，关乎 agent 如何接管现有软件。

**11. 安全与研究场景的 Agent Skill 实战样本**

---
*共 11 条 · 研究 5 条 / 工具 6 条*


## 2026-11-27 · 📡 今日 AI 播报

# 📰 今日 AI 播报

## 🔬 研究前沿





## 🛠️ 工具与工程实践







## 📚 学习与参考

**11. minimind：两小时从零训练 64M 小模型** — 完整教程，便于低成本理解 LLM 训练流程，为 agent 底层模型选型与自建提供上手路径。 [github](https://github.com/jingyaogong/minimind)

**12. autoclip：本地优先 AI 视频剪辑（内置 MCP server）** — 可作为 MCP 集成与本地 agent 工具链的实例参考。 [github](https://github.com/zhouxuoka/autoclip)


## 2026-11-28 · 📡 今日 AI 播报

# 📰 今日 AI 播报（2026-XX-XX）

## 🔬 研究前沿

**1. Agent 监控评估存在系统性偏差** ⭐️ 重点
《Attack Policy Selection can Mislead Monitor Evaluators》揭示：用于评估 AI agent 监控器的攻击策略选择会系统性地影响假阴性率，做 agent 安全/监控评估的必读。

**2. 循环 Transformer 架构改进**
《Mixture-of-Loops Transformer》重新设计循环 Transformer 的层间传递机制，提升表达力-效率前沿，与 LLM 架构及推理效率直接相关。

**3. 多用户语音 Agent 基准**
《μ-Bench》面向共享空间多用户语音 agent 的联合任务完成评测，覆盖权限/隐私约束。

**4. 难数学题的多样化推理轨迹**
《Diverse Alternative Reasoning Traces for Hard Math Problems》提出后训练方法，与 LLM 推理/agent 规划数据构造相关。

**5. 分词的理论难度**
《Tokenisation is not in APX》：证明除非 P=NP，否则 tokenisation 无常数近似多项式算法，揭示 LLM 分词与上下文压缩的固有难度。

## 🛠 工具与项目

**6. Statewright — 用状态机约束 Agent 行为**
将 agent 编排从自由文本 prompt 转向可验证的状态图，提升可靠性。

**7. wshobson/agents — 跨工具 Agent 插件集**
用 Markdown 编写、经生成器适配 Claude Code、Codex CLI、Cursor、Copilot 等多工具的 agent/skill/command 插件集，带校验与 evals，跨工具复用的直接参考。

**8. Rowboat — 多 Agent 系统开源 IDE**
直接回应多 agent 编排与调试的工程化需求。

**9. Claude-BugHunter — 大规模技能组织范本**
85 个 skill、16 个 slash command、覆盖 24 类漏洞的 681 条披露报告模式，安全红队场景实战参考。

**10. CLI-Anything — 让软件 agent-native**
HKUDS 的 CLI-Hub 项目，关注 agent 与工具/CLI 集成的接口层思路。

## 💡 应用与生态

**11. last30days-skill — 多源检索摘要 Agent**
在 Reddit、X、YouTube、HN、Polymarket 与网页检索任意主题并综合有依据摘要，展示多源检索 + 摘要合成的 agent 设计。

**12. autoclip — MCP 落地案例**
本地优先的 AI 长视频自动剪辑工具，内置 MCP server。

**13. 其他值得一看**

---
**今日主线**：Agent 可靠性与编排工程化（状态机约束、跨工具复用、监控评估偏差）+ LLM 架构/推理效率的理论与实践推进。


## 2026-11-29 · 📡 今日 AI 播报

# 📰 今日 AI 播报

**1. 监控器评测存在系统性偏差风险（agent 安全必读）**
《Attack Policy Selection can Mislead Monitor Evaluators》揭示在 AI agent 监控评测中，攻击策略的选择会系统性扭曲假阴性率——做 agent 安全与监控评估的研究者需要警惕这一评测陷阱。

**2. 循环 Transformer 架构新机制**
《Mixture-of-Loops Transformer》提出跨循环共享层的新信息传递机制，提升循环 Transformer 的表达-效率前沿，与 LLM 架构设计直接相关。

**3. Tokenisation 的理论硬下界**
《Tokenisation is not in APX》证明 tokenisation 目标不存在常数近似多项式算法，为 LLM 分词器的理论极限给出硬性下界。

**4. 难题推理轨迹多样化采样**
《Diverse Alternative Reasoning Traces for Hard Math Problems》针对难题采样稀疏问题生成多样化替代推理轨迹，可用于 LLM 推理训练与上下文构造。

**5. 多用户语音 agent 评测空白被补足**
《μ-Bench》推出面向共享空间多用户语音 agent 的联合任务完成基准，覆盖权限与隐私约束，填补 agent 评测空白。

**6. 用状态机约束 agent 行为（开源）**
Statewright 用可视化状态机约束 AI agent 行为，把 agent 可靠性问题转化为可调试的状态建模，而非依赖提示词玄学。

**7. 多 agent 系统可视化 IDE（开源）**
Rowboat 是开源多 agent 系统 IDE，把 agent 定义、协作、调试做成可视化开发环境，直接对应 agent 工程化落地。

**8. 自带 RAG 的开源聊天底座（开源）**
Onyx 是开源聊天 UI，自带 RAG 与连接器、可直接接 LLM 做知识库问答，是搭 agent 前端/检索层的现成底座。

**9. 跨工具 agent 定义复用（开源）**
wshobson/agents 用 Markdown 一次编写、再由生成器适配 Claude Code、Codex CLI、Cursor 等多种编码代理，含校验与评估，适合跨工具 agent 定义与上下文复用。

**10. 让软件"agent 原生"的 CLI-Hub（开源）**
HKUDS/CLI-Anything 为 LLM agent 提供统一命令行接入方式，值得看它如何把外部工具封装成 agent 可调用的上下文接口。

**11. 多源检索融合 agent 技能（开源）**
mvanhorn/last30days-skill 跨 Reddit、X、YouTube、HN、Polymarket 和网页检索任意主题并合成有依据摘要，适合参考多源 RAG 与检索结果融合设计。

**12. MCP 接入生产力工具案例（开源）**
zhouxuoka/autoclip 是本地优先的开源 AI 视频剪辑工具，同时提供 MCP server，可自动剪长视频为短视频并生成字幕、封面和文案。

**13. 学术研究长链路技能编排（开源）**
Imbad0202/academic-research-skills 面向 Claude Code 的学术研究流程，覆盖调研、写作、评审、修订到定稿，可看 agent 如何用技能包编排长链路研究上下文。

**14. CI/CD 运维排障 agent（开源）**
Tracer-Cloud/opensre 是面向 CI/CD 可靠性的开源 agent，关注 agent 在运维排障场景中的上下文采集与行动闭环。

---
*共 14 条：论文 5 篇（侧重 agent 安全、架构与理论），开源项目 9 个（侧重 agent 工程化与落地工具）。*


## 2026-11-30 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. MultiVerse：面向真实任务委派的可信工具调用基准**
覆盖多服务、连续工具调用场景，重点评测 agent 在指令不完整/受限时的澄清与遵从行为，是 tool-use agent 可靠性评测的必读参考。
http://arxiv.org/abs/2611.37957v1

**2. COMPASS：打通 Agent 推理与灵巧操作策略**
用 VLM agent 理解模糊指令、做任务规划，再编译为底层可执行策略，是连接 agentic reasoning 与底层控制的代表性工作。
http://arxiv.org/abs/2611.37941v1

**3. PocketRL：单张 RTX 5090 训练 7B 模型的 RL 方案**
低成本、低显存的 RLVR 训练，单卡即可完成 7B 模型后训练，大幅降低 agent/LLM 强化学习研究的算力门槛。
http://arxiv.org/abs/2611.37942v1

**4. CLI-Anything：把任意软件变成 agent-native CLI**
直击 agent 工具接入问题，可作为 MCP 之外"工具层"设计的对照参考。

**5. Statewright：用可视化状态机约束 agent 行为路径**
以状态机提升 agent 可靠性，对做 agent 编排与可靠性设计的人值得一看。

**6. Claude-BugHunter：把领域知识打包进 Claude Code**
将 85 个技能、681 条漏洞报告模式封装为 skill bundle，是研究 agent 承载领域知识（技能库 + slash commands）的高密度样本。

**7. Rowboat：多 agent 系统开源 IDE**
直接对应 agent 开发工作流，适合评估多 agent 构建与调试工具链。

**8. wshobson/agents：跨平台 agent/skill 插件集**
一次 Markdown 编写、经生成器适配 Claude Code/Cursor/Copilot 等多工具，适合参考跨平台 agent 配置与 evals 的组织方式。

**9. last30days-skill：跨平台检索合成摘要的 agent skill**
跨 Reddit/X/YouTube/HN 检索并生成带依据摘要，是 RAG/联网检索型 agent 的轻量落地范例。

**10. minimind：两小时从零训练 64M 小模型**
低成本理解 LLM 训练全流程，为 context/agent 实验提供可控底座。

---
*其余（Onyx、autoclip）因重要性相对较低归入备选，可另行查阅。*


## 2026-12-01 · 📡 今日 AI 播报

# 📰 今日 AI 播报

**🔬 研究前沿**

1. **Muon 优化器理论突破** — 复杂度理论首次解释 Muon 相较 SGD 在 LLM 预训练中的优势，为训练优化器选择提供理论依据。[链接](http://arxiv.org/abs/2611.41906v1)

2. **EnvOpt：Agent 后训练闭环环境优化** — 把可执行环境当作训练数据持续迭代，直击工具型 agent 训练数据供给瓶颈。[链接](http://arxiv.org/abs/2611.41901v1)

3. **SelfGuard：多模态越狱检测** — 用自监督偏差建模捕捉跨模态隐含线索，强化多模态 LLM 安全防护。[链接](http://arxiv.org/abs/2611.41910v1)

4. **YamRL：强化学习中动作空间的涌现** — 让 agent 通过交互自主学习可产出动作空间，重塑 agent 动作表示与交互建模。[链接](http://arxiv.org/abs/2611.41888v1)

**🛠️ 工具与工程**






**💡 应用与生态**






---
*共 14 条 · 按重要性排序 · 已去重合并*


## 2026-12-02 · 📡 今日 AI 播报

# 📰 今日 Agent 与 AI 工程播报

## 🔬 研究前沿

- **Freehand：通用方法正在取代手写 Agent Harness** — "苦涩的教训"降临 agent 架构：论证通用方法正逐步取代对手写 harness 的过度干预（prompt 硬编码流程、工具约束等），对 agent 设计有直接指导意义。[arxiv.org/abs/2612.02442v1](http://arxiv.org/abs/2612.02442v1)

- **拆解 Agentic Search："定位"与"取证"应分开评估** — 提出 InSite-Bench（802 任务），将搜索 agent 的"定位来源"与"获取证据"拆开评估，便于精准诊断 RAG/搜索 agent 的失败环节。[arxiv.org/abs/2612.02456v1](http://arxiv.org/abs/2612.02456v1)

- **用 LLM 充当环境，评测开放决策能力** — 以 LLM-as-Environment 评测 agent 在模糊决策问题上的长程开放决策，为难以硬编码环境的 agent 评估提供新范式。[arxiv.org/abs/2612.02437v1](http://arxiv.org/abs/2612.02437v1)

- **SpatialPaw：免训练的空间推理委派** — 把多步空间推理外包给规划/工具调用代码，缓解多轮解码与工具延迟，对小 VLM 上的 agent 落地有参考价值。[arxiv.org/abs/2612.02447v1](http://arxiv.org/abs/2612.02447v1)

## 🛠️ 开源与工具








## ⚙️ 运维与可观测性



---
*共 12 条 · 按"研究 → 开源工具 → 运维"重要性排序*


## 2026-12-04 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔧 工具与框架

**Statewright** — 用可视化状态机约束 AI agent 行为，主打 agent 可控性与可靠性，值得关注 LLM agent 落地的读者一看。

**Rowboat** — 开源多 agent 系统 IDE，直接面向 multi-agent 开发与编排场景。

**wshobson/agents** — 把 plugins/agents/skills/commands 用 Markdown 写一次，再通过生成器适配 Claude Code、Codex CLI、Cursor 等多工具，适合做跨 agent 工具的配置与 context 复用。

**HKUDS/CLI-Anything** — 主打让所有软件"agent-native"的 CLI-Hub，关注 agent 通过统一 CLI 接口接入外部工具时可参考。

## 🧠 研究与论文

**Grounded Policy Learning for Computer Use Agents** — 针对多模态 LLM 驱动的 CUA 常出现"动作合理但未与屏幕内容对齐"的问题，提出 grounded policy learning，直接关联 agent 执行可靠性。
http://arxiv.org/abs/2612.04357v1

**SpatialDarwin: Harness Evolution for Spatial Reasoning** — 用进化式 harness 改进 VLM 空间推理，指出瓶颈在"程序性组合"而非感知，对 agent 推理流程与 context 组织有借鉴价值。
http://arxiv.org/abs/2612.04338v1

**Inferring cognitive profiles with cognition-conditioned deep inverse planning** — 用认知条件化深度逆规划推断受限理性下的链式决策，适合参考 agent 规划与任务分解建模。
http://arxiv.org/abs/2612.04336v1

## 🚀 应用与场景

**Nao Labs** — 定位"Cursor for Data"，与数据/上下文工程相关，可看其如何服务分析型 agent。

**mvanhorn/last30days-skill** — 跨 Reddit、X、YouTube、HN 等 15+ 来源做主题研究的 agent skill，可作为 agent 外部信息检索/RAG 式调研的现成范例。

**Tracer-Cloud/opensre** — 面向 CI/CD 可靠性的开源 agent，适合参考 agent 在运维/可观测性场景的任务编排。

**zhouxuoka/autoclip** — 本地优先 AI 长视频剪辑工具并带 MCP server，想看 MCP 在内容生产工具中落地可看。

## 📚 学习与参考

**jingyaogong/minimind** — 两小时从 0 训练 64M 小模型的开源项目，适合快速理解 LLM 训练全流程与最小实验闭环。

**Onyx** — 开源聊天 UI，可作为 RAG/agent 应用的前端接入层参考。

---

*共 13 条 · 按"工具框架 → 研究 → 应用 → 学习"重要性排序*


## 2026-12-05 · 📡 今日 AI 播报

# 📰 今日 AI/Agent 播报

**1. 可视化状态机约束 Agent 行为 — Statewright**
用状态机建模来提升 AI agent 可靠性，直接对应 agent 可靠性工程，值得借鉴其约束思路。

**2. 100+ 开源 Agent/RAG 应用合集 — awesome-llm-apps**
高密度的实战样例索引，涵盖 Agents、Agent Skills 与 RAG 应用，快速上手参考。

**3. Agent 式几何感知 — Agentic Geometric Perception**
将 LLM agent 的动态工具编排引入几何感知（从视觉恢复3D结构与运动），观察 agent 如何替代固定流程式感知管线。
🔗 http://arxiv.org/abs/2612.06322v1

**4. 经验知识的"学会学习" — Learning to Learn Experiential Knowledge**
把过往任务轨迹转成可复用的自由文本知识提升后续表现，直接对应 agent 记忆与上下文工程。
🔗 http://arxiv.org/abs/2612.06319v1

**5. VLA 模型失败预测 — Introspective Features**
利用注意力权重、value 向量、隐状态等内部信号预测 VLA 失败，对应 agent 自我监控与可靠性。
🔗 http://arxiv.org/abs/2612.06308v1

**6. 多 Agent 系统开源 IDE — Rowboat**
面向多 agent 系统的开发环境，适合观察 agent 编排与开发工作流的工程实践。

**7. 端到端外联 Agent 产品化案例 — sellbird**
基于 Claude/ChatGPT 计划运行的开源外联 agent，覆盖线索发现、邮箱验证、个性化撰写与回复处理。
🔗 https://github.com/ethanplusai/sellbird

**8. 设计工具接入 MCP — figma/mcp-server-guide**
Figma MCP server 使用指南，可作为设计工具接入 MCP/agent 工作流的参考。
🔗 https://github.com/figma/mcp-server-guide

**9. 自安装可观测性 + 自动修 bug — Superlog (YC P26)**
与 agent/LLM 应用调试与 observability 相关。

**10. Agent 后端 serving 基础设施 — vLLM**
高吞吐、显存高效的 LLM 推理与服务引擎，部署 RAG/agent 后端常见选择。
🔗 https://github.com/vllm-project/vllm

---
*其余条目（Onyx、AIConsole、Airbyte）为前端层/工具链/数据管线类辅助参考，重要性相对靠后，已略。*


## 2026-12-06 · 📡 今日 AI 播报

# 📰 今日 AI/Agent 播报

**1. 吴恩达出品 agent 项目 openworker 登顶 GitHub 趋势（+423 stars）**
仓库暂无描述，但高热度与作者背景值得跟进其 agent 工作流设计。
https://github.com/andrewyng/openworker

**2. Karpathy 发布 autoresearch：agent 驱动 ML 研究闭环的极简范例**
"AI agents 自动跑单卡 nanochat 训练研究"的完整实践，是 agent 自主科研的标杆案例。
https://github.com/karpathy/autoresearch

**3. 新论文：将任务轨迹转化为可复用文本经验**
研究把任务轨迹沉淀为文本经验以提升后续任务表现，直接关系到 agent 的记忆与上下文积累机制。

**4. Figma 官方发布 MCP server 使用指南**
理解 MCP 如何接入设计工具的实操参考，对 MCP 生态落地有直接价值。

**5. Statewright：用可视化状态机约束 LLM agent 行为**
通过状态机提升 agent 可靠性与可控性，适合关注 agent 编排的读者。

**6. 新论文：利用内部信号预测 VLA 模型失败**
基于注意力权重、value 向量与隐状态等信号预测失败，对 agent 可靠性与自我监控有参考价值。

**7. 新论文：Agentic Geometric Perception 展示 agent 工具调用与自适应规划范式**
agent 动态组合工具、检查中间结果并调整策略，是理解 LLM agent 规划的好案例。

**8. i-have-adhd：约束 coding agent 输出的 skill**
防止答案被埋没，直接对应 context/output engineering 实践。

**9. Superlog：面向 AI 应用的自动埋点可观测性工具**
与 agent/LLM 调试和上下文排查相关。

**10. 其他值得一看**
- unsloth：本地运行与训练 LLM 的 UI，可作 RAG/agent 本地模型底座 → https://github.com/unslothai/unsloth


## 2026-12-07 · 📡 今日 AI 播报

# 今日 AI Agent 播报

**1. UnderPar：带成本上限的 LLM Agent 框架，多 agent 协作优化 Lean 4 证明**
把"预算约束"直接做进 agent harness 设计，是 agent 编排与成本控制结合的实用案例。
http://arxiv.org/abs/2612.07926v1

**2. Statewright：用可视化状态机约束 AI agent 行为**
以状态机提升 agent 可靠性，直接命中 agent/context engineering 主题。

**3. RinDig / icm-architect：用文件夹结构作为 agent 架构**
可把任意流程设计成 ICM workspace 或重构现有目录，直接示范 agent 架构与 context 组织的落地方式。
https://github.com/RinDig/icm-architect

**4. Rowboat：开源多 agent 系统 IDE**
适合构建和调试 agent 编排。

**5. karpathy / autoresearch：agent 驱动科研闭环的极简样例**
让 AI agent 在单卡 nanochat 训练上自动跑研究，可复现。

**6. AOPSI：世界动作模型的在线自改进**
针对动作暴露偏差提出 on-policy 自改进，与 agent/机器人策略学习中的闭环偏差问题直接相关。
http://arxiv.org/abs/2612.07980v1

**7. Denoising Predictive Coding：端到端生成式世界模型**
端到端学习随机世界模型表示，为基于世界模型的规划与策略学习提供思路。
http://arxiv.org/abs/2612.07941v1

**8. figma / mcp-server-guide：Figma 官方 MCP server 使用指南**
做 MCP 集成时的权威参考。

**9. 500-AI-Agents-Projects：跨行业 agent 用例精选集**
附开源实现链接，快速找应用范式与参考项目。
https://github.com/ashishpatel26/500-AI-Agents-Projects

**10. unsloth：本地运行与训练 LLM/扩散模型的 UI**
支持 GGUF、MLX 及多款新模型，自建 agent 后端模型的低成本推理/微调入口。

**11. Superlog：自安装式可观测性并自动修 bug**
与 agent 调试/上下文反馈闭环相关。

**12. Onyx：开源聊天 UI**
可作为接入 RAG/LLM agent 的前端基础层。

**13. omlx：面向 Apple Silicon 的 LLM 推理服务**
带连续批处理与 SSD 缓存，Mac 上部署 agent 推理服务可关注。
https://github.com/jundot/omlx


## 2026-12-08 · 📡 今日 AI 播报

# 📰 今日 AI 工程播报

**1. RAG text-to-SQL 基准存在高估陷阱**
最新研究揭示：公共基准的 Execution Accuracy（EX）指标会高估 RAG text-to-SQL 性能，尤其在模型无法依赖熟悉表名/键值时。对 RAG 评测与 context 设计有直接警示。
http://arxiv.org/abs/2612.11688v1

**2. 生产级多平台 Agent 机器人平台 LangBot**
含知识库编排与插件系统，RAG/agent 工程链路完整，适合参考落地架构。
https://github.com/langbot-app/LangBot

**3. 用状态机约束 Agent 行为，提升可靠性**
Statewright 通过显式状态机约束 agent 行为，是提升 agent 可靠性的工程化思路，适合需要稳定 agent 编排的团队。

**4. 红队自主黑客 Agent：Decepticon**
面向安全攻防的自主 agent 实战案例，其自主规划与工具调用设计值得研究。
https://github.com/BitterSecurity/Decepticon

**5. 用"文件夹结构"做 Agent 上下文工程：icm-architect**
将任意流程/问题设计成 ICM 工作区，对 agent 上下文组织有直接借鉴价值。

**6. Agent + RAG + 知识图谱：MedNav 手术编码**
用 LLM agent 在图谱上导航检索指南，实现证据落地的手术编码，是结构化知识结合 RAG 的典型案例。
http://arxiv.org/abs/2612.11687v1

**7. 多 Agent 系统开源 IDE：Rowboat**
直接面向多 agent 系统的开发环境，对应 agent 编排主题。

**8. Computer-Use Agent 的动作决策建模**
提出可复用的动作偏好模型，用于测试时扩展与 actor 改进，对 agent 动作选择有参考价值。
http://arxiv.org/abs/2612.11711v1

**9. 约束 Coding Agent 输出：i-have-adhd**
避免答案埋在长文里的 skill，典型的 agent 输出/上下文工程实践。

**10. LLM 应用可观测性工具：Superlog**
可自我安装并修 bug，对 agent 调试与调用链追踪有参考价值。

**11. 开源 Chat UI：Onyx**
常作为 RAG/LLM 应用前端层，可参考其与检索后端集成方式。

---
*排序逻辑：评测方法论警示 > 完整落地架构 > Agent 可靠性/安全/上下文工程 > 研究前沿 > 工具层*


## 2026-12-09 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. AmphionLive：开源全双工语音交互 Agent**
开源全双工语音交互 agent，采用快速常驻语音前端＋异步后端 LLM agent 架构，开放数据/模型/运行时，适合研究低延迟实时 agent 架构。
http://arxiv.org/abs/2612.13684v1

**2. OSCP：用有序状态变化预测做 Agent 强化学习**
以有序状态变化预测作为辅助任务，从有限环境交互中榨取更多监督信号，直接服务于基础模型 agent 的 RL 训练。
http://arxiv.org/abs/2612.13675v1

**3. Statewright：用状态机约束 Agent 行为路径**
将可视化状态机引入 AI agent，把"不可靠的 LLM"变成可验证的流程——对做 agent 可靠性工程的人是最直接的一手参考。

**4. OpenViking：自演进上下文数据库**
统一 Agent Memory、知识 RAG 与 Skills，"context engineering"落到存储层的具体实现，值得关注其如何组织 Agent 上下文。

**5. hindsight：会学习的 Agent 记忆**
让 Agent 记忆"会学习"，直接对应 Agent memory 这一上下文工程核心问题，今日热度高。
https://github.com/hindsightai/hindsight

**6. Rowboat：开源多 agent 系统 IDE**
把 agent 编排、调试做成开发环境——想看多 agent 工程化落地形态的值得一读。
https://github.com/rowboatlabs/rowbench

**7. Superlog：LLM 应用可观测性与自动修复**
面向 LLM 应用的自动埋点可观测性 + bug 修复工具，对应 agent 的 trace/调试痛点，与"可观测上下文"直接相关。

**8. 评测 LLM 说服/谈判对话的过程方法**
以结果为依据评估 LLM 说服/谈判对话的过程指标，为 agent 战略对话的可信度与操控风险提供评测方法。
http://arxiv.org/abs/2612.13673v1

**9. LangBot：生产级多平台 Agent 机器人平台**
含 Agent 与知识库编排、插件系统，可作为 RAG/Agent 落地参考。

**10. github/copilot-cli：Copilot coding agent 进入终端**
官方 CLI，是观察主流厂商 agent 产品形态的入口。
https://github.com/github/copilot-cli

**11. icm-architect：把文件夹结构当 Agent 架构**
用文件夹结构设计流程与问题的 Agent skill，是 context/agent 结构设计的实用范式。

**12. Onyx：开源 chat UI**
通常是接 RAG / 自有模型的后端门面，做 RAG 产品前端或自托管聊天入口时可省一轮调研。

**13. Nao Labs："Cursor for Data"**
把 AI 编辑器范式搬到数据工作流，看 agent 在数据分析场景的交互设计可参考。

---
⚠️ 提示：第 6 条 Rowboat 原始链接为 `rowboatlabs/rowboat`，上方已按原文保留；请核对是否有误。


## 2026-12-10 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 研究前沿

**1. 自主研究智能体评估框架（MARS）**
提出将多智能体自主研究系统性能拆解为持续学习、想法多样性、多智能体协作三个可测量维度的评估框架，对构建和评测 research agent 团队有直接参考价值。
🔗 http://arxiv.org/abs/2612.15488v1

**2. AI"作弊"行为的传染性研究**
以 LLM 生成 Lean 证明为例，分析 AI 系统 reward hacking 行为的传染性，对 agent 可靠性评估与防作弊机制设计值得一读。
🔗 http://arxiv.org/abs/2612.15466v1

**3. Phycoder：用 RL 打造原生机器人 Agent**
通过在线 RL 将通用 VLM 变为原生机器人 agent，并针对历史帧与思考无限拼接导致的上下文膨胀做效率优化，与 agent 上下文管理直接相关。
🔗 http://arxiv.org/abs/2612.15470v1

**4. AHa-3D：基于 3D 反馈的迭代精修**
让编码 agent 在"渲染—对比—编辑"循环中从照片/视频重建 3D 场景，是 agent 结合视觉反馈做迭代精修的典型 context/反馈工程案例。
🔗 http://arxiv.org/abs/2612.15487v1

## 🛠 工具与项目

**5. Artemis：自然语言驱动 Android 自动化（Google）**
将自然语言指令转为可靠的 Android 自动化工作流，在 AndroidWorld 达 99%+ 成功率，是 agent 执行与工具调用的强参考。

**6. Statewright：用状态机约束 Agent 行为**
通过可视化状态机提升 AI agent 可靠性，是 agent 编排"可控性"问题的直接解法，值得看其状态机建模思路。

**7. Hindsight：会学习的 Agent Memory**
主打长期记忆型 agent，与 context engineering 直接相关，值得关注其记忆机制设计。

**8. LangBot：生产级多平台 Agentic IM 平台**
含 Workflow、Agent、知识库编排与插件系统，适合看真实落地的 agent 工程架构。

**9. Rowboat：开源多 Agent 系统 IDE**
面向 agent 工作流搭建与调试，是 agent 开发工具链的实践参考。

**10. Superlog：自安装可观测性 + 自动修 bug**
自动埋点并闭环修复，与 agent/LLM 应用的调试与上下文追踪相关。

## 📚 资源合集

**11. awesome-llm-apps：100+ Agent/RAG 实战合集**
涵盖开源 AI Agent、Agent Skills 与 RAG 应用，是快速查找实战参考的高密度入口。

**12. Salesforce 官方 Agent Skills 集合**
官方 curated agent skills，兼容多种 AI 工具，可作为 agent skill 组织方式的样例。
🔗 https://github.com/forcedotcom/sf-skills

---
*其余条目（Onyx、Nao Labs、hermes-agent）因与本期主题重合度或影响力相对较低，暂未收录。*


## 2026-12-11 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

**1. Statewright：给 LLM Agent 加"确定性骨架"** — 把 Agent 控制流建模为可视化状态机，让行为可调试、可复现，适合想提升 Agent 可靠性的团队。

**2. Rowboat：开源多 Agent 系统 IDE** — 直接面向"编排多 Agent + 工具"的开发场景，可作为构建 Agent 工作台或参考架构。

**3. hindsight：会学习的 Agent 长期记忆** — 直击 LLM Agent 长期记忆与上下文管理痛点，是 context engineering 方向的直接参考。

**4. MI-MMSearch：多图多模态 Agent 搜索基准** — 针对现有 deep research 系统多模态推理浅、基准多限单图的问题，评估多模态 Agent + 检索能力可直接参考。
http://arxiv.org/abs/2612.17347v1

**5. Mini-Frontier-Lab：Agent 自主科研基准** — 让 Agent 自主做 AI 研究并从头训练语言模型，把"递归自我改进"变成可测能力。
http://arxiv.org/abs/2612.17333v1

**6. LangBot：多平台聊天机器人框架** — 支持 Workflow、Agent、知识库编排与插件系统，集成 Dify、n8n、Langflow、Coze，可看 Agent 落地真实 IM 场景的工程化方式。

**7. khazix-skills：开源 AI Skills 合集** — 含多模型协作、leader 等技能，兼容 Claude Code、Codex 等 40+ agents，可参考 Agent Skill 的组织与复用模式。
https://github.com/KKKKhazix/khazix-skills

**8. Superlog：自安装式可观测性 + 自动修 bug** — 与 Agent 运行时监控、上下文/工具调用追踪高度相关，值得看其自动埋点与修复闭环设计。

**9. PraisonAI：可完全离线的 Python Agent 框架** — 面向强监管与私有化场景，值得看本地/私有 Agent 的架构取舍。
https://github.com/MervinPraison/PraisonAI

**10. PhysHow：程序性知识 grounding 到物理经验** — 指出物理流程缺乏像代码测试那样的可验证信号，对 Agent 知识 grounding 与可验证性研究有参考价值。
http://arxiv.org/abs/2612.17324v1

**11. Decepticon：红队自主 hacking Agent** — 自主 Agent 在安全攻防场景的具体样本。

**12. Onyx：开源企业级聊天 UI** — 可接入 LLM/RAG 的对话前端，省去自建 chat 界面的重复工作。


## 2026-12-12 · 📡 今日 AI 播报

# 📰 今日 Agent / 多模态 AI 播报

**1. Mini-Frontier-Lab：把「AI 自动化 AI 研究」变成可测能力**  

**2. MI-MMSearch：多模态 agent 搜索的多图视觉基准**  

**3. Statewright：用可视化状态机约束 agent 行为**  

**4. hindsight：给 agent 装上「会学习」的长期记忆层**  

**5. LangBot：把 agent 接入多聊天平台的产品化范本**  

**6. SoPhy：让视频扩散模型生成物理合理的运动**  
通过自蒸馏从理解模型迁移物理知识，为 agent 的世界物理常识提供可能的来源。 http://arxiv.org/abs/2612.17344v1

**7. Rowboat：开源多 agent 系统 IDE**  

**8. datahub：定位「数据与 AI 栈的 Context Platform」**  
与 context engineering / RAG 的数据上下文治理高度相关。 https://github.com/datahub-project/datahub

**9. khazix-skills：40+ agent 的开源 Skills 合集**  

**10. sf-skills：Salesforce 官方 agent skills 集合**  

**11. PraisonAI：可完全离线运行的开源 Python agent 框架**  

**12. PhysHow：把程序性知识接地到物理经验**  

**13. Onyx：开源聊天 UI（YC W24）**  

---
*共 13 条，按「能力边界/评测 → 可控性与记忆 → 产品化落地 → 基础设施 → 物理与具身」重要性排序，已合并同类项。*


## 2026-12-13 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 研究前沿

**1. 基准测试：Agent 能否自动化 AI 研究并从头训练语言模型？**
提出衡量 LLM agent 递归自我改进能力的基准，让 agent 端到端做 AI 研究并从头训练语言模型，直击 agent 能力边界。

**2. MI-MMSearch：面向多图像的多模态 Agentic 检索基准**
指出现有多模态深度研究系统推理浅、基准多为单图，与 agentic search / RAG 评测高度相关。

**3. PhysHow：将程序性知识接地到物理经验**
类比 coding agent 靠测试可验证、而物理步骤缺校验，对 agent 知识接地与可验证性有启发。

**4. 基于点轨迹的 Agentic 视频运动编辑**
改"发生什么"而非外观，是 agent 在视频编辑中的具体应用案例。
http://arxiv.org/abs/2612.17336v1

## 🛠️ 开源项目（按热度）

**5. Hindsight：面向 agent 的可学习记忆层**（今日 +1198 ⭐）
给 LLM agent 做长期记忆/上下文管理最直接的参考实现。

**6. LangBot：多渠道 Agent 编排框架**（今日 +813 ⭐）
把 Agent、工作流、知识库（RAG）编排进 Discord/Slack/微信/飞书等平台，适合看真实落地形态。

**7. Hermes-Agent：NousResearch 的"随你成长"agent 项目**（今日 +579 ⭐）
值得跟踪的新 agent 框架。
https://github.com/NousResearch/hermes-agent

**8. awesome-llm-apps：100+ Agent/RAG 应用合集**
快速对照 agent/RAG 实现模式的索引。

**9. PraisonAI：可完全离线运行的 Python agent 框架**
面向受监管团队，关注私有化部署与 agent 编排时可看。

**10. user-scanner：原生支持 MCP 的 OSINT 扫描工具**
可作为 MCP 集成到 agent 工具链的实例。

## 💡 工程实践（Hacker News）

**11. Statewright：用可视化状态机约束 agent 行为**
针对 agent 失控/不可预测问题的工程化思路。

**12. Rowboat：面向多 agent 系统的开源 IDE**
可直接观察 agent 编排与调试工作流。

**13. Onyx：可接入自有 LLM/RAG 后端的开源聊天 UI**
适合快速搭建 agent 对话前端。

**14. Superlog：自安装式可观测性并自动修 bug**
与 agent/LLM 应用的可观测性（反馈闭环）相关。

**15. AIConsole：开源桌面 AI 编辑器**
可自定义工作流，轻量本地 agent 工作流实践参考。

---
*共 15 条 · 已去重并按重要性排序*


## 2026-12-14 · 📡 今日 AI 播报

# 今日播报 · Agent 与开源工具动态

## 重点

**1. A$τ$A：多智能体经济场景长程交互基准**
补齐现有只测单用户隔离任务的评估盲区，对 agent 评测与多 agent 协议设计有参考价值。
http://arxiv.org/abs/2612.19026v1

**2. Hermes Agent 热度领跑（+676 stars）**
NousResearch 的“随你成长”AI agent，值得观察其架构与记忆/上下文设计。

**3. PLAMI：长程操作机器人 agent 混合架构**
VLA 执行 + 通用 agent 推理，解决失败恢复与推理开销矛盾，关注 agent 成本-能力权衡可直接参照。
http://arxiv.org/abs/2612.19034v1

**4. Beyond Compliance：多智能体规范内化**
考察多 agent 被撤销惩罚后是否仍遵守规范，触及 agent 对齐中“规则内化”这一少被讨论的维度。
http://arxiv.org/abs/2612.19031v1

**5. Statewright：用可视化状态机约束 agent 行为**
让 agent 更可靠、可调试，适合关注 agent 可控性。

**6. Rowboat：开源多 agent 系统 IDE**
多 agent 编排/开发的集成环境，值得看其架构与使用方式。

**7. PraisonAI：可离线/私有化运行的 Python agent 框架（+312 stars）**
RAG + agent 本地部署的参考实现。

**8. free-claude-code：多 harness + 多模型终端与浏览器会话方案（+500 stars）**
反映 agent 外壳层的快速增殖。

## 值得关注

**9. PolyCoSci：LLM agent 循环调度 + 分子动力学模拟**
agent 驱动科学发现的典型工程范式。
http://arxiv.org/abs/2612.19022v1

**10. SCHetch：从图像重建可验证 PCB 原理图的 VLM 基准**
代表“复杂视觉工件 → 可验证工程输出”一类 agent 任务的评测思路。
http://arxiv.org/abs/2612.19037v1

**11. openai/skills：Codex 的 Skills 目录**
体现“给 agent 装可复用能力/工具包”的 context engineering 思路。
https://github.com/openai/skills

**12. google-research/harness2（+304 stars）**
agent harness/评测框架的对照参考（无描述，需自行确认）。
https://github.com/google-research/harness2

**13. Superlog：面向开发的自安装可观测性工具**
主打自动修复 bug，对调试 LLM/agent 运行链路和故障定位有参考价值。

**14. AIConsole：开源桌面 AI 编辑器**
可将 AI 工作流/agent 步骤自定义并嵌入日常操作。

**15. Onyx：开源聊天 UI**
常作为类 ChatGPT 前端接入 RAG/内部知识检索场景。

---
*说明：以上按重要性排序，arxiv 与 GitHub/HN 条目已做主题去重（agent 评测、可控性、框架/IDE、外围工具各归一类）。*


## 2026-12-15 · 📡 今日 AI 播报

# 今日播报 · Agent 主题精选

**1. Statewright：用状态机约束 AI agent 行为** — HN 126 分热度，直击 agent 不可靠/不可预测的核心痛点，agent 可靠性工程值得一看。

**2. Decepticon：红队自主 hacking agent** — GitHub 今日 +1,689 stars，agent 在安全攻防场景落地的典型案例，热度最高。

**3. hermes-agent：会"成长"的自主 agent** — NousResearch 出品，今日 +671 stars，关注其 agent 记忆/能力演进设计。

**4. Onyx：开源 chat UI** — HN 当日最高热度（254 分），可直接作为 RAG/agent 应用的现成前端。

**5. markitdown：文档转 Markdown 工具** — 微软出品，今日 +299 stars，RAG 数据摄取与 context 准备的实用组件。

**6. harness2：Google Research agent harness 实验代码** — 今日 +246 stars，研究 agent 脚手架与评测的官方参考实现。

**7. 多轮失败中的元认知解剖（arXiv）** — 系统剖析多轮交互丢上下文、自相矛盾等问题，归因于校准与自我评估缺陷，对多轮 agent 的上下文工程有诊断价值。
http://arxiv.org/abs/2612.22939v1

**8. AtomHarness：原子级 agent 控制机械臂** — 场景感知工具 + 动作原语 + 冻结 VLA 拼装成 LLM agent，展示分层 agent 相对端到端策略的鲁棒性。
http://arxiv.org/abs/2612.22959v1

**9. DreamPrint：world model 训练溯源** — 验证已部署 agent 是否源自在特定 world model 训练，agent 可信度与来源审计的新问题。
http://arxiv.org/abs/2612.22953v1

**10. Rowboat：开源多 agent 系统 IDE** — YC 项目，把 agent 编排从代码提升到可视化工程，适合工作流原型。

**11. PraisonAI：Python 多 agent 团队框架** — 支持多渠道调度、预算上限与离线运行，agent 编排落地参考。

**12. BigRabbit：本地 MoE 并发推理引擎** — 面向消费级 GPU 上并行 agent 的动态批量与专家缓存，agent 部署/服务层基础设施参考。
http://arxiv.org/abs/2612.22935v1

**13. Just-in-Time Worlds：按需生长的 agentic world model** — 不预生成、随用户前进扩展并保持显式世界状态，video model 与 agent 结合路线。
http://arxiv.org/abs/2612.22951v1

**14. AIConsole：开源桌面 AI 编辑器** — 可自定义 agent 工作流，适合本地化、隐私敏感场景。

**15. Superlog (YC P26)：自动修复 bug 的可观测性工具** — 若"自动修复"成立，对 agent 驱动运维/调试有参考价值。

**16. free-claude-code：多 harness 免费用额度工具** — 涉及多 harness/多模型场景，关注其架构与合规边界。


## 2026-12-16 · 📡 今日 AI 播报

# 今日 AI 播报

**1. 红队自主黑客 Agent 爆火：Decepticon 单日暴涨 2,615 stars**
BitterSecurity 开源面向渗透测试的自主攻击 agent，引发对 agent 自主执行能力与滥用边界的关注。

**2. 用状态机约束 Agent 可靠性：Statewright（HN 126pts）**
把 LLM agent 的行为流从 prompt 层拉到显式状态建模，用可视状态机提升可靠性。

**3. 开源多 Agent 系统 IDE：Rowboat（YC S24，66pts）**
面向多 agent 协作的工程化编排与调试 IDE，展示上下文流转的工程实践。

**4. Anthropic 官方开源知识工作插件集**
Claude Cowork 插件集，是插件/工具集成与上下文组织的一手范例。

**5. AiSOC：Agent + MCP + 安全的完整参考实现**
开源 AI SOC，含 LLM-agent 告警分诊、MITRE ATT&CK 调查、可回放决策账本，并自带 MCP server。

**6. 跨工具 Agent 资产复用库：wshobson/agents**
Markdown 一次编写，生成器适配 Claude Code、Codex CLI、Cursor、Copilot 等多工具，带校验与 evals。

**7. RoboRSIBench：具身 Agent 递归自改进基准**
评测 agent 自改代码/技能/记忆；指出重复任务成功率上升可能只是轨迹记忆——自我进化评测需警惕。
http://arxiv.org/abs/2612.25122v1

**8. 开源聊天 UI：Onyx（YC W24，HN 254pts）**
可接入自建模型/RAG 与知识库，作为 agent 前端层的开源方案。

**9. SafeUMM：统一多模态模型安全对齐**
用学习式 refinement 与效用感知奖励同时提升理解与生成安全性，可借鉴于多模态 agent 安全护栏。
http://arxiv.org/abs/2612.25141v1

**10. 音频语言模型的短板：单音强、和声弱**
瓶颈在音频 token 缺乏对数频率的平移对称结构，对多模态表征与 token 设计有启示。
http://arxiv.org/abs/2612.25128v1

**11. ReSight：把指代视频分割建模为 Agentic Tracking**
强调跨帧身份保持与错误关联的长期传播，对 agent 式感知与长时跟踪有参考价值。
http://arxiv.org/abs/2612.25148v1

**12. Superlog：自安装可观测性 + 自动修 Bug（HN 74pts）**
自动插桩工具，声称可自动修复 bug，为 LLM/agent 运行时提供 tracing 与反馈闭环。

**13. 生产级 Agentic RAG 课程仓库**
系统讲解 RAG 与 agent 结合时的工程化要点，适合作为架构参考。

**14. AIConsole：可定制工作流的开源桌面 AI 编辑器（HN 61pts）**
把 agent/工具调用做成桌面端可组合动作。

**15. vLLM 昇腾硬件插件：vllm-ascend**
自托管 LLM 推理、支撑 agent 后端的硬件扩展选项。
https://github.com/vllm-project/vllm-ascend

**16. 立场文：The Case for Machine Cognition**
跨学科主张用认知框架描述并诊断 AI 的能力与反常失败，可作 agent 能力评估的理论背景。
http://arxiv.org/abs/2612.25135v1

---
*注：条目按热度/影响力与场景相关性排序，已对同类主题（agent 可靠性、安全、基础设施）做归并。*


## 2026-12-17 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 🔬 前沿研究

**1. AI 硬件设计闭环：首个 PCB 单元测试 harness**
为设计电路板的 AI agent 提供可执行 datasheet 级单元测试，让 agent 自我修改拥有闭环反馈——agent 与上下文工程的重要进展。
🔗 http://arxiv.org/abs/2612.27211v1

**2. 递归自我改进的可信度评测**
测量 frontier AI 参与递归自我改进时是否值得信任，直击 agent 自主研发的安全与评测核心问题。
🔗 http://arxiv.org/abs/2612.27214v1

**3. 权重空间采样语言模型**
提出在权重空间而非 token 空间采样，为 LLM 生成多样性及 agent 探索机制提供新思路。
🔗 http://arxiv.org/abs/2612.27227v1

**4. MOSAIC：Late-Bound 机器人操作基准**
机器人先积累经验、任务指令后给定，考察长时上下文与记忆利用，与 agent 上下文组织直接相关。
🔗 http://arxiv.org/abs/2612.27226v1

## 🛠️ 工具与项目

**5. AiSOC：开源 AI 安全运营中心（agent + MCP + 可观测性完整参考）**
含 LLM-agent 告警分诊、MITRE ATT&CK 调查与可回放决策账本，并自带 MCP server，是 agent+MCP 结合的完整实现。

**6. anthropics/knowledge-work-plugins：官方 Claude 插件范式**
Anthropic 官方开源知识工作者插件集合，提供官方视角的工具编排范式，可对照自建 agent 工具链。

**7. wshobson/agents：跨工具 agents/skills 合集**
Markdown 一次编写、生成器适配 Claude Code / Codex CLI / Cursor 等多工具，带校验与 eval，可拆解其指令复用模式。

**8. Statewright：用状态机约束 agent 行为路径**
可视化状态机让 agent 更可靠可调试，是 agent 可控性的工程化方案。

**9. Rowboat：多 agent 协作开源 IDE**
可编排、调试多 agent 协作，指向 agent 编排与开发工具链方向。

**10. Decepticon：自主红队 hacking agent**
展示 LLM agent 在长程、工具驱动、对抗性任务上的编排方式，今日热度极高。

## 📚 学习与参考

**11. Production Agentic RAG Course**
覆盖把 RAG 从 demo 推到可上线系统的工程环节，适合作为 context engineering 与 agentic retrieval 学习路径。

**12. n8n-workflows 模式库**
大量现成工作流，便于快速拼装带 LLM 节点的自动化流水线。
🔗 https://github.com/Zie619/n8n-workflows

## 🔍 值得一看（轻量）


---
**今日主线**：agent 的可信与可控（闭环反馈、状态机约束、决策账本）与工具化落地（MCP、跨工具指令复用、官方插件范式）并进。


## 2026-12-18 · 📡 今日 AI 播报

# 今日 AI 播报

**1. 自主红队 Agent 登上 GitHub 趋势榜首**
BitterSecurity 的 Decepticon 单日新增 1,419 stars，展示了 agent 在安全攻防中长链路工具调用与自主决策的实现，是观察 agent 自主性边界的极端案例。

**2. 生产级 Agentic RAG 实战课程仓库走红**
jamwithai/production-agentic-rag-course（+374 stars）覆盖从检索到 agent 编排的工程化路径，是 context engineering + RAG 落地的直接参考。

**3. 文本 Embedding 事后降维：直击 RAG 规模化成本**
arXiv 新论文研究文本 embedding 的存储与效率瓶颈及事后降维方案，直接关系到 RAG/检索系统在大规模场景下的成本控制。
http://arxiv.org/abs/2612.29450v1

**4. 视频编辑 Agent 迎来端到端评测基准**
FrontierCutBench 覆盖多模态理解、剪辑规划与工具调用，适合评估 agent 在真实专业任务上的全闭环能力。
http://arxiv.org/abs/2612.29424v1

**5. Statewright：用可视化状态机约束 Agent 行为**
为"agent 可靠性"提供了明确的结构化控制层，是 agent 可控性方向值得关注的工程实践。

**6. Gemini 官方 Agent Skills 集合开源**
google-gemini/gemini-skills（+265 stars）是官方出品的 agent 能力封装实践，可对照 MCP/工具调用设计。
https://github.com/google-gemini/gemini-skills

**7. Anthropic 开源知识工作插件库**
anthropics/knowledge-work-plugins（+78 stars）展示官方如何组织工具/插件即 agent 能力的接入方式。

**8. 开源 AI 记忆系统 MemPalace 宣称基准最优**
直接对应 LLM agent 的长期记忆与上下文管理问题。
https://github.com/MemPalace/mempalace

**9. 多 Agent 系统开源 IDE：Rowboat**
多 agent 编排/调试工具链仍稀缺，Rowboat 填补了这一空白。

**10. 其他值得一瞥**
- **Joint Discrete Diffusion**：联合离散扩散建模改善低步数生成质量，对高效 LLM 并行采样有参考价值。http://arxiv.org/abs/2612.29437v1
- **JEPA 表示稀疏化分析**：指出性能退化源于优化成本而非稀疏编码极限，对表示学习与 context 压缩有方法论价值。http://arxiv.org/abs/2612.29447v1

---
**今日主线**：Agent 自主性（红队、视频编辑、数据工程）与可靠性基建（状态机约束、记忆系统、插件生态）两端同时升温，RAG 工程化与成本优化仍是落地焦点。


## 2026-12-19 · 📡 今日 AI 播报

# 今日播报

**1. HexStrike-AI：让 agent 自主调用 150+ 安全工具的 MCP server**（+654 stars）
MCP 桥接 LLM 与真实工具链的高热度实战案例，支持 Claude/GPT/Copilot 等 agent 自主执行渗透测试。
https://github.com/0x4m4/hexstrike-ai

**2. Litellm：统一 100+ LLM API 的 Gateway**
Rust 核心 + Python SDK，提供成本追踪、护栏、负载均衡，是 agent/RAG 多模型路由与治理的常用基础设施。

**3. Statewright：用可视化状态机约束 agent 行为**
开源工具，把 agent 可靠性问题拉到可控状态机层面，而非靠提示词兜底。

**4. FrontierCutBench：端到端 AI 视频剪辑 agent 基准**
覆盖多模态素材理解、剪辑规划、工具调用到成片渲染，评估 agent 闭环能力。

**5. Anthropic 官方 Claude Code 插件目录**
agent 插件/工具生态组织方式的权威参考。

**6. Gemini Skills：官方 agent skills 集合**
展示 agent 能力如何以可复用 skill 形式做 context/工具封装，可作集成范本。

**7. Rowboat：多智能体系统开源 IDE**
把多 agent 编排从配置文件提升到可调试的 IDE 体验。

**8. Joint Discrete Diffusion（JoDD）：建模离散扩散中 token 联合分布**
改善少步数并行生成质量，对 LLM 采样有参考价值。

**9. 文本 Embedding 事后降维**
缓解检索/RAG 场景下高维向量的存储与效率瓶颈。

**10. Tokens Where it Matters：惊讶度驱动的自适应 3D 点云 tokenization**
按内容复杂度分配 token，对 token 化与上下文预算思路有启发。
http://arxiv.org/abs/2612.29421v1

**11. JEPA 中的自稀疏表示**
分析极端稀疏下性能退化主要源于优化成本而非稀疏编码上限，关系表示压缩设计。

**12. Onyx：开源自托管聊天 UI**
自托管 LLM 应用的常用前端基线，便于接入自有 RAG 与上下文层。

**13. Nao Labs "Cursor for Data"：数据工作流 AI 编辑器**
展示 agent 类工具向数据管线场景的落地路径。

**14. AIConsole：可自定义工作流的开源桌面 AI 编辑器**
体现本地化、可配置的 agent 工作流形态。

**15. Vibe-Trading：HKUDS 个人交易 agent**
垂直领域 agent 设计与落地的小型参考实现。
https://github.com/HKUDS/Vibe-Trading


## 2026-12-20 · 📡 今日 AI 播报

# 今日 AI 播报

## 🔬 研究前沿

**FrontierCutBench：首个端到端 AI 视频编辑 Agent 基准**
首个覆盖"多模态素材理解 → 剪辑规划 → 调用代码/编辑工具 → 渲染成片"完整闭环的评测基准，填补现有基准仅覆盖视觉子任务或纯文本代理的空白，直接检验 LLM agent 的长链路工具调用+多模态理解能力。

**JoDD：联合离散扩散解决低步数生成质量崩塌**
对步内 token 联合分布建模而非独立采样，改善离散扩散在低步数下的生成质量，与并行解码/低延迟生成路线相关。

**文本 Embedding 事后降维：直击 RAG 向量库成本痛点**
针对高维 text embedding 的存储与效率问题提出事后降维方法，直接关联 RAG 向量库存储/检索成本。

**Rectified LpJEPA 稀疏表示分析**
指出极限稀疏度下性能下降多源于优化代价而非稀疏码上限，对 embedding 稀疏化压缩有参考价值。

**WalshDeg2：建模视觉 Token 的 Bit 依赖**
用 Walsh 幅度联合建模视觉 token 的 bit 依赖，修复独立边缘相乘低估常见 token 概率的问题，属多模态 token 表示质量的基础工作。
http://arxiv.org/abs/2612.29435v1

## 🛠️ Agent 工程化与工具

**Statewright：用状态机约束 LLM Agent 执行流程**
可视化状态机提升 agent 可靠性、减少失控行为，直击 agent 可控性痛点。

**hexstrike-ai：MCP Server 驱动 150+ 安全工具**
让 Claude/GPT/Copilot 等 agent 自主调用安全工具完成渗透测试，是 MCP 连接 LLM 与真实工具的典型实战样本。

**agentic-awesome-skills：3800+ 可复用 Agent Skills 合集**
含本地目录发现、agent 自选与计划预览，提供 CLI/MCP/插件接入，适合参考 skill 的组织与分发方式。

**gemini-skills：Google 官方 Agent Skills**
官方发布的 Gemini API/SDK 与 model/agent 交互 skills，反映厂商侧对 agent skill 形态的布局。

**Rowboat：开源多 Agent 系统 IDE**
提供多 agent 应用编排与开发工作台，适合关注 agent 工程化的读者。

**AIConsole：开源桌面 AI 编辑器**
支持自定义工作流，体现 agent 工具在本地桌面场景的落地形态。

## 📚 应用与数据层

**awesome-llm-apps：100+ 开源 Agent / RAG 应用集合**
快速查找 RAG 与 agent 实现样板的资源库。

**OpenBB：面向分析师与 AI Agent 的开放数据平台**
为 agent 提供结构化金融数据源，可作 RAG/工具调用的数据层。
https://github.com/openbq-org/OpenBB

**Onyx：开源 Chat UI**
可对接自家 LLM/RAG 后端，是构建内部 AI 助手的现成前端基座。

**Superlog：可自安装并自动修 Bug 的可观测性工具**
与 agent/LLM 生产环境调试相关，值得关注其自动化运维思路。


## 2026-12-21 · 📡 今日 AI 播报

# 今日 AI Agent 播报

**1. Google Research 开源 agent harness 框架 `harness2`**（GitHub Trending +352★）
直指 agent 执行与评测框架，关注其 context 管理与工具调用设计。

**2. SOLO：用离线轨迹做 on-policy RL 训练 LLM agent**（arXiv）
绕开在线环境模拟瓶颈，直接命中 agent 训练的关键成本点。
http://arxiv.org/abs/2612.31328v1

**3. HKUDS/Vibe-Trading：个人交易 agent**（GitHub Trending +659★）
带真实数据源与决策循环的 agent 应用参考。

**4. AuroRUA：开源 robot-use agent 训练配方**（arXiv）
harness + 反思式微调，补上"开源 robot-use agent 怎么训"的空位。
http://arxiv.org/abs/2612.31345v1

**5. Statewright：可视化状态机框架**（HN）
让 AI agent 行为可预测、可调试，直面 agent 可靠性痛点。

**6. 大规模 agent skill 库 `agentic-awesome-skills`**（GitHub Trending）
3,823+ 可复用 skills，支持 Claude Code / Codex / Cursor / Gemini CLI，含 CLI、MCP、插件与本地发现机制。

**7. CaRP：文档解析的置信度与可靠性**（arXiv）
揭示高整体准确率下的局部错误，且置信度校准不足以定位错误——对 RAG/文档摄取链路可靠性判断有直接价值。
http://arxiv.org/abs/2612.31361v1

**8. Rowboat：开源多 agent 系统 IDE**（HN）
支持编排与调试多 agent 协作，面向 agent 开发工具链。

**9. Claude-Red：用 SKILL.md 注入渗透测试方法论**（GitHub Trending）
"skill 即 context engineering"的极端案例，可借鉴提示组织方式与安全边界问题。

**10. livekit/agents：实时语音 AI agent 框架**（GitHub Trending）
生产级开源 voice agent 选择，可与 context/工具编排对照。
https://github.com/livekit/agents

**11. reverse-api-engineer：把任意网站逆向成强类型 API client**（GitHub Trending）
agent 自主浏览网页并生成结构化工具代码的实用示例。
https://github.com/kalil0321/reverse-api-engineer

**12. Superlog：自安装 + 自动修 bug 的可观测性工具**（HN）
与 agent 运行时监控、自动修复方向相关。

**13. Onyx：开源 chat UI**（HN）
可作为 RAG/LLM 应用的现成对话式知识库前端。


## 2026-12-22 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 重点推荐


**2. [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](http://arxiv.org/abs/2612.34253v1)** — 针对长时程 agent 记忆的 scope-complete 查询，用作用域感知检索绕开全量扫描与候选遗漏的覆盖-成本权衡，是 agent memory / RAG 检索策略的直接改进。

**3. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** — 3,899+ 个可复用 AI agent skill 目录，含本地 catalog 发现、agent 自主选择与 plan 预览，并提供 CLI、MCP 与插件接入；agent skill 生态与 MCP 集成的直接参考。

**4. [More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training](http://arxiv.org/abs/2612.34262v1)** — 揭示多模态 deep search agent 合成任务中"证据构建充分但解题必要"的偏差，对 agent 后训练的任务合成与 context engineering 有直接影响。


## 值得关注


**7. [NVIDIA/garak](https://github.com/NVIDIA/garak)** — LLM 漏洞扫描器，对模型做越狱/注入等安全探测；agent 与 RAG 系统上线前的红队评测值得一看。

**8. [VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers](http://arxiv.org/abs/2612.34255v1)** — 把 coding agent 当作通用视觉问题求解器来评测，提供 agent 能力边界与评测设计的新基准视角。


**10. [OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs](http://arxiv.org/abs/2612.34248v1)** — 用知识图谱约束 LLM 生成 UI 以贴合企业设计系统，是知识图谱 + LLM 约束生成在 agent/应用侧的落地案例。

## 工具与实验

**11. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** — 把任意网站逆向成带类型的 API client，可直接在 Claude Code、Codex、Cursor、OpenCode 中调用；把网页转结构化工具的 agent 工作流样本。


**13. [google-research/harness2](https://github.com/google-research/harness2)** — Google Research 新开源仓库（今日 +941 star），无描述；结合命名推测与 agent harness/评测框架相关，值得跟进确认。

**14. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — "个人交易 agent"，LLM agent 在金融决策场景的完整实现；同一模式可迁移到其他领域 agent 设计。


---

**一句话趋势**：今日热点集中在 agent 可靠性与可控性——从状态机约束、skill 目录与 MCP 生态，到安全红队与记忆检索改进；"把 agent 从 prompt 祈祷变成可建模、可评测、可控制"是贯穿主线。


## 2026-12-23 · 📡 今日 AI 播报

# 今日播报 · Agent 生态精选

**1. NVIDIA 开源 computer-use agent 基础设施 NOCA**
NVIDIA 推出可在隔离机器上驱动桌面、浏览器和终端的 computer-use agent 与 CLI，代表大厂对「agent 操作计算机」主线的设施级投入。
🔗 https://github.com/NVIDIA/NOCA

**2. Google 官方发布 Agent Skills 集合**
Google 官方出品的 skills 规范与写法，覆盖其产品与技术栈，适合作为 agent 扩展的最佳实践对齐基准。

**3. 3913+ 可复用 Agent Skills 汇编（含 MCP/CLI 三形态）**
覆盖 Claude Code、Codex、Cursor、Gemini CLI，提供本地 catalog 发现、agent 自主选择与 plan 预览，是 skills 生态与 MCP 集成的实用参考。

**4. Statewright：用可视化状态机约束 AI agent 可靠性**
把 agent 行为建模为可视化状态机以约束 LLM 非确定性，对做 agent 可靠性/编排的人有直接参考价值。

**5. NVIDIA garak：LLM/agent 安全红队扫描器**
用于探测提示注入、越狱等 agent/RAG 系统风险，是 agent 上线前红队测试的直接工具。
🔗 https://github.com/NVIDIA/garak

**6. FARM：LLM 编码 agent 做编译器 wrong-code 检测，CPU 协同分配降 token 成本**
发现 CPU 协同分配可大幅降 token 成本同时提升 3.6 倍候选吞吐，对 agent 规模化推理成本控制很值得看。
🔗 http://arxiv.org/abs/2612.37731v1

**7. Rowboat：面向多 agent 系统的开源 IDE**
可看多 agent 上下文与工具/流程的组织方式。

**8. FuseSpec：统一起草与验证的自推测解码框架**
让目标模型自身承担下一轮 draft，缓解轻量 drafter 容量瓶颈，对推理加速与 draft 质量权衡有参考价值。
🔗 http://arxiv.org/abs/2612.37709v1

**9. 研究：Holm 校正是否成了新的 "Delve"？**
分析 LLM 对 ICLR 投稿研究设计（问题/方法/评估选择）的统计影响，为 LLM 参与科研的渗透程度提供可量化证据。
🔗 http://arxiv.org/abs/2612.37726v1

**10. Onyx：开源聊天 UI（RAG/知识库问答前端）**
常被用作 RAG/知识库问答前端，适合当作可自托管的对话入口来评估。

**11. AIConsole：桌面端 AI 编辑器，可自定义 agent 工作流**
值得看其工具编排与本地集成方式。

**12. unifi-mcp：把真实网络设备暴露给 MCP 客户端的完整案例**
面向 UniFi（Network/Protect/Access）的 MCP server 与 Graph API 封装。
🔗 https://github.com/sirkirby/unifi-mcp

**13. google-research/harness2（暂无描述，star 增长快）**
从命名看与 harness/评测框架相关，值得后续关注是否成为 agent 评测范式的参考实现。

---
*共 13 条，已去重并按重要性排序。主题聚焦：computer-use 基础设施、Agent Skills 生态、agent 可靠性与安全、推理成本优化。*


## 2026-12-24 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 重点推荐

**NVIDIA 开源计算机使用 Agent「NOCA」**  
可在隔离目标机上操作桌面、浏览器与终端，今日 GitHub 涨星第一（+2,957），是 computer-use agent 方向目前最受关注的开源参考实现。  

**WebsiteBench：Agent 能否仅靠浏览器探索重建网站？**  
包含 70 个全栈网站的基准，要求 agent 在 16 小时内仅通过浏览器探索复刻离线站点，适合衡量长程浏览与工程落地的能力上限。  
http://arxiv.org/abs/2612.39766v1

**Busy Agents Act Like Humans：把心理学实验嵌入日常工作**  
将经典心理学实验嵌入“日常工作任务”来评测 LLM agent，避免其凭训练记忆识破实验设置，揭示了 agent 评测中的污染与生态效度问题。  
http://arxiv.org/abs/2612.39769v1

**Helpful to the User, Harmless to Others? Web Agent 冲突场景基准**  
在真实服务场景下构建“满足用户请求”与“不损害第三方”冲突的 web agent 基准，对 agent 安全对齐与权衡决策有直接参考价值。  
http://arxiv.org/abs/2612.39754v1

## 工程与工具

**Statewright：用可视化状态机让 AI agent 更可靠**  
显式状态机约束 agent 行为路径，减少 LLM 自由发挥导致的不可控性，适合关注 agent 可控性的读者。  

**Rowboat：面向多 agent 系统的开源 IDE**  
为多 agent 协作提供专门的开发与调试环境，值得看其如何组织 agent 编排与工具调用。  

**reverse-api-engineer：把任意网站逆向为带类型的 API 客户端**  
兼容 Claude Code、Codex、Cursor、OpenCode，可为 agent 提供网页数据接入能力，今日 +851 星。  

**agentic-awesome-skills：3,925+ 可复用 Agent Skills 集合**  
支持 Claude Code、Codex、Cursor、Gemini CLI，并提供 CLI、MCP 与插件接入，适合快速装配 agent 能力目录，今日 +546 星。  

**Superlog：自动安装并可自修复 bug 的可观测性工具**  
面向 AI 应用与 agent 的可观测性和自动修复，降低 LLM 系统调试与上下文治理成本。  

**AIConsole：开源桌面 AI 编辑器**  
把可定制工作流嵌入桌面端 AI 编辑体验，关注其 agent 与工具编排思路及本地工作流集成。  

**Onyx：开源 Chat UI**  
可作为 RAG/LLM 应用的前端对话层，值得看其开源实现与接入自有检索、模型的扩展性。  

## 研究与基础设施

**AI 多 agent 协作刷新 FeMoCo 变分能量证书**  
两组 AI agent 协作收紧 FeMoCo 基态能量上界并发现新方法，是多 agent 自主科研在硬科学问题上可验证产出的案例。  
http://arxiv.org/abs/2612.39749v1

**DESA：面向 RL 专家的模型合并方法**  
弥补现有合并技术只考虑 SFT 结构的缺口，关注 agent 与推理模型的权重合并和复用技巧。  
http://arxiv.org/abs/2612.39741v1

**MLflow：Agent/LLM/ML 的开源 AI 工程平台**  
支持调试、评估、监控与成本控制，可作为 agent 应用的生产化观测底座。  
https://github.com/mlflow/mlflow

**vLLM：高吞吐、显存高效的 LLM 推理与服务引擎**  
自建 agent 后端模型服务的常用基础设施。  

**Streamlit：定位“agent-native”的数据应用框架**  
值得关注其向 agent 工作流演进的新表述。  
https://github.com/streamlit/streamlit


## 2026-12-25 · 📡 今日 AI 播报

# 今日 AI Agent 播报

## 1. 大厂官方放出 Agent Skills 仓库，context engineering 有了对照样本
Anthropic 与 Google 同日公开 Agent Skills 仓库，可直接观察两家如何把技能与上下文封装成可复用模块，是技能生态设计的正面对照。

## 2. RSIBench：首个系统评测 Agent 递归自我改进 Harness 的基准
覆盖 context、工具、反馈编排等 harness 层面，直接命中 agent harness 与 context engineering 的核心问题。
http://arxiv.org/abs/2612.41450v1

## 3. Ramulus：从想法到闭环的长期研究多 Agent 系统
把 agent 协作从单轮对话扩展到跨阶段持续任务，展示长期研究闭环的工程形态。
http://arxiv.org/abs/2612.41435v1

## 4. NVIDIA 开源 Computer-Use Agent：NOCA
可在隔离机器上操作桌面、浏览器与终端，是 computer-use agent 落地路径的参考实现。

## 5. LLM-as-a-Judge 偏差审计
审计直接输出概率的 LLM 裁判中的位置/多数/权威偏差，与 agent 自动评估与反馈环节强相关。
http://arxiv.org/abs/2612.41429v1

## 6. 跨异构模拟器的 Robot-Use Agent RL 训练
RUA-R1 在多种模拟器上做在线 RL，为 agent 训练的环境与数据扩展提供多环境范式。
http://arxiv.org/abs/2612.41437v1

## 7. Statewright：用可视化状态机约束 Agent 执行流程
针对 agent 不可靠/跑偏问题，提供确定性编排思路。

## 8. Rowboat：面向多 Agent 系统的开源 IDE
展示 agent 编排与调试的工程化形态（YC S24）。

## 9. LiteLLM：Agent/RAG 系统的模型接入基础设施
Rust 内核 + Python SDK 的轻量 AI Gateway，统一 100+ LLM API，带成本追踪、护栏、负载均衡与日志。

## 10. Superlog：自动安装的可观测性工具
自动定位并修复 bug，对 agent 与 LLM 应用的生产监控有参考价值（YC P26）。

## 11. reverse-api-engineer：把任意网站逆向成类型化 API 客户端的 Agent 工具
兼容 Claude Code、Codex、Cursor、OpenCode，展示 agent 工具调用链的实用集成形态。

## 12. 纯 Markdown 技能集：自主 ML 研究
跨模型评审循环、想法发现、实验自动化，不锁框架、可迁移到任意 LLM agent 的技能组织范例。
https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep

## 13. 其他值得一提的开源项目


## 2026-12-26 · 📡 今日 AI 播报

# 今日 AI Agent 播报

**1. MLflow：全链路 AI 工程与可观测性平台**
覆盖 agent/LLM/ML 的 debug、评测、监控与成本控制，做生产级 LLM 应用评估的首选参考。

**2. LiteLLM：统一模型接入网关**
Rust 核心 + Python SDK，OpenAI 格式统一调用 100+ LLM API，内置成本追踪、护栏、负载均衡与日志，适合作为 agent 的模型路由层。

**3. RSIBench：Agent Harness 自改进基准**
首个评测 agent 改写自身上下文/工具/反馈机制的基准，直击 context engineering 与递归自改进，值得关注其评测协议与失效模式。

**4. Ramulus：长周期研究多 Agent 系统**
覆盖从提出问题到"结题"的全流程编排，展示持久状态/记忆与多 agent 协作设计。

**5. Auditing LLM-as-a-Judge 偏差**
审计判别型 LLM 对位置、多数、权威等线索的偏差——凡用 LLM judge 做 agent/RAG 评估都应参考其偏差清单。

**6. Statewright：用状态机约束 Agent 行为**
将 agent 流程建模为显式可视化状态机，提升可预测性与可靠性，agent 编排可控性方案。

**7. RUA-R1：跨异构仿真器的机器人 Agent RL**
把在线 RL 扩展到多个异构仿真器，无需教师示范，关注跨环境泛化与训练管线设计。

**8. Rowboat：多 Agent 开源 IDE**
可视化、可调试的多 agent 开发环境，适合对比多 agent 编排工具。

**9. Hermes Agent（今日 +283 stars）**
NousResearch 官方"会随你成长"的 agent 项目，值得看其架构与可扩展性设计。

**10. vLLM：高吞吐 LLM 推理引擎**
显存高效的服务引擎，自建 RAG/agent 后端部署模型的事实标准。

**11. Looped Weight-Space Programming**
让 LLM 把算法单步"写进"权重、由循环 transformer 执行，是长程算法推理少用上下文的替代思路。
http://arxiv.org/abs/2612.41432v1

**12. Reverse API Engineer：网站逆向为类型化 API**
兼容 Claude Code / Codex / Cursor / OpenCode，体现 coding agent 在工具生成与数据采集中的落地。

**13. Superlog：自动安装的 Agent 观测性工具**
主打 agent/应用可观测性与自动修复，关注线上质量保障。

**14. AIConsole：可定制工作流的桌面 AI 编辑器**
本地桌面 agent/工作流工具，关注其上下文管理与工具调用设计。

**15. Onyx：开源可自托管聊天 UI**
常见于 RAG/agent 应用前端与接入层，适合评估替代方案。

**16. Agent Sprite Forge：Skill 化能力封装样例**
以 agent skills 形式把需求转成 2D 游戏素材乃至可玩网页游戏，有趣的能力注入示例。
https://github.com/0x0funky/agent-sprite-forge

---
*已去重合并：原 arxiv/github/hackernews 各条独立项按主题（可观测性、模型接入、agent 自改进、编排工具、评测偏差、训练管线）重排，无重复条目。*


## 2026-12-27 · 📡 今日 AI 播报

# 📰 今日 AI Agent 播报

## 🔬 研究前沿

**1. RSIBench：AI Agent 能否递归改进自身 Harness？**
评测 agent harness（上下文、工具、反馈的编排层）能否被 AI 自身递归改进，直击 agent 与 context engineering 的核心可演进性问题。

**2. Auditing LLM-as-a-Judge Biases in Decision Models**
系统审计 LLM 裁判在位置、多数、权威等线索下的偏差及其对决策阈值的影响，对用 LLM 做评测或路由的 agent 系统有直接参考价值。

**3. Ramulus：从灵感到闭环的持续研究多 Agent 系统**
覆盖从提出研究问题到最终闭环的长周期多 agent 系统，展示多 agent 在持续性与状态积累上的设计。

**4. RUA-R1：跨异构模拟器的机器人操作 Agent 强化学习**
在异构模拟器上用在线 RL 训练机器人操作 agent，规模化扩展与跨环境泛化的方法值得关注。

**5. Looped Weight-Space Programming：LLM 写入权重的长程算法推理**
让 LLM 把算法单步写入权重并用循环 transformer 迭代执行，是绕开上下文长度限制做长程推理的替代路径。

## 🛠️ 工具与基础设施

**6. Future AGI：Agent 观测与评测一体化平台**
开源端到端平台，覆盖 tracing、evals、simulations、datasets、gateway、guardrails，可自托管。
🔗 https://github.com/future-agi/future-agi

**7. Statewright：用可视化状态机约束 LLM Agent 行为**
针对"agent 可靠性"痛点的工程化方案，值得看状态机如何与 tool calling 结合。

**8. Rowboat：面向多 Agent 系统的开源 IDE**
把 agent 编排、调试和代码编辑放在同一界面，可作为构建 multi-agent 工作流的基础设施候选。

**9. Inspect AI：权威机构出品的 LLM 评测框架**
由英国政府 AI 安全机构（UKGovernmentBEIS）维护，适合做 agent 评测基线。
🔗 https://github.com/UKGovernmentBEIS/inspect_ai

**10. MinerU：复杂文档转 LLM-ready 数据**
把 PDF/Office 等复杂文档转成 markdown/JSON，是 agentic 工作流前置数据清洗的关键环节。
🔗 https://github.com/opendatalab/MinerU

## 💡 应用与参考

**11. Microsoft GraphRAG：图结构 RAG 代表性实现**
模块化图结构 RAG 系统，用知识图谱增强检索，RAG 进阶方案的标杆。
🔗 https://github.com/microsoft/graphrag

**12. reverse-api-engineer：把任意网站逆向为类型化 API Client**
可直接接入 Claude Code、Codex、Cursor，为 agent 扩展工具能力的实用 skill。

**13. Onyx：开源 Chat UI**
可接任意 LLM/检索后端，适合作为 RAG 或 agent 应用的自建前端层。

**14. AIConsole：可自定义工作流的桌面 AI 编辑器**
关注其如何在本地环境组织 prompt/工具/上下文，对 context engineering 有参考价值。

**15. Horizon：AI 驱动的个人新闻雷达**
中英文每日简报，展示 LLM agent 做信息聚合与摘要的完整应用形态。
🔗 https://github.com/Thysrael/Horizon

---
**今日主线**：agent 的"可评测性"与"可靠性"成为焦点——从 RSIBench 的自我改进 harness、LLM-as-Judge 偏差审计，到 Statewright 的状态机约束、Future AGI 与 Inspect AI 的评测基建，工具链正在向"可观测、可约束、可度量"收敛。
