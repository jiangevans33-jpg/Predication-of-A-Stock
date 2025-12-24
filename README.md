# A-Stock Predict（短线选股量化系统：次日胜率版）

> 目标：**收盘后选股**，基于“次日开盘买入”的胜率/期望值进行排序与风控，并提供 Streamlit 可视化、事件驱动回测与（可选）分钟级路径预测。

---

## 主要能力

- **候选池构建（偏胜率）**：以活跃度（换手率）、量比、动量（涨跌幅区间）为主；可叠加“涨停池/强势池”增强召回。
- **热点板块过滤（可选）**：通过 AkShare（东方财富 EM 榜单）获取行业/概念热度，并把“板块综合强度”注入候选特征；接口不可用时自动降级。
- **模型训练与预测**
  - 基线模型：`HistGradientBoostingClassifier`（sklearn）
  - 特征：成交额/换手率/量比、动量收益、ATR14%、均线乖离、K线实体/振幅、开盘跳空、涨停标记等（见 `model.FEATURE_COLS`）
  - 标签（默认）：**次日开盘进场**，若当日先触发止损（2%）则判负；若触发“动态止盈（ATR）+ 双边手续费覆盖”且未先止损则判胜
  - 产物：模型与 scaler 以 artifact 方式落盘到 `results/`，并写入索引便于线上加载
- **策略生成（Top1 满仓）**
  - 止损：2%
  - 止盈：优先使用模型建议的 ATR 动态止盈；也支持无固定止盈 + trailing stop
  - 支持 **胜率阈值空仓**（低于阈值不交易）
- **回测与分析**
  - 事件驱动回测（支持分钟级优先、日线降级）：`event_backtest.py`
  - 基线时间序列交叉验证评估：`evaluate_model.py`
  - 其他：TopN 回测、滚动回测、校准与加权实验等脚本（见下文）
- **可视化与交互**
  - Streamlit 前端：候选/热点、预测与导出、次日路径生成（Brownian bridge / linear）、历史结果下载等

---

## 数据与权限说明

- 主要行情数据来自 **TuShare**：需要设置 `TUSHARE_TOKEN`（或兼容 `TS_TOKEN`）。
- `data_fetch.py` 按“2000 权限”口径实现：以 `daily` / `daily_basic` / `stock_basic` / `pro_bar` 为主。
- 分钟数据：`get_minute_history()` 会尝试从 TuShare 获取；若权限/接口不可用会返回空并自动降级。

---

## 安装

### 1) 安装依赖

```bash
pip install -r requirements.txt
```

`requirements.txt` 当前包含：pandas、numpy、scikit-learn、plotly、tushare、streamlit、joblib、pytest。fileciteturn0file1

### 2) 可选依赖（按需安装）

这些能力在代码中是“可选/增强”，缺失时会自动降级或相关脚本不可运行：

- 热点板块（AkShare）：`pip install akshare`
- LightGBM 系列实验：`pip install lightgbm matplotlib`
- Plotly 导出 PNG（可选）：`pip install kaleido`

---

## 环境变量

Linux/macOS (bash/zsh)：

```bash
export TUSHARE_TOKEN="YOUR_TUSHARE_TOKEN"
```

Windows (PowerShell)：

```powershell
setx TUSHARE_TOKEN "YOUR_TUSHARE_TOKEN"
```

---

## 快速开始

### 0) 环境自检（推荐）

```bash
python doctor.py
```

该脚本会检查 TuShare token、核心模块导入、热点板块能力（AkShare）以及做一次轻量 smoke test。

### 1) 启动 Web UI（Streamlit）

```bash
streamlit run app.py
```

UI 提供：
- 热点板块榜单展示与候选筛选
- 预测结果排序、阈值空仓、导出 picks（并写入 `picks_history.csv`）
- 单股“次日分时路径”生成与下载（CSV/HTML，PNG 视环境而定）
- 批量对比（TopN 胜率口径对比）等辅助功能

> 注意：UI 支持将 NEXTDAY 参数写回 `config.py`（默认开启）。如在多人协作/CI 环境，请谨慎使用该功能。

### 2) 每日离线 pipeline（收盘后执行）

```bash
python daily_run.py --date 20251223
```

输出：
- `results/recommendation_YYYYMMDD.json`：当日推荐与预测摘要
- `results/event_backtest_result_YYYYMMDD.csv`：事件驱动回测结果（若成功运行）
- `results/strategy_state.json`：策略在线门槛状态（prob_threshold 等）

### 3) 单/多股票快速预测（简版）

```bash
python predict_by_code.py 600519 000001
```

输出：`results/predictions_by_code_{code}_{date}.csv`

### 4) 日内窗口预测与次日路径（单标的）

```bash
python predict_intraday.py --symbol 600519 --date 20251223
```

输出（按可用数据生成）：
- `results/recommendation_{date}_{symbol}.json`
- `results/recommendation_{date}_{symbol}.html`（若分钟数据可用）
- `results/pred_nextday_{date}_{symbol}.csv` / `.html` / `.png(可选)`

---

## 评估与回测

### 基线评估（时间序列 CV）

项目内置了简化基线评估说明与命令示例：fileciteturn0file0

常用命令（示例）：

```bash
python evaluate_model.py \
  --top-n 300 \
  --start-date 20210101 \
  --min-history 120 \
  --n-splits 4 \
  --threshold 0.5
```

输出（`results/`）：
- `baseline_metrics.csv`：每个 fold 的评估结果
- `predictions_fold_*.csv`：每个 fold 的预测样本与概率

> 评估脚本支持 `--label-type`：  
> - `next_open_entry`：与主策略一致（TP/SL 事件标签）  
> - `open_to_close`：次日开盘→收盘方向（更贴近“日内方向”）

### 事件驱动回测

对某次推荐 JSON 进行回测：

```bash
python event_backtest.py \
  --predictions results/recommendation_20251223.json \
  --use-minute
```

输出：`results/event_backtest_result_20251223.csv`

---

## 配置（config.py）

常用参数（可按需调整）：
- `STOP_LOSS_PCT`：止损比例（默认 0.02）
- `ATR_K / MIN_TP / MAX_TP`：动态止盈计算与约束
- `TRAILING_STOP_ENABLED / TRAILING_STOP_DISTANCE`：是否启用 trailing stop
- `DAILY_EXPOSURE / START_CAPITAL`：资金与暴露（用于回测/策略扩展）
- `NEXTDAY_MODEL / NEXTDAY_VOL_SCALE / NEXTDAY_SEED / NEXTDAY_TREND_WEIGHT`：次日分时路径生成参数

---

## 目录结构（脚本导览）

- `app.py`：Streamlit UI 主入口
- `config.py`：全局默认参数
- `data_fetch.py`：TuShare 数据获取（2000 权限口径，含分钟线尝试）
- `indicators.py`：候选池与热点板块（AkShare 可选）
- `model.py`：特征、标签、训练、预测、artifact 持久化
- `strategy.py`：Top1 策略生成（阈值空仓、TP/SL/TSL）
- `daily_run.py`：日常 pipeline（推荐生成 + 回测 + 简单在线门槛更新）
- `event_backtest.py`：事件驱动回测（分钟优先、日线降级）
- `evaluate_model.py`：基线评估（时间序列 CV）
- 研究/实验脚本（可选依赖较多）：
  - `improve_model_lightgbm.py`, `improve_model_lgbm_tune.py`, `improve_model_lgbm_weighted.py`
  - `compute_calibration_metrics.py`, `compare_recalibration_methods.py`
  - `backtest_topn.py`, `backtest_rolling.py`, `diagnostic_full_backtest.py`, `backtest_analysis.py`
  - `generate_report_top3.py`, `results_analysis.py`, `return_weighting_experiments.py`, `recall_experiments.py`

---

## results/ 产物说明

典型文件（按脚本执行情况产生）：

- `model_artifact_YYYYMMDD_HHMMSS.pkl`：模型+scaler+meta（joblib）
- `artifact_index.json`：artifact 索引
- `recommendation_YYYYMMDD.json`：每日推荐（策略输出）
- `event_backtest_result_YYYYMMDD.csv`：事件回测结果
- `picks_history.csv`：UI 导出推荐的历史记录（含特征快照）
- `baseline_metrics.csv` / `predictions_fold_*.csv`：评估输出
- `ui_nextday_params.json` / `nextgen_state_*.json`：UI 次日路径参数与状态缓存

---

## 已知问题与改进建议（来自代码全量巡检）

1. **依赖声明不完整**  
   - 热点板块依赖 `akshare`；LightGBM 实验依赖 `lightgbm/matplotlib`；Plotly 导出 PNG 依赖 `kaleido`。建议在 README 中明确“可选依赖”，或拆分 `requirements-dev.txt`/`extras`。
2. **`daily_run.py` 评估段落存在变量名错误风险**  
   - `ret = (close - open) / open` 处使用了 `open`（内置函数名）而非 `open_`，会导致运行时报错或行为异常。建议修复为 `open_` 并补充单元测试。
3. **候选池一致性**  
   - `daily_run.py` 当前直接以 `get_realtime_quotes()` 作为候选输入 `predict_future()`，未使用 `indicators.select_candidates()` 的热点过滤与动量/活跃筛选逻辑。若希望线上与 UI 一致，建议改为复用 `select_candidates()` 产出的候选池。

---

## 免责声明

本项目仅用于学习与研究量化交易/机器学习流程，不构成任何投资建议。实盘交易存在重大风险，请在合规前提下自行评估与承担风险。
