# DP-SHADOW-R2.1-FINAL-GO-NO-GO-01 — 最终确认性 OOS 验收报告

**最终结论：整体 NO-GO。** 250ms 与 1000ms 两条轨道均未通过冻结 R2.1 准入硬门槛；不申请、不启用 1U × 5 实盘试验，`dp-live`、Kill Switch、交易凭据和生产 Shadow 均未触碰。

- 评分执行时间（UTC）：2026-12-17T15:17:34Z
- 有效 OOS 起点：`1797420796031` ms（2026-12-16T11:28:16.031Z，冻结预注册）
- 冻结预注册 SHA256：`9919fdd91134634cfba4487156c730cad087ea01e0cc2c5dd0edf9406fe97d23`
- 冻结记录 SHA256：`55c0f867380aa65ee9783cc49fffbcca1a1a7c357c2fdb18f180fd8dfabbca2f`
- 本轮只读离线复算；未修改生产 Shadow、原始账本、策略、费用、Gate、冻结预注册或历史 R1/R2/R2.1 产物。

## 1. 最终判定摘要

| 轨道 | 综合评分/100 | 通过硬门槛数 | 轨道判定 | 关键失败项 |
|---|---:|---:|---|---|
| 250ms | 95.4661 | 10/11 | FAIL | Brier Skill Score = -0.002915（要求 >0） |
| 1000ms | 94.3399 | 9/11 | FAIL | Brier Skill Score = -0.002915（要求 >0）；核心 STALE + GENERATION_MISMATCH = 15/273 = 5.4945%（要求 ≤5%）；另有 D2 项扣分不构成硬门槛失败 |

**双轨 AND 规则：任一轨不通过即整体 NO-GO。** 即使两条轨道评分均高于 85，仍因硬门槛未通过而整体 NO-GO。禁止平均双轨、选择单轨赢家、放宽阈值或将结果称作通过。

## 2. 数据锁定与确认性样本队列

### 2.1 生产身份（已验证事实）

| 字段 | 值 |
|---|---|
| run_id | `20261214-225644-48cd59c652e4` |
| binary_sha256 | `91ac0ee31a84e82354ab1a10293742977c8f8ffe33a0f7ad87f6114465782dcc` |
| strategy_version | `twap-fair-d37198606cb5` |
| config_hash | `1417bdb18b60` |
| manifest.json SHA256 | `857ae3065125ccc041a86c01f103e2ef77434dd040a360cf0aa949661c48cac1` |
| shadow_trades.jsonl SHA256（只读快照） | `ae0a29d1c6c05b7e9e9b47c659a3d314f041f8d04783babb1e6fcb97e4f23523` |
| shadow_fill_observations.jsonl SHA256（只读快照） | `deba44ef00369f97453da70caa019135c737707ce1541092801cb393466e8596` |
| shadow_state.json SHA256（易变运行态） | `0927d87795086fc6b6cdbbd92eaff3db38e14890f89c7c772080a515858ae1ba` |
| shadow_status.json SHA256（易变运行态） | `77334715e362c5c43416d5d2c87a7f112d3726e8d65b79e883740368220ba4ff` |
| 快照行数 | trades 222 行；observations 2115 行 |

生产 Shadow 快照为只读复制；manifest、trades、observations 的本地副本与远端读取时哈希一致。生产身份在评分时持续匹配冻结身份；未发生需要暂停 OOS 计数的身份变化。

### 2.2 样本选择（已验证事实）

- 历史开发数据：排序后的前 111 个历史机会，最后窗口 `btc-updown-5m-1797410400`（1797410400000 ms）；仅用于开发/诊断和作为训练起始池。
- 有效 OOS 起点之后共有 108 个已结算且双轨状态均在 `{filled, no_match, partial, stale}` 的共同有效独立机会；按 `window_start_ms` 升序锁定**前 100 个连续有效机会**。
- 确认性队列首窗口：`btc-updown-5m-1797421500`，window_start_ms `1797421500000`，2026-12-16T11:45:00Z。
- 确认性队列末窗口：`btc-updown-5m-1797513300`，window_start_ms `1797513300000`，2026-12-17T13:15:00Z。
- 第 100 个之后另有 8 个有效共同机会（`btc-updown-5m-1797514500`、`1797514800`、`1797515100`、`1797515700`、`1797516600`、`1797518400`、`1797518700`、`1797519300`），按预注册锁定前 100 的规则**明确排除在确认性队列之外**，不计入统计。
- 100 个机会全部 `settled=true`，同一 run_id；PENDING = 0；Warmup 不进入样本。
- 250ms 状态：filled 99，no_match 1。1000ms 状态：filled 91，no_match 8，stale 1。两轨共享同一 opportunity_id，**算 100 个独立机会，不重复计成 200 个**。
- Filled、NoMatch、Partial Fill、Stale 全部保留；NoMatch/Stale 的 PnL 按规则显式计 0；未剔除任何不利样本。
- 前 100 个 filled 轨道（99 + 91 = 190 条）的 T0 与四个观察偏移键齐全；缺失 observation key = 0。

## 3. 冻结算法与口径（已验证执行）

- **Raw PnL**：直接取原 Shadow 账本 `tracks[*].net_pnl_usdc`；非成交轨道记 0。
- **T0 Reconciled PnL**：按 T0 记录的真实 Ask 档位，以目标 1U 逐档计算 VWAP；使用与 Rust 一致的 Decimal 费用公式 `fee_usdc = gross * rate * p * (1-p)`、`fee_shares = gross * rate * (1-p)`、`net_shares = q6(gross - fee_shares)`；赢 `q6(net_shares - notional)`，输 `-notional`；深度不足按可见深度部分成交，无可见档位或盘口失效则 NoMatch=0。未假设任何未记录深度。
- **Observation-adjusted Stress PnL**：入场按 T0 档位 1U 与压力深度折扣 0.90 计算；赢方采用 reserve 模型减记 `max(0, 1 - R)`，亏方 `-stress_notional`；非成交 0。Reserve 模型严格按冻结层级 `L0 price×spread×age×state → L1 price×state → L2 price → L3 track-global`，分位 0.90，`n_min_bucket=10`，`shrink_k=20`，`min_global_n=20`，冷启动 0.10。
- **因果扩展训练池**：第 i 个 OOS 机会仅使用历史 111 个机会 + 之前已成熟的 OOS 机会（i-1 之前）；禁止用本机会未来观察回头训练自身 PnL。Reserve 的 Bootstrap 置信区间在同一训练池上以连续 6 机会区块重采样 2000 次（seed 20261216）重新拟合层级模型；逐行 `reserve_ci_high` 用于保守上界敏感性。`stress_ev_combined_ci_low = min(base block-6 CI low, upper-reserve sensitivity block-6 CI low)`。
- **Executable Exit Mark-to-Market**：仅作估值，使用核心观察点（+250ms/+1s/+3s）可执行 Bid 及记录到的 Bid size；为压力估值，**不是实际成交手续费，也不是实际结算 PnL**。
- **观察有效性**：核心偏移 `+250ms/+1s/+3s`，扩展 `+10s` 单独报告不同权。目标准时要求 `|actual_sample_ms - target_ms| <= 50ms`；LATE 保留真实 `actual_sample_ms` 参与实际时间 Markout，但不冒充准时观察。仅当 `target_ms >= window_end_ms` 时标记 NOT_APPLICABLE。
- **统计**：
  - 时间序列按连续独立机会编号排序。
  - Stress EV 95% CI 使用 circular moving-block Bootstrap，主块 B=6，敏感性 B=3/12，10000 次重采样（seed 20261216）。
  - HAC/Newey-West Sharpe 报告 lag 2/5/11 点估计；lag5 的主 CI 使用连续 6 机会区块 Bootstrap 10000 次；仅作风险调整表现描述，**无硬门槛**。
  - Brier Skill Score 参考概率 `q_ref=0.945946`（冻结历史 111 个机会 y_outcome 均值）；ECE 使用自适应等频 K=10 分箱并给出 block-6 Bootstrap 95% CI；ECE 仅报告，不作 0.05 单点硬否决。
  - 最差 3/6/12 机会区块损失按连续区块计算并报告 Bootstrap CI；B=6 结果不称为 CVaR95。
  - 最大回撤一律报告绝对 U 数；`5U` 不是账户净值，未用作百分比分母。
  - 概率指标使用每个独立机会的同一 `p_fair` / `y_outcome`，因此两轨 Brier/BSS/ECE 相同；两轨结果分别保留并分别判定。

## 4. 双轨最终指标（模型估计 / 计算值）

| 指标 | 250ms | 1000ms |
|---|---:|---:|
| 共同独立 OOS 机会 | 100 | 100 |
| Filled 轨道 | 99 | 91 |
| Raw PnL 合计 (U) | 25.203417 | 22.238974 |
| Raw EV (U/机会) | 0.252034 | 0.222390 |
| Raw Profit Factor | 4.150427 | 3.779872 |
| T0 Reconciled PnL 合计 (U) | 25.203417 | 22.240984 |
| T0 Reconciled EV (U/机会) | 0.252034 | 0.222410 |
| T0 Reconciled Profit Factor | 4.150427 | 3.780123 |
| Stress PnL 合计 (U) | 18.932240 | 17.185209 |
| **Stress EV (U/机会)** | **0.189322** | **0.171852** |
| Stress EV B=6 95% CI | [0.120339, 0.255524] | [0.105244, 0.235230] |
| Stress EV B=3 95% CI | [0.116417, 0.257408] | [0.100722, 0.239500] |
| Stress EV B=12 95% CI | [0.123991, 0.251377] | [0.109815, 0.229486] |
| **Stress Profit Factor** | **3.366530** | **3.148151** |
| Reserve 上界敏感性 Stress EV | 0.146362 | 0.127472 |
| Reserve 上界敏感性 B=6 95% CI | [0.078044, 0.212005] | [0.061670, 0.190322] |
| **合并 CI 下界（门槛 >0）** | **0.078044** | **0.061670** |
| HAC Sharpe lag2 / lag5 / lag11 | 0.526736 / 0.546139 / 0.572200 | 0.489709 / 0.513104 / 0.558452 |
| HAC Sharpe lag5 95% CI（描述性） | [0.312361, 0.925891] | [0.275560, 0.884095] |
| Brier Score | 0.074490 | 0.074490 |
| Brier Reference | 0.074273 | 0.074273 |
| **Brier Skill Score（门槛 >0）** | **-0.002915** | **-0.002915** |
| ECE 自适应等频 K=10 | 0.061907 | 0.061907 |
| ECE 95% CI | [0.046569, 0.124817] | [0.046569, 0.124817] |
| MDD 绝对 U（预算 ≤2.0） | 1.431841 | 1.495202 |
| 最长连续亏损 | 1 | 1 |
| 最差 3 机会区块损失 (U) | 0.648660 | 0.685310 |
| **最差 6 机会区块损失 (U)（预算 ≤2.0）** | **0.846170** | **0.809892** |
| 最差 12 机会区块损失 (U) | 0.000000 | 0.000000 |
| 最大区块利润占比（B=6） | 0.104742 | 0.113745 |
| 区块利润 HHI / 有效区块数 | 0.064458 / 15.51 | 0.065135 / 15.35 |
| 最大市场状态利润占比 | 0.551324 | 0.550610 |
| 最大 UTC 日期利润占比（描述性） | 0.568210 | 0.582677 |

Worst-block Bootstrap 95% CI（描述性）：
- 250ms：B=3 [0.508522, 0.826286]；B=6 [0.000000, 1.234331]；B=12 [0.000000, 0.415148]。
- 1000ms：B=3 [0.510643, 0.891596]；B=6 [0.000000, 1.318666]；B=12 [0.000000, 0.515458]。

## 5. 成交后观察质量（已验证事实）

### 5.1 核心观察点（+250ms / +1s / +3s）

| 指标 | 250ms | 1000ms |
|---|---:|---:|
| 计划点数 | 297 | 273 |
| Applicable 点数（NOT_APPLICABLE 排除） | 297 | 273 |
| Target Punctual Rate | 236/297 = 79.4613% | 217/273 = 79.4872% |
| Timestamped Usable Rate | 286/297 = 96.2963% | 258/273 = 94.5055% |
| **Two-Sided Book Usable Rate（门槛 ≥90%）** | **286/297 = 96.2963%** | **258/273 = 94.5055%** |
| STALE Rate | 9/297 = 3.0303% | 11/273 = 4.0293% |
| Generation Mismatch Rate | 2/297 = 0.6734% | 4/273 = 1.4652% |
| **STALE + GEN Mismatch（门槛 ≤5%）** | **11/297 = 3.7037%** | **15/273 = 5.4945%** |
| One-Sided Book Rate | 0 | 0 |
| **Unknown Missing（门槛 =0）** | **0** | **0** |
| LATE 点数（实际时间可用） | 61 | 56 |
| LATE 缺 timing 字段 | 0 | 0 |

核心硬条件判定：250ms 的 Two-Sided 96.30% 通过、STALE+GEN 3.70% 通过；1000ms 的 Two-Sided 94.51% 通过，但 STALE+GEN 5.4945% **超过 5% 门槛，失败**。

### 5.2 扩展观察（+10s，单独报告，不与核心同权）

| 指标 | 250ms | 1000ms |
|---|---:|---:|
| 计划点数 | 99 | 91 |
| Applicable 点数 | 97（NOT_APPLICABLE 2） | 89（NOT_APPLICABLE 2） |
| Target Punctual Rate | 74/97 = 76.2887% | 74/89 = 83.1461% |
| Timestamped Usable Rate | 68/97 = 70.1031% | 64/89 = 71.9101% |
| Two-Sided Book Usable Rate | 67/97 = 69.0722% | 64/89 = 71.9101% |
| STALE Rate | 8/97 = 8.2474% | 2/89 = 2.2472% |
| Generation Mismatch Rate | 21/97 = 21.6495% | 23/89 = 25.8427% |
| One-Sided Book Rate | 1/97 = 1.0309% | 0 |
| Unknown Missing | 0 | 0 |

+10s 观察明显劣化，尤其 Generation Mismatch 约 21.6%–25.8%，仅作扩展持续性诊断；未与核心同权，未删除。4 个 `MARKET_CLOSED` 点因 `target_ms >= window_end_ms` 标记 NOT_APPLICABLE。

**单边 CAPTURED 缺失记录审计（扩展 +10s）：** `btc-updown-5m-1797509400` / 250ms / offset 10000 的原始观测记录为 `observation_status=CAPTURED`、`book_quality=Full`、`generation_status=GENERATION_MATCHED`、`best_bid=0.99`、`best_bid_size=3373.5001`、`best_ask=null`、`best_ask_size=null`、`spread=null`、`one_usd_walk_levels=0`、`one_usd_depth_sufficient=false`。基于该原始观测记录标为 `ONE_SIDED_BOOK/ASK_EMPTY`；仅出现在扩展 +10s，不影响核心硬指标。未回写原始记录。

## 6. 100 分评分明细（冻结锚点）

| 维度 | 满分 | 250ms | 1000ms | 说明 |
|---|---:|---:|---:|---|
| D1 数据完整性 | 15 | 12.0000 | 12.0000 | 1.6 `trade_id` 字段缺失（0/1）；1.7 E3 覆盖率缺失（0/2）；其余满分 |
| D2 执行可信度 | 25 | 24.0000 | 23.9451 | 2.6 E3 对照缺失（0/1）；1000ms 2.2 T0 深度 VWAP 与原始 entry 匹配 90/91，扣 0.0549 |
| D3 成交后盘口质量 | 15 | 15.0000 | 14.8022 | 1000ms 3.3 STALE+GEN 率 5.4945% 导致扣 0.1978 |
| D4 校准后收益 | 30 | 29.4661 | 28.5926 | Stress EV、合并 CI 下界、Stress PF 均通过；按评分锚点计分 |
| D5 风险稳定性 | 15 | 15.0000 | 15.0000 | MDD、最差 6 块损失、HAC CI、连败、状态集中度均满足锚点 |
| **合计** | **100** | **95.4661** | **94.3399** | 分数 ≥85，但硬门槛未全部通过，因此不改变 NO-GO |

## 7. Reserve 模型不确定性（模型估计）

| 项目 | 250ms | 1000ms |
|---|---:|---:|
| Filled 轨道数 | 99 | 91 |
| 训练池规模 global_n 范围 | 109–207 | 103–191 |
| 分桶样本数 bucket_n 范围 | 10–67 | 10–63 |
| 层级分布 L0 / L1 / L2 / L3 / Prior | 68 / 30 / 1 / 0 / 0 | 64 / 26 / 1 / 0 / 0 |
| 全局回退数 / 比例 | 0 / 0.0% | 0 / 0.0% |
| 冷启动回退数 | 0 | 0 |
| Reserve 模型均值 | 0.049464 | 0.044537 |
| Reserve 模型范围 | 0.031412–0.085212 | 0.023459–0.073184 |
| Reserve CI 平均宽度 | 0.056489 | 0.064896 |
| Reserve CI 上界最大值 | 0.122177 | 0.129452 |

Reserve 不确定性已进入 Stress EV 的保守上界敏感性 CI；两条轨道的合并 CI 下界仍大于 0，说明收益门槛对当前 reserve 估计不确定性稳健，但不能弥补概率校准和观察质量硬门槛的失败。

## 8. 硬门槛逐项判定

| 硬门槛 | 要求 | 250ms | 1000ms |
|---|---|---:|---:|
| 共同独立 OOS 机会 | ≥100 | PASS (100) | PASS (100) |
| 综合评分 | ≥85 | PASS (95.4661) | PASS (94.3399) |
| Stress EV 合并 CI 下界 | >0 | PASS (0.078044) | PASS (0.061670) |
| Stress Profit Factor | ≥1.20 | PASS (3.366530) | PASS (3.148151) |
| 核心 Two-Sided Book Usable | ≥90% | PASS (96.2963%) | PASS (94.5055%) |
| 核心 STALE + GEN Mismatch | ≤5% | PASS (3.7037%) | **FAIL (5.4945%)** |
| 核心 Unknown Missing | =0 | PASS (0) | PASS (0) |
| Brier Skill Score | >0 | **FAIL (-0.002915)** | **FAIL (-0.002915)** |
| MDD 绝对 U | ≤2.0U | PASS (1.431841) | PASS (1.495202) |
| 最差 6 机会区块损失 | ≤2.0U | PASS (0.846170) | PASS (0.809892) |
| 身份、T0、成本与执行证据 | 符合预注册 | PASS | PASS |
| 市场状态利润集中度（审查项） | ≤0.60 | PASS (0.551324) | PASS (0.550610) |

**整体判定：双轨均未满足全部硬门槛 → NO-GO。**

## 9. 已验证事实 / 模型估计 / 未验证假设 / 样本不足

### 已验证事实
- 生产身份、run_id、manifest/trades/observations 哈希与锁定快照一致；确认性队列严格取有效起点之后前 100 个连续有效共同机会，额外 8 个被排除。
- 100 个机会全部已结算，250ms 状态 99 filled / 1 no_match；1000ms 状态 91 filled / 8 no_match / 1 stale；190 条 filled 轨道观察键无缺失。
- 250ms 综合分 95.4661，1000ms 综合分 94.3399；两条轨道均未通过 BSS >0 硬门槛；1000ms 核心 STALE + GEN = 5.4945% 超过 5%。
- 250ms 的 T0 检查、深度 VWAP 匹配、账本 Decimal 公式、overshoot 均 99/99；1000ms 的 T0 检查、账本公式、overshoot 均 91/91，深度 VWAP 匹配 90/91（唯一差异：`btc-updown-5m-1797455100` 原始 entry 0.58，T0 档位重算 VWAP 0.579289）。
- 核心观察 Unknown Missing 为 0；扩展 +10s 唯一 CAPTURED 缺 Ask 记录按原始观测字段记录为 ONE_SIDED_BOOK/ASK_EMPTY，不影响核心硬指标。
- 当前生产 trades 记录不含 `trade_id` 字段，也不含 E3 外部对照字段；评分中按实际缺失给 0 分，未伪造。

### 模型估计
- T0 Reconciled PnL、Stress PnL、Reserve 上界敏感性 Stress EV、Executable Exit Mark-to-Market 均为基于冻结模型的离线估值；其中 Bid 侧可执行退出价值是压力估值，不是实际发生的手续费或结算 PnL。
- Reserve 0.90 分位、层级收缩权重和深度折扣均为预注册模型参数，不是已证明的实盘成交分布；Bootstrap CI 为有限样本下的统计近似。
- 概率校准指标显示 `p_fair` 在当前 100 个 OOS 机会上相对冻结历史基准 `q_ref=0.945946` 无正 Brier 技能（BSS = -0.002915）；该结果与两轨 PnL 使用同一组市场结果和概率一致。

### 未验证假设
- 真实实盘订单的排队位置、成交概率、订单延迟、撤单与部分成交行为无法由当前 E2/Shadow 数据证明，仍为 UNVERIFIED。
- E3 独立行情外部对照在当前生产字段中不存在，无法完成外部对照验证。
- 当前结果不能外推为长期可持续盈利能力；单次 100 个 OOS 机会的确认性结果也不构成未来实盘成交保证。

### 样本不足 / 范围边界
- 本轮仅 100 个确认性 OOS 共同独立机会；额外 8 个已结算有效机会在样本冻结范围外，未纳入。
- 日级样本仅覆盖约两个 UTC 日期；Daily Sharpe/Sortino/CVaR 仅作描述性报告，不能伪造日级显著性；主要收益统计使用连续机会序列及区块 Bootstrap。
- 尚未进行任何真实订单、模拟实盘执行或 Live 开关操作；任何未来 1U × 5 试验须等待主控审阅并另行授权。

## 10. 交付文件

- `FINAL_REPORT.md`（本文件）
- `FINAL_SCORECARD.csv`
- `FINAL_RISK_METRICS.json`
- `FINAL_OOS_COHORT.csv`
- `FINAL_EXECUTION_READINESS.md`
- `SHA256SUMS`

原始数据、历史 R1/R2/R2.1 冻结报告和账本未覆盖、未修改。当前停止，等待主控审查最终 NO-GO 结论。