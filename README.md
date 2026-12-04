# CausalOps

**用于因果分析与可复现统计的本地研究工作台。** 从数据口径和方案审核出发，执行受限的统计研究，并将结果关联到实际运行与证据。

*An evidence-gated analytics workbench for causal inference, descriptive statistics, and reproducible reporting.*

**最新公开 Beta · 0.21.0b2** · Windows x64 / Python 3.11

React · TypeScript · FastAPI · Streamlit · LangGraph · SQLite

[公开 Beta 源码](https://github.com/JiamWei624/CausalOps/tree/beta/react-workspace-0.21.0b2-20261117) · [快速安装](#快速安装) · [React 使用教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/REACT_WORKSPACE_GUIDE.md) · [技术架构](docs/PUBLIC_BETA_ARCHITECTURE.md)

## 为什么做 CausalOps

同一句业务问题，换一个分析单位、分母或观察窗口，结论就可能改变。CausalOps 把这些选择写进版本化数据合同，将候选、采纳、正式批准和启动分别记录。读报告时可以追到本次运行，核对数值、方法和适用范围。适合希望留下完整分析依据的产品分析、实验评估和研究练习。

## 真实界面

![0.21.0b2 React 工作台，左侧为会话，中间为对话，右侧展示已完成的公开 NSW 研究及其产物](https://raw.githubusercontent.com/JiamWei624/CausalOps/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-021b2/assets/b2-upgrade-experiment-panel.png)

*0.21.0b2 安装版浏览器截图。示例使用公开 NSW 研究数据，右侧显示研究状态与报告入口。*

<details>
<summary>查看已保存的描述性报告</summary>

![0.21.0b2 真实描述报告，展示两组样本量、比例、百分点差与解释限制](https://raw.githubusercontent.com/JiamWei624/CausalOps/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-021b2/assets/b2-upgrade-descriptive-report.png)

*0.21.0b2 安装版浏览器截图，使用合成验收数据。分配机制未知时，报告展示描述性差异及其限制。*

</details>

## 核心功能

| 任务 | 公开 Beta 的能力 |
| --- | --- |
| 登记数据与目标 | 从 CSV 或 Parquet 导入单表，确认分析单位、指标、两组编码、分配机制和观察窗口。 |
| 规划与执行 | React 生成有限的确定性候选。显式采纳、正式人工批准、独立启动后，原生工具执行描述性统计或符合条件的双组 A/B 分析。 |
| 阅读与核查 | 查看实际 Run、样本、方法、单位、限制及报告。推断区间只在实际执行相应分析时展示。 |
| 诊断与决定 | 显式运行六项确定性证据检查，记录采纳、拒绝或暂缓等决定及历史修订。 |
| 专业分析 | Streamlit 完整工作台提供 17 项注册统计方法的专业入口、原单次研究及受约束的模型候选。各方法有自己的输入和设计条件。 |

## 一次研究如何完成

**提出问题 → 导入数据 → 确认数据合同 → 生成并采纳候选 → 正式人工批准 → 独立启动 → 查看报告及证据。**

例如，比较两组二元结果时，先确认每行代表的观察单位及组别来源。分配机制未知时走描述性路径。符合登记条件的随机实验会在描述性运行和证据核查后进入 A/B 分析。批准绑定具体方案与数据。聊天、诊断及研究决定没有启动统计执行的权限。

## 技术架构

```mermaid
flowchart LR
    R["React 对话工作台"] --> A["FastAPI 应用入口"]
    A --> C["研究协调器"]
    S["Streamlit 专业工作台"] --> G["ResearchService / LangGraph"]
    G --> K["本地方法知识检索"]
    G --> T["原生统计工具"]
    C --> T
    T --> E["SQLite、Run 与报告"]
    C --> E
```

- **Agent 与上下文**。React 公开版采用本地确定性对话与候选，按会话和每轮保存当时的研究绑定。Streamlit 的 LangGraph 路径负责受限路由、方法检索、待审方案、人审中断与恢复。
- **RAG**。本地方法卡通过字符 n-gram TF-IDF 和余弦相似度检索，保留来源和段落位置。方法知识用于解释研究条件。
- **统计与证据**。Python 原生工具计算统计量，Run 保存方法、口径和结果。固定流程通过 ReportManifest 绑定原生运行。模型接入属于专业入口的可选能力，默认关闭，外发需要明确授权。

[架构与源码入口](docs/PUBLIC_BETA_ARCHITECTURE.md) · [自动化与审批教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/AUTOMATION_GUIDE.md)

## 真实研究案例 · 营销邮件与两周访问率

Hillstrom 实验将 64,000 名客户随机分到三组。公开示例只比较**男装邮件组**和**未发邮件组**，结果是分配后两周内是否访问网站。

| 比较组 | 访问人数 / 分配人数 | 两周访问率 |
| --- | ---: | ---: |
| 未发邮件 | 2,262 / 21,306 | 10.62% |
| 男装邮件 | 3,894 / 21,307 | 18.28% |

按各自分配组计算，男装邮件组高 **7.66 个百分点**。这个结果回答指定两组及两周内的访问差异，长期利润和其他人群需另行研究。原始数据需从发布方取得。[数据发布说明](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html) · [原分析表 1–2](https://stochasticsolutions.com/pdf/HillstromChallenge.pdf) · [案例流程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/AUTOMATION_GUIDE.md)

## 工程验证与评测

0.21.0b2 的冻结提交通过 Windows / Python 3.11 GitHub CI。公开的发布前验收另记录 **56 项源码定向 Python 检查、32 项已安装 wheel 定向检查、37 项前端检查**及生产构建通过。各数字属于不同检查范围，不能相加为产品任务成功率。浏览器验收使用公开或合成研究数据及脚本操作，独立真人试用尚无正式验收数据。

[公开 CI](https://github.com/JiamWei624/CausalOps/actions/runs/44084568808) · [0.21.0b2 发布前验收记录](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-021b2/ACCEPTANCE.md)

## 快速安装

以下命令对应公开 Beta **0.21.0b2**。在 Windows x64 准备 Git 与 Python 3.11 后，从公开分支获取源码并固定到已验证提交。源码自带 React 构建产物，普通安装无需 Node.js。

```powershell
git clone --single-branch --branch beta/react-workspace-0.21.0b2-20261117 https://github.com/JiamWei624/CausalOps.git CausalOps-beta
cd CausalOps-beta
git checkout --detach 32bb56c3521ac1e8c2e197ba7a4e602708bab0bb
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-windows-py311.lock.txt
.\.venv\Scripts\python.exe -m pip install --no-deps .
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\causalops-workbench.exe --workspace .\causalops-workspace
```

启动器打开 React，完整 Streamlit 入口共享同一工作区。公开分支提供源码及版本化文档。已持有可核验 wheel 的用户可按安装文档操作。[安装与升级](https://github.com/JiamWei624/CausalOps/blob/beta/react-workspace-0.21.0b2-20261117/docs/current/INSTALLATION.md) · [首次研究教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/REACT_WORKSPACE_GUIDE.md)

## 版本演进

| 版本 | 状态与范围 |
| --- | --- |
| **0.16.0** | 旧公开预览。仓库默认分支 main 的源码仍对应此版本。 |
| **0.21.0b2** | 最新公开 Beta。增加 React 研究工作台，保留 Streamlit 专业入口。本文截图、工程验证与安装命令均对应此版本。 |
| **0.22.0b1** | 未发行的本地研发候选。探索了结构化结果读取、研究决定记忆、主动证据诊断和单轮受控后续研究。未达到发行门槛，模型增强能力维持试验级。 |

## 已知限制与贡献

公开 Beta 面向本地单用户。React 主链限单表、双组、二元结果和受限设计。专业入口需分别核对识别条件与数据适用范围。登记的随机化声明、样本平衡或完成状态均不足以证明全部因果假设。模型默认为关闭，项目尚处原型阶段。

[公开 Beta 的限制与安全说明](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-beta/SECURITY_AND_LIMITS.md) · [MIT License](LICENSE) · [贡献指南](CONTRIBUTING.md) · [安全问题报告](SECURITY.md)
