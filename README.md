# BESS Simulation, Dispatch Optimisation & Sizing Tool

**English** | [中文](#中文说明)

A Python desktop tool for analysing commercial and industrial load data and for **simulating, optimising and sizing** a battery energy storage system (BESS). It answers three practical questions:

1. **Simulation**: if a battery is installed, how does it behave over a full year, and what are the bill and KPIs?
2. **Optimisation**: given tariffs and battery limits, what is the cost-optimal charge/discharge schedule?
3. **Planning**: how many battery cabinets should be installed, and what are the payback and NPV?

> Personal project, under active development (since Oct 2026). Tariffs, prices and battery specifications are example values.
>
> **The source code is kept private.** This repository is a project overview. A live demo or code walkthrough is available on request.

---

## Features

### Data
- Reads customer load files (Excel/CSV) in **wide** (one row per day) or **long** (one row per timestamp) format.
- Detects the time resolution (15 / 30 / 60 min) automatically and converts everything to one standard table.

### BESS model
- Separate charge and discharge efficiency, SOC limits and power limits.
- **Energy-conserving**: each command is limited by what the battery can physically deliver before SOC is updated, so energy never disappears through clipping.
- Tracks throughput and equivalent full cycles, and a **degradation cost per kWh** derived from cycle life.

### Simulation
- Full-year time-step simulation with three strategies:
  - **Peak shaving** (with off-peak recharge, deadband and safety margin)
  - **Self-consumption** (charge from surplus PV, discharge to cover the gap)
  - **Off-grid** (no grid backup: shortfall becomes unserved load, surplus becomes curtailment)
- Ramp-rate limiting and simulated PV (or a real PV file).
- KPIs and electricity bill under **time-of-use energy charges and monthly demand charges**.
- Off-grid KPIs: supply reliability, unserved energy, longest outage, curtailment.
- **Suggested Ptarget**: bisection search for the lowest peak target the battery can hold all year.

### Optimal dispatch (linear programming)
- Formulated as an LP and solved with SciPy / HiGHS.
- **Objective**: energy cost − feed-in revenue + demand charge + penalties + **battery degradation cost**.
- **Constraints**: power balance, SOC dynamics with efficiencies, initial/end SOC, monthly peak demand, battery and export limits.
- Three peak-target modes: `none`, `soft` (exceedance allowed but penalised) and `hard` (never exceeded; any gap is shed load).
- **Rolling horizon (MPC-style)**: plan 48 h ahead, execute 24 h, then roll forward, executing on the physical battery model.
- Built-in comparison against rule-based peak shaving.

### Planning and sizing
- Sweeps the number of cabinets (default 125 kW / 279 kWh per unit, configurable).
- For each size: annual saving, investment, payback, **NPV** and cycles per year, and whether the peak target is held all year.
- Recommends the size by shortest payback, highest NPV, or fewest units that hold Ptarget.
- Can be run with either rule-based peak shaving or optimal dispatch.

### Demand target (DM_T)
- Monthly demand target from the average-day load profile: the lowest flat line that the battery can shave under both energy and power limits (bisection).

### Load forecasting
- **XGBoost** day-ahead forecaster using only information available at forecast time (no data leakage).
- Benchmarked against "yesterday" and "last week" baselines, plus a perfect forecast as an upper bound (MAE, RMSE, MAPE, daily-peak error).
- **Forecast-based dispatch**: the LP plans on forecast load while the battery model executes on actual load, with real-time correction.

### Energy flow: AC vs DC coupling
- Models AC-coupled systems (separate PV inverter and PCS) and DC-coupled hybrid-inverter systems side by side.
- Automatic power-balance check (`load = pv − curtail + batt + grid − loss`) and comparison of import, export, curtailment, conversion losses and self-sufficiency.
- Formulas live in one file and can be **hot-reloaded** from the UI without restarting.

### Desktop HMI (PySide6 + Matplotlib)
Seven pages: **Home** (KPI tiles, system topology, monthly energy), **Load Profiles**, **Daily Profile**, **Heatmap & Duration**, **BESS Simulation**, **Energy Flow** and **Planning**. Includes hover tooltips, clickable legends, zoom/save toolbars and CSV export.

### Q&A assistant (prototype)
- Offline, rule-based assistant that answers questions by retrieving from a small knowledge base and calling the project's own simulation and sizing functions, so every number comes from the code.
- Has an interface ready for an LLM backend. Not yet connected to the HMI.

---

## Architecture: D-M-A-C layers

The code is organised in four layers, and every file name starts with its layer:

| Prefix | Layer | Contents |
|---|---|---|
| `DMAC_D_` | **Data** | Load file reader, constants |
| `DMAC_M_` | **Model** | BESS physical model, energy-flow formulas, load forecasting |
| `DMAC_A_` | **Algorithm** | Control laws, optimal dispatch (LP), sizing, demand target |
| `DMAC_C_` | **Closed loop / interaction** | Simulator, desktop HMI, assistant |

**Sign convention:** battery power `+` = discharge, `−` = charge; grid power `+` = import, `−` = export.

---

## Tech stack

Python · pandas · NumPy · SciPy (HiGHS LP solver) · XGBoost · PySide6 · Matplotlib

---

## Roadmap

- **Optimisation**: ramp-rate limits in the LP; deducting load-shedding losses in `hard` mode; an off-grid control law.
- **Tariffs**: a demand-tariff module (kW / kVA, 30-min intervals, 12-month rolling, time windows, network templates); connecting DM_T to the UI.
- **Forecasting**: temperature and holiday features; PV forecasting (pvlib + weather); feeding net-load forecasts into the BESS page.
- **Planning**: background thread with progress bar, saved price settings, "open BESS page with recommended size".
- **Data**: real Australian tariffs and PV data, cabinet quotes and datasheets.
- **Product**: web version and PDF report export.

## Limitations

- PV is simulated (clear-sky curve × daily cloud factor) unless a PV file is loaded.
- Tariffs, battery prices and specifications are example values; replace them with real quotes and tariffs before drawing conclusions.
- Economics use a simplified degradation model (annual saving fade).

---

<a id="中文说明"></a>

# 储能仿真、优化调度与容量规划工具

[English](#bess-simulation-dispatch-optimisation--sizing-tool) | **中文**

一个用 Python 写的桌面工具，用来分析工商业负荷数据，并对电池储能系统（BESS）做**仿真、优化和容量规划**。它回答三个实际问题：

1. **仿真**：装了电池以后，全年运行起来是什么样？电费和各项指标是多少？
2. **优化**：给定电价和电池限制，电池怎么充放电最省钱？
3. **规划**：应该装几个电池柜？回收期和 NPV 是多少？

> 个人项目，2026 年 10 月开始，仍在开发中。电价、价格和电池规格都是示例值。
>
> **源代码不公开**，这个仓库只是项目介绍。需要的话可以现场演示或讲解代码。

---

## 功能

### 数据
- 读取客户的负荷文件（Excel/CSV），支持**宽表**（每天一行）和**长表**（每个时间点一行）。
- 自动识别时间间隔（15 / 30 / 60 分钟），统一转换成标准表格。

### 电池模型
- 充电效率和放电效率分开算，有 SOC 上下限和功率上限。
- **能量守恒**：先按电池实际能提供的功率限制指令，再更新 SOC，不会因为截断让能量凭空消失。
- 统计吞吐量和等效循环次数，并按循环寿命算出**每 kWh 的电池损耗成本**。

### 仿真
- 全年逐时间步仿真，三种策略：
  - **削峰**（带低谷回充、死区和安全裕量）
  - **自发自用**（光伏富余就充电，不够就放电补缺口）
  - **离网**（没有电网兜底：供不上的部分算切负荷，多出来的算弃光）
- 爬坡率限制；光伏可以模拟，也可以导入真实数据。
- 在**峰谷电价 + 月度需量电费**下计算电费和各项指标。
- 离网指标：供电可靠率、缺电量、最长停电时长、弃光率。
- **建议 Ptarget**：用二分法找出电池全年都能守住的最低削峰目标。

### 优化调度（线性规划）
- 建成线性规划（LP），用 SciPy / HiGHS 求解。
- **目标函数**：购电费 − 馈电收入 + 需量电费 + 惩罚项 + **电池损耗成本**。
- **约束**：功率平衡、带效率的 SOC 递推、初始和期末 SOC、月度最高需量、电池和馈电上限。
- 三种削峰目标模式：`none`（不设）、`soft`（允许超但重罚）、`hard`（绝不超，缺口用切负荷补）。
- **滚动优化（MPC 思路）**：每次往后看 48 小时做计划，只执行 24 小时，再往前滚；执行时用电池物理模型。
- 内置和规则削峰的对比。

### 容量规划
- 扫描电池柜个数（默认每柜 125 kW / 279 kWh，可修改）。
- 每种个数计算年节省、投资、回收期、**NPV**、年循环次数，以及能否全年守住削峰目标。
- 按回收期最短、NPV 最大、或守住 Ptarget 的最少个数给出推荐。
- 可以选择用规则削峰或优化调度来算。

### 需量目标（DM_T）
- 按每个月的月均日负荷曲线，求电池在能量和功率两个限制下能削到的最低水平线（二分法）。

### 负荷预测
- **XGBoost** 日前预测，只用预测时刻之前的数据，不会"偷看未来"。
- 和"昨天同一时刻""上周同一时刻"两个基准、以及完美预测（上限）比较，指标有 MAE、RMSE、MAPE 和日最高负荷误差。
- **基于预测的调度**：LP 用预测负荷做计划，电池模型用真实负荷执行，并做实时修正。

### 能量流：交流耦合 vs 直流耦合
- 同时建模交流耦合（光伏逆变器 + PCS 各一台）和直流耦合（混合逆变器）两种系统。
- 自动检查功率平衡（`load = pv − curtail + batt + grid − loss`），并对比购电、馈电、弃光、转换损耗和自给率。
- 公式集中在一个文件里，界面上可以**热重载**，不用重启。

### 桌面界面（PySide6 + Matplotlib）
共 7 个页面：**Home**（KPI 方块、系统拓扑、月度用电）、**Load Profiles**、**Daily Profile**、**Heatmap & Duration**、**BESS Simulation**、**Energy Flow**、**Planning**。支持悬停读数、点击图例显示或隐藏、缩放和保存，以及导出 CSV。

### 问答助手（原型）
- 离线、基于规则的助手：先在小型知识库里检索，再调用项目自己的仿真和规划函数作答，所有数字都来自代码。
- 已预留接入大模型的接口，还没接进桌面界面。

---

## 架构：D-M-A-C 四层

代码分成四层，每个文件名都以所属层开头：

| 前缀 | 层 | 内容 |
|---|---|---|
| `DMAC_D_` | **数据** | 负荷文件读取、常量 |
| `DMAC_M_` | **模型** | 电池物理模型、能量流公式、负荷预测 |
| `DMAC_A_` | **算法** | 控制律、优化调度（LP）、容量规划、需量目标 |
| `DMAC_C_` | **闭环 / 交互** | 仿真引擎、桌面界面、问答助手 |

**符号约定**：电池功率 `+` = 放电，`−` = 充电；电网功率 `+` = 购电，`−` = 馈电。

---

## 技术栈

Python · pandas · NumPy · SciPy（HiGHS 线性规划求解器）· XGBoost · PySide6 · Matplotlib

---

## 后续计划

- **优化**：LP 加入爬坡率限制；`hard` 模式扣除切负荷损失；离网控制律。
- **电价**：需量电价模块（kW / kVA、30 分钟、12 个月滚动、时间窗口、电网模板）；DM_T 接进界面。
- **预测**：加入气温和节假日特征；光伏预测（pvlib + 天气）；把净负荷预测接进 BESS 页面。
- **规划**：后台线程和进度条、保存价格配置、"按推荐个数打开 BESS 页面"按钮。
- **数据**：接入澳洲真实电价和光伏数据、电池柜报价和 datasheet。
- **产品化**：网页版、导出 PDF 报告。

## 已知局限

- 没有导入光伏文件时，光伏是模拟的（晴空曲线 × 每日云量系数）。
- 电价、电池价格和规格都是示例值，得出结论前要换成真实报价和电价。
- 经济性计算用的是简化的衰减模型（年节省逐年递减）。
