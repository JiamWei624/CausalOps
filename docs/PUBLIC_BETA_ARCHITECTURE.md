# CausalOps 公开 Beta 架构 · 0.21.0b2

本文对应 [公开 Beta 源码快照](https://github.com/JiamWei624/CausalOps/tree/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb)。仓库 main 保留 0.16.0 预览源码。下列源码链接固定到公开 Beta 的产品提交。

## 两条研究入口

[![公开 Beta system-architecture](assets/visual-refresh/png/system-architecture.png)](assets/visual-refresh/svg/system-architecture.svg)

| 层次 | 主要职责 | 公开源码 |
| --- | --- | --- |
| 启动器与交互 | 同一工作区启动 React 和 Streamlit，校验内置前端资源和服务身份。 | [启动器](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/workspace_launch.py) · [React](https://github.com/JiamWei624/CausalOps/tree/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/frontend/src) · [Streamlit](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/ui/workbench.py) |
| React 应用 | 接收数据、会话、合同、候选及用户操作，返回研究状态和回执。 | [FastAPI](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/react_api.py) · [会话绑定](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/chat_sessions.py) · [候选与合同](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/research_setup.py) |
| 原生自动化 | 让步骤按依赖执行，预算与批准核验后才运行工具。运行时保存暂停、取消、继续及发布状态。 | [执行入口](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/research_execution.py) · [有界协调器](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/automation_coordinator.py) |
| 专业研究编排 | 专业单次研究使用 LangGraph。状态图帮助组织意图路由、方法研究、人审中断与恢复。 | [ResearchService](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/research_service.py) · [研究状态图](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/orchestration/research_graph.py) |
| 统计工具 | 17 项注册方法分入探索、研究、进阶工具。独立验证设计和字段后才计算。 | [方法注册与分派](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/assistant/contracts.py) · [统计估计器](https://github.com/JiamWei624/CausalOps/tree/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/estimators) |
| 结果与追溯 | 保存原生 Run、任务证据、实际方法及报告，读取或导出时核对研究身份。 | [自动化报告投影](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/automation_results.py) · [专业研究存储](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/research/repository.py) · [证据问答](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/automation_answer.py) |

## 从数据到可信结果

[![公开 Beta 的研究设计、可信统计及证据追踪全景](assets/visual-refresh/png/capabilities.png)](assets/visual-refresh/svg/capabilities.svg)

[![公开 Beta research-workflow](assets/visual-refresh/png/research-workflow.png)](assets/visual-refresh/svg/research-workflow.svg)

1. **范围**。单表两组二元研究登记分析单位、结果及组编码、时间窗口和分配机制。用户的随机化声明始终保留为声明。
2. **权限**。候选只用于审阅。采纳、正式批准和独立启动有各自的操作，批准绑定实际数据与计划版本。
3. **计算**。固定随机实验链为 S01 数据与设计审计、S02 描述性运行、S03 上游证据核对、S04 A/B 效果运行、S05 报告。分配机制未知的受限路径执行四步描述性流程，省略 S04。统计结果来自本机 Python。
4. **追溯**。报告通过已保存的任务、上游步骤、Run 和原生结果解释数字。均值差、百分点与区间适用性分别呈现。
5. **复核**。显式诊断核查研究身份、分配声明、窗口、Run 一致性、指标单位及报告来源。研究决定可以保留原因和修订历史，供同一任务回看。指南中的旧版本截图继续按其采集版本理解。

[固定链源码](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/automation_contracts.py) · [自动化教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/AUTOMATION_GUIDE.md) · [0.21.0b2 维护说明](https://github.com/JiamWei624/CausalOps/blob/beta/react-workspace-0.21.0b2-20261117/docs/releases/react-workspace-021b2/RELEASE_NOTES.md)

## Agent、RAG 与会话上下文

[![专业路径中的词法方法检索与引用](assets/visual-refresh/png/method-retrieval.png)](assets/visual-refresh/svg/method-retrieval.svg)

- **React 默认体验**。公开版对话使用本地确定性解释。会话绑定含当前研究、数据和运行引用，每次回答保存其所属绑定。会话切换及历史阅读保留各自的来源。
- **专业工作流**。Streamlit 经 ResearchService 进行规则和受限任务分流。LangGraph 持久化检查点和人审中断。恢复时仍需领域服务核对原批准。React 固定研究直接走原生协调器。
- **检索与引用**。冻结知识库由方法卡、分段及来源记录组成。检索结合字符 n-gram TF-IDF、余弦相似度和词法锚点，按卡及相关段落返回依据。引用校验绑定本轮命中和来源版本。方法卡的适用条件是供审阅的知识，当前数据能否满足需另行核实。
- **模型和工具**。当专业单次研究的任务与许可允许时，ResearchService 可将已登记的合同摘要、相关会话上下文和检索内容用于规划候选；方法解释单独校验本轮引用。专业工作台的受限候选入口也可在确认外发范围后调用模型，并在本地校验合同与方法白名单。统计运行由原生工具按方法和正式批准执行。公开模型默认关闭。

[方法卡](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/knowledge/catalog.json) · [词法检索与引用校验](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/knowledge/retrieval.py) · [LangGraph 入口](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/orchestration/research_graph.py) · [React 教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/REACT_WORKSPACE_GUIDE.md)

[会话上下文](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/conversation.py) · [合同摘要](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/task_readiness.py) · [受限候选校验](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/src/causalops/application/constrained_planning.py)

## 适用边界与验证口径

React 支持单表、双组、二元结果的受限描述与 A/B。专业入口的注册方法含相关、回归、DID、倾向方法及进阶工具。注册数量表示专业工具面。具体研究能否执行取决于数据结构、方法前提和授权。六项确定性诊断由用户显式触发，其余规则在此版本未实现。系统按本地单用户环境设计。

公开发布前验收及 Windows CI 单列记录。浏览器验证来自实际安装环境的脚本操作。当前未完成独立真人试用。0.22.0b1 的结构化结果读取、扩展研究决定记忆、主动证据诊断和单轮受控后续研究属于未发行的本地候选。

[工程和浏览器验收](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-021b2/ACCEPTANCE.md) · [公开 CI](https://github.com/JiamWei624/CausalOps/actions/runs/44084568808) · [安全与限制](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-beta/SECURITY_AND_LIMITS.md) · [返回项目主页](../README.md)

## 报告证据与界面

[![证据如何从批准流向 Run 与报告](assets/visual-refresh/png/evidence-trace.png)](assets/visual-refresh/svg/evidence-trace.svg)

[六步实际界面导览](PUBLIC_BETA_VISUAL_TOUR.md)

## Hillstrom 公开案例

[![Hillstrom 指定两组的两周访问率与绝对差](assets/visual-refresh/png/hillstrom-case.png)](assets/visual-refresh/svg/hillstrom-case.svg)

示例仅比较男装邮件组和未发邮件组，结果为两周内是否访问网站。[原始数据发布说明](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html) · [原分析表 1–2](https://stochasticsolutions.com/pdf/HillstromChallenge.pdf)
