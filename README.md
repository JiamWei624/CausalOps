# CausalOps

**面向因果分析、可复现统计与受控研究流程的本地工作台。** 从定义研究口径到审阅结果，都可以回查数据合同、人工批准和原生运行。适用于本地实验评估、产品分析与研究练习。

*Evidence-driven AI research workspace for causal inference, reproducible statistical analysis, and controlled agent workflows.*

[公开 Beta 源码](https://github.com/JiamWei624/CausalOps/tree/beta/react-workspace-0.21.0b2-20261117) · [快速安装](#快速安装) · [六步界面导览](docs/PUBLIC_BETA_VISUAL_TOUR.md) · [技术架构](docs/PUBLIC_BETA_ARCHITECTURE.md)

## 真实界面

**React 工作台 · 公开 NSW 研究。** 右侧显示研究上下文、统计运行和报告入口。

[![公开 Beta 0.21.0b2 的 NSW 研究工作台浏览器原图](docs/assets/visual-refresh/originals/workbench.png)](docs/assets/visual-refresh/originals/workbench.png)

<details>
<summary>查看已保存的描述性报告原图</summary>

**已保存报告 · 独立合成研究。** 图中显示实际采用的两组样本、比例及报告里的推断限制。

[![公开 Beta 0.21.0b2 已保存描述性报告的浏览器原图](docs/assets/visual-refresh/originals/report.png)](docs/assets/visual-refresh/originals/report.png)

</details>

两张均为公开 Beta 0.21.0b2 的实际浏览器原图，来自不同研究。[六步界面导览](docs/PUBLIC_BETA_VISUAL_TOUR.md)

## 一次研究如何完成

**提出问题 → 导入数据 → 确认数据合同 → 采纳候选 → 正式人工批准 → 独立启动 → 阅读报告。**

分析单位、分母或观察窗口改变时，估计也可能改变。React 工作台先登记单表数据、双组编码、二元结果、单位和窗口。未知分配机制走描述性路径。具备所需登记和证据条件时，可经审计执行受限双组 A/B。报告保存真实样本、估计、限制及出处，证据诊断由用户显式触发。

[研究流程图及执行边界](docs/PUBLIC_BETA_ARCHITECTURE.md#从数据到可信结果) · [首次研究教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/REACT_WORKSPACE_GUIDE.md)

## 两条研究入口

- **React** 经 FastAPI 管理会话绑定、数据合同和原生固定研究链。公开版对话使用确定性回复。
- **Streamlit** 专业入口通过 ResearchService 组织合同、会话和运行上下文。LangGraph 负责路由、方法 RAG、人审中断与恢复。可选模型经授权提供受控候选或方法说明，默认关闭。
- **Python 原生工具**负责统计计算。正式执行受本地权限控制，实际运行与报告证据保存到 SQLite 和本地文件。17 项注册方法面向专业分析，适用条件按方法核对。

[详细架构与源码](docs/PUBLIC_BETA_ARCHITECTURE.md) · [方法检索](docs/PUBLIC_BETA_ARCHITECTURE.md#agentrag-与会话上下文) · [报告证据链](docs/PUBLIC_BETA_ARCHITECTURE.md#报告证据与界面)

## 公开案例 · Hillstrom 营销邮件实验

| 比较组 | 访问人数 / 分配人数 | 两周访问率 |
| --- | ---: | ---: |
| 未发邮件 | 2,262 / 21,306 | 10.62% |
| 男装邮件 | 3,894 / 21,307 | 18.28% |

两组访问率相差 **7.66 个百分点**。此比较只涵盖指定两组和两周访问率，女装邮件组与长期利润需另行分析。[数据发布说明](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html) · [原分析表 1–2](https://stochasticsolutions.com/pdf/HillstromChallenge.pdf) · [案例图](docs/PUBLIC_BETA_ARCHITECTURE.md#hillstrom-公开案例)

## 快速安装

Windows x64 · Git · Python 3.11。以下命令固定到已验证的公开 **0.21.0b2** 源码提交，内置 React 资源无需重新构建。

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

启动器打开 React，并与完整 Streamlit 工作台共享本地工作区。[安装与升级](https://github.com/JiamWei624/CausalOps/blob/beta/react-workspace-0.21.0b2-20261117/docs/current/INSTALLATION.md) · [首次研究教程](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/current/REACT_WORKSPACE_GUIDE.md)

## 版本与验证

- **0.21.0b2** 是当前公开 Beta，面向本机单用户使用。截图、安装命令与公开验收均对应此版本。[公开验收](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-021b2/ACCEPTANCE.md) · [Windows CI](https://github.com/JiamWei624/CausalOps/actions/runs/44084568808)
- **main** 保留 **0.16.0** 历史预览源码。请按上方命令安装公开 Beta。
- **0.22.0b1** 是冻结且未发行的本地候选。

[公开 Beta 维护说明](https://github.com/JiamWei624/CausalOps/blob/beta/react-workspace-0.21.0b2-20261117/docs/releases/react-workspace-021b2/RELEASE_NOTES.md) · [限制与安全](https://github.com/JiamWei624/CausalOps/blob/32bb56c3521ac1e8c2e197ba7a4e602708bab0bb/docs/releases/react-workspace-beta/SECURITY_AND_LIMITS.md) · [MIT](LICENSE) · [贡献指南](CONTRIBUTING.md)
