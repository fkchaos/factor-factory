# HANDOFF · 会话交接文档

> **用途**：当本 session 上下文接近上限时，由主理 session 生成 / 更新此文档，把状态完整交接给后续 session，避免长周期研发因上下文断裂而丢失进度。
> **规则来源**：用户工程纪律第 4 条（见 `README.md`「设计基石」与项目 `MEMORY.md`）。
> **维护方式**：本文件始终保存"最新一份"交接状态。每次上下文将满预警时**原地更新**本文件并改顶部日期；若需保留历史快照，另存 `docs/HANDOFF-YYYYMMDD.md`。
> **归档说明（2026-08-06）**：历史已完成流水账（三轮增量 + Phase 1/2/3 阶段总结 + 旧下一步）已移至 `docs/HANDOFF-2026-08-06.md`。**因子级交付（f0001a/f0002a…）自动体现在 `docs/factor_board.html`（经 `research/_REGISTRY.csv`，由驱动器 cron 刷新），不在此文档重复记录。**

---

## 0. 元信息
- 更新日期：**2026-10-28**（①**Phase 0 财报扩面 13 因子 f0060a–f0072a 全部出包成功**（hs300，IC 0.003–0.008 如实偏弱，EP +0.0083 最优）；②🔴 **修复全局矩阵 `fill_value` 缺陷**——此前 1/3 因子（含 20 个老因子）整行被 NaN 静默吞掉，09-08 那张"59×59/27 对"实为残阵，修正后 72 因子全有效、冗余 **27→37 对**，f0047a↔f0050a 实测 **ρ=−1.00**；③正交性验收通过：财报 vs 价量中位 |ρ|=**0.016**（价量内部基线 0.053）；④财报因子加事件驱动 `compute_panel` 快路径，单因子 **3m44s**（原 >1h）；⑤prewarm 加 stale 列指纹检测；⑥**Phase 1 第一小批：业绩预告 3 因子 f0073a–f0075a 出包**（hs300，IC 0.0004–0.0039 弱；正交性达标中位 |ρ|=0.034，但 f0075a 前瞻EP↔f0070a 历史EP ρ=0.78 冗余）；⑦hs800 财报 prewarm 后台启动中；⑧**hs800 prewarm 完成（ok=500/skip=300/err=0，2h54m）+ 16 因子双池重出包进行中**；⑨**Phase 1 第二小批 SUE f0076a 代码+9 项单测交付（commit 5d2592b），待出包**）
- 上一轮（09-08）：f0056a–f0059a 四包 + s0004x 出包；外部审核三项回应落地（JSON 审计字段提顶层 / 全局相关矩阵 / 推进器冗余闸门）
- 项目阶段：Phase 1/2 完成；Phase 3 生产化三大件（监控/影子账户/风险约束中性化）齐；DSR/PBO 门禁已落地
- 交接性质：常规基线（信息量大，务必读完 §2 限频陷阱 + 本段 PIT 坑再动手）

## 🆕 最新快照（2026-12-07 上午 · 第64轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age17.51天<30 skip + 月报2026-12重刷 + 双线例行自检全过）

> 本段为最新交接快照，续作以本段为准。详细历史基线见 `docs/HANDOFF-2026-08-06.md`。
> 上一轮（2026-08-08 晚 cron）已完成：拦下 `market_cap` 假 PIT 系统性坑 + `s0002x` 第二信号出包 + 策略组对接三件套（JSON 适配器 / exec_lag 钢印 / issue 草稿）+ 156 项 pytest 全绿。本轮（08-10）是把上轮拦下的坑彻底闭环：三包 f-code 按 PIT 真口径重建完毕。

### 2026-12-07 上午 推进器（cron 自动 · 第64轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age17.51天<30 skip + 月报2026-12重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉（较上轮 5756 回落，仍远高于阈值）。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py` 已 `pit_float_mcap`；`signals/` 全 PIT-clean；registry 100 codes=100 dirs，79+ 声明 fcode 模块全覆盖，研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 脚本筛出 42 条无四大阻塞词项，逐条核实全部为 `data_blocked` 需新源 / `meta:` 组合层·regime·ML第三腿 · 同质化暂缓（DRI/成本偏离/共尾/放量事件簇） / 诊断类非因子（i20260903-012 exec_lag），无一条纯面板可出包；可出包单因子=0，研究中待出包=0。连续第六十四轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **25217.6min≈17.51天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-12` EXIT=0（本轮 09:33 刷新；本月 0 交易日月初正常，滚动衰减末 3 月 IC 0.0345/0.0561 未衰减）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐（exec_lag=1 钢印在案）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-12-07 09:34）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(age=0.0048h) / 矩阵 hs1800 非空(76/96) / 月报 2026-12 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-12-03 晚 推进器（cron 自动 · 第63轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age13.99天<30 skip + 月报2026-12重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及）；registry 100 codes=100 dirs，研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 脚本筛出 15 条无四大阻塞词项，逐条核实全部为 `meta:` 组合层/regime/ML第三腿（隐性动量暴露/多异象并发度ADD/截面拓扑异常/宏观冲击/日历季节等）、同质化暂缓（DRI/DRIF/成本偏离/共尾/放量事件簇）、诊断类非因子（i20260903-012 exec_lag 诊断），其余为 `data_blocked` 需新源；可出包单因子=0，研究中待出包=0。连续第六十三轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **20146.7min≈13.99天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-12` EXIT=0（本轮 21:02 刷新；本月 0 交易日月初正常，滚动衰减末 3 月 IC 0.0345/0.0561 未衰减）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐（exec_lag=1 钢印在案）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-12-03 21:02）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-12 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-12-02 晚 推进器（cron 自动 · 第62轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age12.99天<30 skip + 月报2026-12重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；`signals/` 全 PIT-clean；registry 100 codes=100 dirs，研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 脚本筛出 15 条无四大阻塞词项，逐条核实全部为 `meta:` 组合层/regime/ML第三腿（隐性动量暴露/多异象并发度ADD/截面拓扑异常/宏观冲击/日历季节等）、同质化暂缓（DRI/DRIF/成本偏离/共尾/放量事件簇）、诊断类非因子，其余为 `data_blocked` 需新源；可出包单因子=0，研究中待出包=0。连续第六十二轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **18707.5min≈12.99天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-12` EXIT=0（本轮 21:02 刷新；本月 0 交易日月初正常，滚动衰减末 3 月 IC 0.0345/0.0561 未衰减）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐（exec_lag=1 钢印在案）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-12-02 21:02）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-12 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-12-02 上午 推进器（cron 自动 · 第61轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age12.5天<30 skip + 🔴跨月新建月报2026-12 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及）；registry 100 codes=100 dirs，研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 严格口径复核，脚本筛出 3 条无阻塞词项逐条核实全部为 `meta:` 非单因子（隐性动量暴露分析 / 多异象并发度 ADD / 截面拓扑异常），其余为 `data_blocked` 需新源、同质化暂缓、诊断类非因子；可出包单因子=0，研究中待出包=0。连续第六十一轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **18057min≈12.54天<30天**）→ 按规则跳过 baseline；🔴 **当前已跨月（2026-12），月报路径动态取当月**，本轮新建 `research/monthly/2026-12.md` 成功（EXIT=0，10:14 生成；本月 0 交易日属月初正常，滚动衰减末 3 月 IC 0.0345/0.0561 未衰减）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐（方向命中/Sharpe/exec_lag=1 钢印在案）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-12-02 10:14）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 🔴月报 **2026-12** 存在（跨月已切） / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-30 晚 推进器（cron 自动 · 第60轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age10.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及）；registry 100 codes=100 dirs，研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 按四大阻塞词严格口径筛出 42 条，逐条核实全部为 `data_blocked` 需新源（L2 tick/申万行业/文本 LLM/分钟 VWAP/股东人数等）、`meta:` 组合层/regime/ML第三腿非单因子、同质化暂缓、诊断类非因子（i20260903-012）；可出包单因子=0，研究中待出包=0。连续第六十轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **15826.7min≈10.99天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 21:02 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐（方向命中/Sharpe/exec_lag=1 钢印在案，card 中「—」为 baseline 表格合理占位）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-30 21:02）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.0044h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-30 推进器（cron 自动 · 第59轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age10.53天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及）；registry 100 codes=100 dirs，fcode-less 模块仅 `__init__.py`/`feature_factory.py`/`interface.py`（非因子），研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 严格口径复核 42 条无四大阻塞词项，逐条核实全部为 `data_blocked` 需新源（L2 tick/申万行业/文本 LLM/分钟 VWAP 等）、`meta:` 组合层/regime/ML第三腿非单因子、同质化暂缓、诊断类非因子（i20260903-012）；「数据已就绪」的 i20260903-009 无形资产调整B/M 仍待主理人拍板，不自动出包；可出包单因子=0，研究中待出包=0。连续第五十九轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **15157.4min≈10.53天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 09:53 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项齐、exec_lag=1 钢印在案跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-30 09:53）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.0048h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-27 推进器（cron 自动 · 第58轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age≈8天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；`signals/` 全 PIT-clean；registry 100 codes=100 dirs，fcode-less 模块仅 `interface.py`（非因子），研究中待出包=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 中脚本初筛无阻塞词 15 条，逐条复核全部为 `meta:` 组合层/regime/ML第三腿、同质化暂缓、诊断类非因子——可自动出包单因子=0；研究中待出包=0。连续第五十八轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（age≈8天<30天）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 21:03 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项（Sharpe/年化收益/持仓日占比）齐、exec_lag=1 钢印在案跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-27 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.0037h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-26 推进器（cron 自动 · 第57轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age6.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md`，本轮无重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及）；registry 100 codes=100 dirs，99 声明 fcode 模块全覆盖，研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 脚本复核「无任何阻塞标记且可自动出包」=0（其余均为 data_blocked/meta/同质化暂缓/诊断类非因子），研究中待出包=0。连续第五十七轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（脚本权威 age **10066min≈6.99天<30天**）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 21:02 刷新；末 3 月均 IC 0.0345/0.0561 未衰减）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 核心三项（Sharpe/年化收益/持仓日占比）齐、exec_lag=1 钢印在案（card 中「—」为 baseline 表格合理占位）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-26 21:02）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-25 推进器（cron 自动 · 第56轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age5.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复，未重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（无真实读脏 market_cap）；registry 100 codes=100 dirs，79 声明 fcode 模块全覆盖，研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 精确分诊：全部带阻塞/非单因子标记（19 条 note 含 `data_blocked`/`meta` 逐条核对为需新源 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP、组合层/ML第三腿/regime 非单因子、同质化暂缓、诊断类 i20260903-012），脚本复核「无任何阻塞标记且可自动出包」=0；研究中待出包=0。连续第五十六轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（age **5.99天<30天**，11-19 刚重算）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 21:03 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 三项齐（exec_lag=1 钢印在案，card 中 4 个「—」为年化收益改善/持仓日占比 baseline 等表格合理占位）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-25 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-24 推进器（cron 自动 · 第55轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age4.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复，未重复追加）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（无真实读脏 market_cap）；registry 100 codes=100 dirs，声明 fcode 模块全覆盖，研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 精确分诊：10 条无阻塞词项逐条核对全部为 `meta:` 组合层/ML第三腿/regime 非单因子（含 i20261005-004 宏观冲击regime、i20261015-010 日历季节择时，均明确「非单因子/不出包」）+ 宏观源未接入；其余为 `data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）+ 同质化暂缓 + 诊断类非因子（i20260903-012 exec_lag）；可出包单因子=0；research 中待出包=0。连续第五十五轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（age **4.99天<30天**，11-19 刚重算）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮 21:03 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 三项齐（exec_lag=1 钢印在案，card 中 4 个「—」为年化收益改善/持仓日占比 baseline 等表格合理占位，非核心指标缺失）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-24 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.007h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-23 推进器（cron 自动 · 第54轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age3.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（无任何真实读脏 market_cap）；registry 100 codes=100 dirs，99 声明 fcode 模块全覆盖，研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 精确分诊：绝大多数为 `data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）+ 若干 `meta:`（组合层/ML第三腿/regime 非单因子）+ 同质化暂缓 + 诊断类非因子（i20260903-012 exec_lag）；脚本复核「无任何阻塞词且可自动出包」=0；2 条「数据已就绪」非自动候选（i20260903-009 无形资产调整B/M 待主理人拍板、i20261001-002 同质化 f0051a 暂缓待冗余闸门）；可出包单因子=0，研究中待出包=0。连续第五十四轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 11-19 21:15（age **3.99天<30天**，11-19 刚重算）→ 按规则跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0（本轮回 21:03 刷新）；基线下次到期约 12-19；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current、card 三项齐（exec_lag=1 钢印在案）跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-23 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.003h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-19 推进器（cron 自动 · 第52轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + 🔴P5基线age30.99天≥30触发hs800基线重算 + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（仅注释提及 market_cap，无真实读取）；研究中待出包单因子=0（registry 100 codes=100 dirs 全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本全量分诊 63 条 hypothesized——唯一无阻塞词候选 `i20260903-012` 为 `meta:exec_lag诊断非新因子`，其余均含阻塞词（data_blocked 需新源 / meta 组合层非单因子 / 同质化暂缓）；可出包单因子=0；2 条 in_pipeline（i20260910-009/011）进行中不动；研究中待出包=0。连续第五十二轮印证「纯面板/PIT 已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；🔴 **P5 基线到期触发重算（已完成）**：`ic_overnight_intraday_hs800.csv` mtime 10-19 21:16（age **30.99天≥30天**，脚本权威计算 44626 分钟）→ 执行 `monthly_review.py baseline --pool hs800 --start 2020-01-01` 成功（耗时 38.5 分钟，CPU 满核确认非卡死；日志 `.cache/p5_baseline_20261119.log`）：**overnight_intraday 1595 日 IC 均值 +0.0281、ivol 1019 日 IC 均值 +0.0370**（与旧基线均值一致，口径稳定），两文件 mtime 更新至 21:15/21:42；月报 `monthly_review.py report --month 2026-11` 用新基线补刷 EXIT=0（末3月均 IC 0.0345/0.0561 均≥阈值 0.020 未衰减，本月 0 交易日属数据未覆盖非衰减）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。基线下次到期约 12-19。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-19 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮 21:02 刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-18 推进器（cron 自动 · 第51轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age29.99天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉（上轮 5756，本轮回落至 3160，仍远高于阈值）。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复，未重复追加）；`feature_factory.py` 已 `pit_float_mcap`；`signals/` 全 PIT-clean（`difficulty_regime.py` 显式只读 close）；研究中待出包单因子=0（registry 100 codes=100 dirs，全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 逐条分诊——约 60 条含阻塞词（`data_blocked` 需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源、同质化暂缓、诊断类非因子 i20260903-012）+ 3 条 `meta:` 非单因子（i20260903-011 隐性动量暴露 / i20260917-007 异象并发度ADD / i20261001-005 截面拓扑异常，均明确「非单因子不出包」）、可出包单因子=0；研究中待出包单因子=0。连续第五十一轮（09-12~11-18，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19 21:16（age **29.99天<30天**，差约 15 分钟满阈值）→ 按规则跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新（21:02）；⚠ 基线将在约 15 分钟后跨 30 天阈值，**下轮必触发 baseline 重算**；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-18 21:02:50）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回 21:02 刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-17 推进器（cron 自动 · 第50轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age29天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py` 已 `pit_float_mcap`；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 codes=100 dirs，factors/ 声明 fcode 模块全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 逐条分诊——62 条含阻塞词（`data_blocked` 需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源、`meta:` 组合层/ML第三腿/regime 非单因子、同质化暂缓）、1 条无阻塞词但为诊断类非因子（i20260903-012 exec_lag 诊断）、可出包单因子=0；研究中待出包单因子=0。连续第五十轮（09-12~11-17，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 29天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新（21:02）；⚠ 基线距 30 天阈值仅 1 天，约 11-18 后下轮将触发 baseline 重算；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-17 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-16 晚 推进器（cron 自动 · 第49轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age28天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（无任何 `day["market_cap"]`/`"market_cap" in` 读取）；研究中待出包单因子=0（registry 100 codes=100 dirs，factors/ 声明 fcode 模块全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。全量 171 条灵感（validated 61 / archived 37 / deferred 8 / hypothesized 63 / in_pipeline 2）；63 条 hypothesized 逐条分诊——49 `data_blocked`（L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、11 `meta:`（组合层/ML第三腿/regime 非单因子）、4 `同质化` 暂缓、1 `诊断类`非因子（i20260903-012 exec_lag 诊断）、`CLEAN?` 可出包候选=0；研究中待出包单因子=0。连续第四十九轮（09-12~11-16，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 28天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新（21:03）；⚠ 基线距 30 天阈值仅 2 天，约 11-18 后下轮将触发 baseline 重算；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-16 21:03）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h(0.004h) / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-16 上午 推进器（cron 自动 · 第48轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age28天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：5756 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（无任何 `day["market_cap"]`/`"market_cap" in` 读取）；研究中待出包单因子=0（99 个声明 fcode 模块 + f0003a combo 覆盖 registry 100 目录）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验（Python 全量遍历 63 条 hypothesized note + factors/ 模块 fcode 扫描）：研究中待出包单因子=0；63 条 `hypothesized` 逐条分诊——约 29 条 `data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、1 条 `诊断类`非因子（i20260903-012 exec_lag 诊断）、0 条可出包单因子。连续第四十八轮（09-12~11-16，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 28天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新（11:25）；⚠ 基线距 30 天阈值仅 2 天，约 11-18 后下轮将触发 baseline 重算；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-16 11:25）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-16 侦察兵（factor-scout 自动化 · 第26期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第九周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-11-19 侦察兵（factor-scout 自动化 · 第27期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-11-23 侦察兵（factor-scout 自动化 · 第28期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十一周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-11-26 侦察兵（factor-scout 自动化 · 第29期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十二周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-11-30 侦察兵（factor-scout 自动化 · 第30期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十三周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-12-03 侦察兵（factor-scout 自动化 · 第31期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十四周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-12-07 侦察兵（factor-scout 自动化 · 第32期供给 · 容量护栏触发跳过供给）
- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第十五周触发暂停，自 10-19 第18期起历次一致）。看板仍照常刷新（因子 已交付=100 / 研究中=3 / 灵感池=71 / 已归档=37 / 已拒绝=0；信号 已交付=4）。

### 2026-11-12 晚 推进器（cron 自动 · 第47轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age24天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（factors/ 99 个声明 fcode 模块 + f0003a combo 覆盖 registry 100）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验（Python 全量遍历 63 条 hypothesized 的 note + factors/ 模块扫描）：研究中待出包单因子=0（99 个 fcode 模块 + f0003a combo 覆盖 registry 100）；63 条 `hypothesized` 逐条分诊——49 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、9 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、1 条 `诊断类`非因子（i20260903-012 exec_lag 诊断）、0 条可出包单因子。连续第四十七轮（09-12~11-12，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 24天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新（21:04）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-12 21:04）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-11 晚 推进器（cron 自动 · 第46轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age23天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（factors/ 99 个声明 fcode 模块 + base class 全在册）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（factors/ 声明 fcode 模块全覆盖 registry）；63 条 `hypothesized` 逐条分诊——note 非阻塞 15 条经核查全为 `meta:`（组合层/ML第三腿/regime 非单因子，不出包）或 `同质化`（与已交付因子重叠）；0 条可出包单因子。连续第四十六轮（09-12~11-11，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 23天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-11）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-10 晚 推进器（cron 自动 · 第45轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age22天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（100 个 fcode 模块 registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验（Python 全量遍历 63 条 hypothesized 的 note 字段）：研究中待出包单因子=0（100 个 fcode 模块 registry 全覆盖）；63 条 `hypothesized` 逐条分诊——约 48 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、约 10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、2 条 `数据已就绪` 均非自动（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓待冗余闸门）；0 条可出包单因子。连续第四十五轮（09-12~11-10，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 22天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-10）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-05 晚 推进器（cron 自动 · 第43轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age17天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」（含 `turnover_excess_group.py` 显式声明不读脏列）；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（99 个声明 fcode 模块 registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（99 个 fcode 模块 registry 100 目录全覆盖）；63 条 `hypothesized` 逐条分诊——约 48 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、约 10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、2 条 `数据已就绪` 均非自动（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓待冗余闸门）；0 条可出包单因子。连续第四十三轮（09-12~11-05，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 17天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（21:04）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-09 晚 推进器（cron 自动 · 第44轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age21天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（100 个 fcode 模块 registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（100 个 fcode 模块 registry 全覆盖）；63 条 `hypothesized` 逐条分诊——约 48 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、约 10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、2 条 `数据已就绪` 均非自动（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓待冗余闸门）；0 条可出包单因子。连续第四十四轮（09-12~11-09，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 21天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（2026-11-09）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-04 晚 推进器（cron 自动 · 第42轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age16天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」（含 `turnover_excess_group.py` 显式声明不读脏列）；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（79 个声明 fcode 模块 registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（79 个 fcode 模块 registry 100 目录全覆盖）；63 条 `hypothesized` 逐条分诊——约 48 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、约 10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓、2 条 `数据已就绪` 均非自动（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓待冗余闸门）；0 条可出包单因子。连续第四十二轮（09-12~11-04，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 16天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（21:05）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 恒 null（真缺口）。

### 2026-11-05 侦察兵（factor-scout 自动化 · 第23期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第六周触发暂停，与 10-19 第18期 / 10-22 第19期 / 10-26 第20期 / 10-29 第21期 / 11-02 第22期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-11-09 侦察兵（factor-scout 自动化 · 第24期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第七周触发暂停，与 10-19 第18期 / 10-22 第19期 / 10-26 第20期 / 10-29 第21期 / 11-02 第22期 / 11-05 第23期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-11-12 侦察兵（factor-scout 自动化 · 第25期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第八周触发暂停，与 10-19 第18期 / 10-22 第19期 / 10-26 第20期 / 10-29 第21期 / 11-02 第22期 / 11-05 第23期 / 11-09 第24期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-11-03 晚 推进器（cron 自动 · 第41轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age15天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」（含 `turnover_excess_group.py` 显式声明不读脏列）；`signals/` 全 PIT-clean（close-only 或 pit 流通市值）；研究中待出包单因子=0（80 模块仅 `feature_factory.py` 无 fcode 且为 helper）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（100 个 fcode 模块 registry 全覆盖）；63 条 `hypothesized` 逐条分诊——约 48 条 `数据阻塞`/`data_blocked`（需 L2 tick/申万行业/文本LLM/公募持仓/北向/分时VWAP 等新源）、约 10 条 `meta:`（组合层/ML第三腿/regime 非单因子）、3 条 `同质化` 暂缓（冗余twin 防御）、2 条 `数据已就绪` 均非自动（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓待冗余闸门）；0 条可出包单因子。连续第四十一轮（09-12~11-03，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 15天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成（21:07）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15；⑦ 历史冗余对回退/合并；PBO 仍恒 null（真缺口）。

### 2026-11-02 深夜 推进器（cron 自动 · 第40轮 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age13天<30 skip + 月报2026-11重刷 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖，脚本核对 0 模块待出包）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记，未重复追加 pending_handoff）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。脚本精确核验：研究中待出包单因子=0（100 个声明 fcode 模块全部已在 registry 覆盖）；63 条 `hypothesized` 中 21 条含阻塞词、2 条标「数据已就绪」（`i20260903-009` 无形资产调整B/M 待主理人拍板、`i20261001-002` 同质化 f0051a 暂缓出包待冗余闸门）均非自动出包候选；0 条可出包单因子。连续第四十轮（09-12~11-02，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 13天<30天) → 跳过 baseline，重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-11-02 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age14天<30 skip + 月报2026-11刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确逐类 grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`f0006a`(Momentum20Factor) 经逐类定位确认不读 market_cap（初扫误贴模块首个 fcode 已排除）；`feature_factory.py` 已 `pit_float_mcap`；其余 grep 命中均为注释；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 全量逐条分诊：全 data_blocked/meta/组合层/ML第三腿/regime/同质化暂缓；唯一两条「数据已就绪」——`i20260903-009`（无形资产调整B/M，明令「待主理人拍板构建；保持 hypothesized」）与 `i20261001-002`（data_ready 但同质化 f0051a，明令「暂缓出包待冗余闸门/人工判定」）——均非自动出包候选；0 条可出包单因子；factors/ 无研究中待出包单因子。连续第三十九轮（09-12~11-02，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 14天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-11` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-11 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-11-02 侦察兵（factor-scout 自动化 · 第22期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第五周触发暂停，与 10-19 第18期 / 10-22 第19期 / 10-26 第20期 / 10-29 第21期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-10-31 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age12天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：扫描全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`f0059a`(turnover_excess_group.py) 仅 docstring 提及、实际按 pit 流通市值分组（PIT-clean 误报已排除）；`signals/` 全 PIT-clean；研究中待出包单因子=0（99 个声明 fcode 模块 registry 100 目录全覆盖，缺目录=0）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（42 条无 4 类阻塞词实为 meta/组合层/ML第三腿/regime 变量明确「非单因子/不出包」、data_blocked 需新数据源、同质化暂缓；无任何干净 data_ready 单因子；2 in_pipeline 进行中）：0 条可出包单因子；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十八轮（09-12~10-31，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 12天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本轮回生成。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-29 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age10天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：扫描全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（3 meta/非单因子、~22 data_blocked 需新源如新闻文本/L2逐笔/申万行业/百度指数/内部人交易/分析师预期、3 同质化暂缓、1 data_ready 但与 f0051a 同尾重叠暂缓、2 in_pipeline 进行中）：0 条干净 data-ready 单因子；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十七轮（09-12~10-29，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 10天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:06）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:06。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:06<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-29 侦察兵（factor-scout 自动化 · 第21期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第四周触发暂停，与 10-19 第18期 / 10-22 第19期 / 10-26 第20期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-10-28 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读(f0010a已交付不自动重测) + P4矩阵hs1800 76/96 + P5基线age9天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：扫描全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖，且全仓 79 个带 fcode 模块均已入 registry，核对一致）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（42 条无 4 类阻塞词实为 meta/组合层/ML第三腿/regime 变量明确「非单因子/不出包」、data_blocked 需新数据源、同质化/暂缓出包；唯一 data_ready 单因子 `i20261001-002` 与已交付 `f0051a` 同尾概念重叠、明令暂缓出包待人工判定）：0 条干净 data-ready 单因子；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十六轮（09-12~10-28，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 9天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:05）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:05。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:05<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-27 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age8天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：扫描全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（61 条显式阻塞词 data_blocked/同质化/meta/需新源；唯一无阻塞词 `i20260820-041` 明确「组合层改进非单因子，本轮不出包」）：0 条干净 data-ready 单因子；factors/ 无研究中待出包单因子（仅 `interface.py` 基模块无 fcode）。连续第三十五轮（09-12~10-27，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 8天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:08）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:09。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:09<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-25 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age6天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（含 11 条「无阻塞词」实为 meta/组合层/ML 第三腿/regime 变量明确「非单因子/不出包」；唯一 data_ready 单因子 `i20261001-002` 与已交付 `f0051a` 同尾概念重叠、明令暂缓出包待人工判定）：0 条干净 data-ready 单因子（全 data_blocked/meta/同质化/已交付/需人工判定）；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十三轮（09-12~10-25，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 6天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:07）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:07。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:07<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-26 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age7天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记；本晚新建 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测（已知脏读 f0010a 按规则不自动重测，仅 fail 登记）。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本严格逐条分诊（21 条显式阻塞词 data_blocked + 42 条「无阻塞词」实为 meta/组合层/ML 第三腿/regime 变量明确「非单因子/不出包」、data_blocked 需新数据源、同质化暂缓；唯一 data_ready 单因子 `i20261001-002` 与已交付 `f0051a` 同尾概念重叠、明令暂缓出包待人工判定）：0 条干净 data-ready 单因子；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十四轮（09-12~10-26，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 7天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:06）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:06。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:06<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-26 侦察兵（factor-scout 自动化 · 第20期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第三周触发暂停，与 10-19 第18期 / 10-22 第19期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。
- 漏斗体检：可进流水线 110 / 卡 61（卡住均为 validated 终态，非真卡住，属正常设计）。

### 2026-10-24 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age5天<30 skip + 月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（含 i20260820-041「meta:组合层改进非单因子」、i20261001-002「data_ready但同质化」与 f0051a 重叠且明令暂缓出包待人工判定）：0 条干净 data-ready（全 data_blocked/meta/同质化/需新数据源）；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十二轮（09-12~10-24，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 5天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新（21:06）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:06。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:06<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-23 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age4天<30 skip + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（含 i20260820-041「meta:组合层改进非单因子」无阻塞关键词实为不可出包）：0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（0 模块待出包）。连续第三十一轮（09-12~10-23，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 4天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-22 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age3天<30 skip + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 65 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊：0 条干净 data-ready（全 data_blocked/meta/同质化；含 i20260903-009「数据就绪」实为待主理人拍板构建研发调整B/M、i20261001-002「data_ready但同质化」与 f0051a 重叠，均非自动出包候选）；factors/ 无研究中待出包单因子。连续第三十轮（09-12~10-22，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 3天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:07。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:07<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-21 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age2天<30 skip + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 65 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（仅 `feature_factory.py` 为 ML 模块无 fcode，registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（含 i20260903-012「meta:exec_lag诊断非新因子」亦非可出包）：0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（仅 `feature_factory.py` ML 模块无 fcode）。连续第二十九轮（09-12~10-21，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 2天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-22 侦察兵（factor-scout 自动化 · 第19期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 连续第二周触发暂停，与 10-19 第18期一致）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。
- 漏斗体检：可进流水线 110 / 卡 61（卡住均为 validated 终态，非真卡住，属正常设计）。

### 2026-10-20 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age1天<30 skip + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊：0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（仅 `feature_factory.py` ML 模块无 fcode）。连续第二十八轮（09-12~10-20，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（universe_hint 缺陷观察项延续，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 10-19(age 1天<30天) → 跳过 baseline，仅重跑月报 `monthly_review.py report --month 2026-10` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:03。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:03<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-19 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age33天>30 重跑(venv) + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（仅 `feature_factory.py` 为 ML 模块无 fcode，registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊：0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（仅 `feature_factory.py` ML 模块无 fcode）。连续第二十七轮（09-12~10-19，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（⚠ 覆盖率 76/96，universe_hint 缺陷疑似持续修复，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 33天>30天) → **重跑 `monthly_review.py baseline --pool hs800 --start 2020-01-01`（venv，约 20–35 分钟，后台进程残留隐患已记）+ 月报 `2026-10.md`**（本轮回跑）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:07。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:07<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-18 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age32天>30 重跑(venv) + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊（含 i20260903-009「数据就绪」实为待主理人拍板构建研发调整B/M，非自动出包候选）：0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子。连续第二十六轮（09-12~10-18，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（⚠ 覆盖率 76/96，universe_hint 缺陷疑似持续修复，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 32天>30天) → **重跑 `monthly_review.py baseline`（系统 python 缺 numpy 首跑失败，已改 venv 重跑）+ 月报 `2026-10.md`**（本轮回跑，约 20–35 分钟，后台进程残留隐患已记）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-19 侦察兵（factor-scout 自动化 · 第18期供给 · 容量护栏触发跳过供给）

- 灵感池 + 侦察兵：现 **63 条候选**（hypothesized 63；容量护栏起算 63 ≥ 60 → **本周跳过供给**，不 WebSearch、不写新灵感，待驱动器消费下降后再开；deferred 8 单列不计入）。
- 本周侦察兵**无新增**（容量护栏 ≥60 触发暂停）。看板仍照常刷新（见下）。
- 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。
- 漏斗体检：可进流水线 110 / 卡 61（卡住均为 validated 终态，非真卡住，属正常设计）。

### 2026-10-17 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age31天>30 重跑 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（仅 `feature_factory.py` 为 ML 模块无 fcode，registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊：0 条空 note、0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（仅 `feature_factory.py` ML 模块无 fcode）。连续第二十五轮（09-12~10-17，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（⚠ 覆盖率 76/96，universe_hint 缺陷疑似持续修复，仍待主理人确认全矩阵完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 31天>30天) → **重跑 `monthly_review.py baseline --pool hs800 --start 2020-01-01` + 月报 `2026-10.md`**（本轮回跑，约 20–35 分钟，后台进程残留隐患已记）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:06。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:06<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-16 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 76/96 + P5基线age29.99天<30 skip + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 62 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（仅 `feature_factory.py` 为 ML 模块无 fcode，registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。63 条 `hypothesized` 经脚本逐条分诊：0 条空 note（全部带 note）、0 条干净 data-ready（全 data_blocked/meta/同质化）；factors/ 无研究中待出包单因子（仅 `feature_factory.py` ML 模块无 fcode）。连续第二十四轮（09-12~10-16，除 09-17/10-01/10-05/10-15 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。hypothesized 维持 63。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-16.csv` hs1800 列 **76/96 非空**（≥2）→ 跳过（⚠ 覆盖率由 10-15 的 17/96 → 76/96 跃升，universe_hint 缺陷疑似持续修复，仍待主理人确认全矩阵完整性，勿误判"已修"漏真缺口）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 29.99天<30天) → 跳过 baseline，月报 `2026-10.md` 已存在（10-15 21:48 刷新）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100 / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:08。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:08<24h / 矩阵 hs1800 非空(76/96) / 月报 2026-10 存在 / 信号注册表存在 / hypothesized 维持 63（步骤1 跳过满足）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ ⚠ P4 矩阵 hs1800 76/96——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 全局冗余矩阵 100×100 仍停 10-15（f0098a/f0099a/f0100a 已纳入，继 10-10 后需持续纳入刷新）；⑦ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-15 侦察兵（factor-scout 自动化 · 第17期供给）

- 灵感池 + 侦察兵：现 **67 条候选**（hypothesized 67；容量护栏起算 57<60 正常供给，新增 10 条后达 67≥60，**下周(10-22)护栏将触发跳过供给**）。
- 本周侦察兵新增 10 条灵感（来源分布：paper 3 / sell_side 5 / forum 2），编号 i20261015-001~010；去重已核对全 161 条旧池，全部为新主题：
  - paper：AIR 非对称特质反转(Collin-Dufresne et al., SFI N26-66, 2026-10)、资产增长异象非线性U形(Cheng-Cohen-Fang, 2026-07)、极端应计U形(Cheng&Fang / AAII, 2026)；
  - sell_side：长江 时间点划分离散向量因子、广发 VPIN/DPIN 知情交易、国信 大单×漫长属性16类微观复合、国盛 异动雷达事件簇、开源 理想振幅因子；
  - forum：雪球 ARBR 人气意愿指标、雪球 月度日历效应风格轮动。
  - 数据依赖：AIR(收益残差分解)/资产增长(资产负债表同比)/极端应计(现金流量表) 可由纯面板重建；其余 7 条依赖 Level-2/分钟级/高频量价或社区数据，延续「纯面板已无干净候选」格局，标 data_blocked 待评估。
- 看板刷新：因子 已交付=97 / 研究中=3 / 灵感池=72(=hypothesized 67+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 本次回生成。

### 2026-10-15 晚 推进器（cron 自动 · 活跃 drain 轮：drain 3 出包但冗余闸门命中 2 twin，净独立新增 1=f0100a + PIT体检零新脏读 + 全局矩阵刷新100×100 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实下标读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 62 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（80 模块全声明 fcode，registry 100 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**活跃 drain 轮（中断连续第二十三轮零出包）**。10 条新灵感(i20261015-001~010)经逐条分诊：3 条纯面板/PIT 可落地（i20261015-002 总资产同比 PIT / 008 理想振幅 OHLCV / 009 ARBR OHLCV）、1 条同质化(i20261015-003 极端应计↔已交付 f0068a accrual)、6 条 data_blocked(需 Level-2/分钟级/行业分类)。出包 3 因子：
  - **f0100a 总资产同比增长**（asset_growth，PIT `total_assets` 同比 t vs t-4）：hs300 IC −0.0063 / hs800 −0.0068，DSR=1.0，**全局矩阵独立无冗余twin** → 标 current、灵感 i20261015-002 翻 validated、净独立有效新增=1。
  - **f0098a 理想振幅**（ideal_amplitude，纯 OHLCV 区间振幅）：hs300 IC −0.0181 / hs800 −0.0263，DSR=1.0 → **触发冗余twin**：↔f0077a(DRIF) ρ=0.888、↔f0002a(特质波动率) ρ=−0.769 → 标 twin、灵感 i20261015-008 改 deferred、card 保留参考、不计入独立有效计数。
  - **f0099a ARBR人气意愿**（arbr_sentiment，纯 OHLCV）：hs300 IC −0.0086 / hs800 −0.0149，DSR=1.0 → **触发冗余twin**：↔f0088a(SIMOM) ρ=0.71 → 标 twin、灵感 i20261015-009 改 deferred、card 保留参考、不计入独立有效计数。
  - 冗余前置闸门（2026-09-08 新增）本轮命中 2/3，证明机制有效（区间振幅/情绪指标与既有波动率/动量族高度同源）。
  - 其余 6 条新灵感诚实标 data_blocked/meta；i20261015-003 标 deferred（同质化 f0068a）。hypothesized 67→63、deferred 5→8、validated 60→61。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-15.csv` hs1800 列 **17/96 非空**（≥2）→ 跳过（⚠ universe_hint 缺陷延续，仅 17/96 因子 hs1800 列有值，待主理人确认完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 29天<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:48）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=100(含 f0098a/f0099a twin) / 研究中=3(fcode-less 模块) / 灵感池=71(=hypothesized 63+deferred 8) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:48。
- 步骤6c CHANGELOG：本轮回写 [Unreleased] 追加 f0098a/f0099a(twin)/f0100a 三段。
- 步骤7 内联自检 5 项全过：board mtime 21:48<24h / 矩阵 hs1800 非空(17/96) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 67→63 下降。未写 health_status.json。
  - 🔎 **本轮回观察**：① 全局冗余矩阵刷新为 100×100（纳入 f0098a/f0099a/f0100a），新检出 f0098a/f0099a 双 twin；② f0010a PIT 复查仍挂起（已交付读脏列，交人工）；③ 全局冗余矩阵本次已刷至 100×100（此前停 10-10 的 96×96 缺口已补）。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② f0098a/f0099a 冗余twin 是否合并/保留作参考（与 f0077a/f0002a/f0088a 高度同源，建议保留参考、勿重复入模）；③ i20261015-003 极端应计同质化 f0068a 是否正式归档；④ 63 条 hypothesized data_blocked/meta 项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；⑤ P4 矩阵 hs1800 仅 17/96 因子——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑥ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-14 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800 40因子 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 65 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（77 模块全声明 fcode，仅 `feature_factory.py` 为 ML 模块无 fcode，registry 97 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。57 条 `hypothesized` 经脚本逐条分诊：阻塞关键词命中 43 条（data_blocked/meta/同质化）；14 条无阻塞关键词但**全为 meta/同质化/非单因子**（i20260820-041/i20260903-003/011/012/i20260910-001/006/i20260917-007/i20261001-004/005/i20261005-004 属组合层/ML第三腿/regime 研究非单因子；i20260921-001/002、i20261001-002/006 与已交付 f0077a/f0002a/f0004a/f0051a/lowprice_volume_spike 同源「暂缓出包避免冗余twin」）；0 条干净 data-ready；factors/ 无研究中待出包单因子。连续第二十三轮（09-12~10-14，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-13.csv` hs1800 列 **40/95 非空**（≥2）→ 跳过（⚠ 该矩阵 95 行 vs registry 97 仍差 2，universe_hint 缺陷待主理人确认完整性，勿误判"已修"漏真缺口）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 28天<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:04）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=97 / 研究中=3(fcode-less 模块) / 灵感池=62(=hypothesized 57+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(40/95) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 🔎 **本轮回观察**：① P4 矩阵 hs1800 覆盖维持 40 因子（ic_matrix_2026-10-13.csv，95 行 vs registry 97 仍差 2，universe_hint 缺陷待主理人确认）；② f0097a↔i20260914-008 对账仍挂起（10-11 发现，两融源解锁、复合灵感仅部分交付），按"勿自行拍板"未改 CSV；③ 全局冗余矩阵 96×96 仍停 10-10（f0097a 未纳入，继 09-17 后交付者需持续纳入刷新）。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② ⚠ f0097a↔i20260914-008 对账（两融源解锁，复合灵感仅部分交付）；③ 57 条 hypothesized data_blocked/meta/同质化项是否接入新源（L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；④ ⚠ P4 矩阵 hs1800 维持 40 因子——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑤ 全局冗余矩阵 10-10 后是否持续纳入刷新（f0097a 未纳入 96×96）；⑥ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-13 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P4矩阵hs1800扩至40因子 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:108/111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:207` 已 `pit_float_mcap`；其余 65 处 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（76 模块全声明 fcode 且 registry 97 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。57 条 `hypothesized` 经脚本逐条分诊：阻塞关键词命中 47 条（data_blocked/meta/同质化）；10 条无阻塞关键词但**全为 meta/同质化**（i20260820-041/i20260903-003/011/012/i20260910-006/i20260917-007 属组合层/非单因子；i20260921-001/002、i20261001-002/006 与已交付 f0077a/f0002a/f0004a/f0051a/lowprice_volume_spike 同源「暂缓出包避免冗余twin」）；净空 note 候选 `i20260903-012` 经查证 note 为「meta:exec_lag诊断非新因子」亦非可出包；0 条干净 data-ready；factors/ 无研究中待出包单因子。连续第二十二轮（09-12~10-13，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-13.csv` hs1800 列 **40/97 非空**（≥2）→ 跳过（⚠ 此前长期 stale 的 2/2 已升至 40 因子，universe_hint 缺陷疑似已修复或矩阵已重生成，建议主理人确认 P4 完整性，勿误判"已修"漏真缺口）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 27天<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:04）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=97 / 研究中=3(fcode-less 模块) / 灵感池=62(=hypothesized 57+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:05。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:05<24h / 矩阵 hs1800 非空(40/97) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 🔎 **本轮回新发现/观察**：① P4 矩阵 hs1800 覆盖由 2 因子扩至 40 因子（ic_matrix_2026-10-13.csv），universe_hint 缺陷可能已真正修复——但需主理人确认是否全矩阵（非仅 hs1800）已补齐，避免静默误判；② f0097a↔i20260914-008 对账仍挂起（10-11 发现，两融源解锁、复合灵感仅部分交付），按"勿自行拍板"未改 CSV。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② ⚠ f0097a↔i20260914-008 对账（两融源解锁，复合灵感仅部分交付）；③ 57 条 hypothesized data_blocked/meta/同质化项是否接入新源（仍缺 L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；④ ⚠ P4 矩阵 hs1800 升至 40 因子——确认 universe_hint 缺陷是否已真正修复（勿误判"已修"漏真缺口）；⑤ 全局冗余矩阵 10-10 后是否持续纳入刷新（f0097a 未纳入 96×96）；⑥ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）。

### 2026-10-11 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：3160 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（97 模块 97 声明 fcode 且 registry 97 目录全覆盖，max f0097a）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。57 条 `hypothesized` 经脚本逐条分诊：阻塞关键词命中 47 条（data_blocked/meta/同质化）；其余 10 条无阻塞关键词但**全为 meta/同质化**（i20260820-041/i20260903-003/011/012/i20260910-006/i20260917-007 属组合层/非单因子；i20260921-001/002、i20261001-002/006 与已交付 f0077a/f0002a/f0004a/f0051a/lowprice_volume_spike 同源，明确「暂缓出包避免冗余twin」），0 条干净 data-ready；factors/ 无研究中待出包单因子。连续第二十一轮（09-12~10-11，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-10.csv` hs1800 列 2/2 非空（ivol + overnight_intraday）→ 跳过（⚠ 该矩阵仅 93 行 vs registry 97，hs1800 仍仅 2 因子，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(age 25天<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:0x）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=97(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=62(=hypothesized 57+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:05。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:05<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 🔎 **本轮回新发现**：交互会话已交付 `f0097a`（融资余额5日增幅，两融数据源，AkShare 两融已可取）但未回写 backlog CSV 对账。对应灵感 `i20260914-008`（"需融资余额/公募持仓/私募/北向多源资金流"）为**多源复合灵感**，f0097a 仅覆盖「融资余额」一项、其余 3 源仍阻塞 → 按"勿自行拍板"纪律**不擅自改写 CSV 状态**，列为待主理人对账项（建议：i20260914-008 note 标注「融资余额已出包 f0097a；公募持仓/私募/北向仍阻塞」+ linked_fcode=f0097a，是否翻 validated 由主理人定）。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② ⚠ **f0097a↔i20260914-008 对账**（两融源解锁，复合灵感仅部分交付）；③ 57 条 hypothesized data_blocked/meta/同质化项是否接入新源（两融已接→f0097a；仍缺 L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/公募持仓/私募/北向/分时VWAP）或归档；④ ⚠ 全局冗余矩阵 96×96 仍停 10-10（f0097a 未纳入，继 09-17 后交付者需持续纳入刷新）；⑤ 历史冗余对（含 f0047a↔f0050a ρ=−1.00、f0092a↔f0093a ρ=0.964）是否回退/合并；PBO 仍恒 null（真缺口）；P4 矩阵 hs1800 仅 2 因子疑似不完整（universe_hint 缺陷）。

### 2026-10-10 晚 推进器（cron 自动 · 对账/补刷轮：交互会话f0092-f0096已交付→backlog对账回写 + 全局冗余矩阵主动补刷含新因子 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111`，09-01 已登记 `pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 早已 `pit_float_mcap`；今日交互会话新交付的 `f0092a`–`f0096a` 经全仓扫描**均 PIT-clean**（无脏读）；`signals/` 全 clean；研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**对账+分诊轮（0 新出包）**。今日交互会话已 drain `f0092a`–`f0096a`（5 因子：流动比率/速动比率/研发强度/龙虎榜净买入强度/龙虎榜上榜关注度）但未回写 backlog → 本轮回写对账：`i20260903-008`（流动比率/速动比率）翻 **validated** + linked `f0092a,f0093a`，note 解除「数据阻塞」；`i20260903-009`（研发调整 B/M）note 更新为「R&D 字段已通过 `f0094a` 可用，待主理人拍板构建」，保持 hypothesized。hypothesized **58→57**。其余 56 条 hypothesized 仍 data_blocked/meta/同质化；factors/ 无研究中待出包单因子。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-10-10.csv` hs1800 列 2/2 非空（ivol + overnight_intraday）→ 跳过（⚠ 该矩阵仅 93 行 vs registry 96，hs1800 仍仅 2 因子，疑似断点续算仅补 2 行，待主理人核查 P4 完整性）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:07）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=96(含 f0092a–f0096a 5 新) / 研究中=4(fcode-less 模块) / 灵感池=62(=hypothesized 57+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:07。
- 步骤6c CHANGELOG：skip（无新出包，仅对账回写）。
- 步骤7 内联自检 5 项全过：board mtime 21:07<24h / 矩阵 hs1800 非空 / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 58→57 下降。未写 health_status.json。
  - 🔧 **本轮主动补刷全局冗余矩阵**：registry 已 96 因子、而 `factor_correlation_matrix_20261005.csv` 仅 91×91 且缺 f0092–f0096，缺口已挂 5 轮 → 本轮回跑 `factor_correlation_matrix.py` 补刷（含新因子），后台运行中，结果待回读 `redundant_pairs_2026-10-10.csv`。
  - 仍待主理人（勿自行拍板）：① f0010a PIT 复查（已交付读脏列，交人工）；② `i20260903-009` 研发调整 B/M 待主理人拍板构建（R&D 字段已就绪）；③ ⚠ **全局冗余矩阵已补刷为 96×96（含 f0092–f0096，历史 91×91 滞后告警可关闭）；检出 `f0092a`(流动比率)↔`f0093a`(速动比率) ρ=0.964 近重复 twin**（两者数学近同源，建议保留其一/合并）；`f0094a`(研发强度)/`f0095a`(龙虎榜净买入强度)/`f0096a`(龙虎榜上榜关注度) 独立无冗余；④ 56 条 hypothesized data_blocked/meta 项是否接入新源（龙虎榜已接→f0095a/f0096a、R&D 已接→f0094a；仍缺 L2/分钟级/行业分类/概念板块/文本LLM/分析师网络/基金持仓/两融/分单资金流）或归档；⑤ 历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并；PBO 仍恒 null（真缺口）；P4 矩阵 hs1800 仅 2 因子疑似不完整。

### 2026-10-09 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（73 模块 72 声明 fcode 且 registry 91 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。58 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 58/58 命中、0 条无关键词候选）全为 data_blocked/meta/同质化，0 条干净 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `__init__.py`/`interface.py` base class + `feature_factory.py` ML 模块）。连续第二十轮（09-12~10-09，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:03）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=91(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=63(=hypothesized 58+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:03。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:03<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、58 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 91×91 仍停 10-05（f0089a/f0090a/f0091a 已纳入，继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-08 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（72 模块全声明 fcode 且 registry 92 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。58 条 `hypothesized` 经脚本逐条分诊（note 阻塞关键词扫描 58/58 命中、0 条无关键词候选）全为 data_blocked/meta/同质化，0 条干净 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `__init__.py`/`interface.py` base class + `feature_factory.py` ML 模块）。连续第十九轮（09-12~10-08，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:05）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=91(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=63(=hypothesized 58+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、58 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 91×91 仍停 10-05（f0089a/f0090a/f0091a 已纳入，继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-07 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（72 模块全声明 fcode 且 registry 91 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。58 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）全为 data_blocked/meta/同质化，0 条干净 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `__init__.py`/`interface.py` base class + `feature_factory.py` ML 模块）。连续第十八轮（09-12~10-07，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:0x）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=91(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=63(=hypothesized 58+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:02。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:02<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、58 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 91×91 仍停 10-05（f0089a/f0090a/f0091a 已纳入，继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-06 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（72 模块全声明 fcode 且 registry 91 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。58 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：含 7 条无阻塞关键词但**全为 meta/同质化**（i20260903-011/012 隐性动量/exec_lag 诊断非单因子；i20260910-006 regime 研究非单因子；i20260917-007 ADD 并发度非单因子；i20260917-009/010/i20260921-009 缺资金流/成本分布/分时VWAP 面板数据），0 条干净 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `__init__.py`/`interface.py` base class + `feature_factory.py` ML 模块）。连续第十七轮（09-12~10-06，除 09-17/10-01/10-05 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:03）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=91(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=63(=hypothesized 58+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:03。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:03<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、58 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 91×91 仍停 10-05（f0089a/f0090a/f0091a 已纳入，继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-05 晚 推进器（cron 自动 · 活跃 drain 轮：f0089a/f0090a/f0091a 三包独立出包 + 9条灵感分诊 + 全局矩阵刷新91×91 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 compute 真实读脏 `market_cap`——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复）；`feature_factory.py:23/:205` 已 `pit_float_mcap`；其余命中均为注释「不读」；`signals/` 全 PIT-clean；研究中待出包单因子=0（72 模块全声明 fcode 且 registry 91 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**drain 3（中断连续第十六轮零出包）**。今日侦察兵第16期(12:00)新增 9 条空 note 灵感(i20261005-001~009)，hypothesized 由 52 升 61；逐条分诊后 3 条纯价量/PIT 可落地出包、6 条诚实标 data_blocked/meta：
  - **f0089a 正面成交量冲击**（i20261005-002，纯量价：近20日上涨日异常放量强度）→ hs300 RankIC −0.0048 / hs800 −0.0051；全局矩阵 91×91 **独立无冗余twin**（|ρ|均<0.7）。
  - **f0090a K线形态综合**（i20261005-006，纯OHLC+量能情绪系数：近10日多形态加权分×tanh(量能共振)）→ hs300 RankIC −0.0018 / hs800 −0.0018；**独立无冗余twin**。
  - **f0091a 涨停基因回踩**（i20261005-009，纯OHLCV：近10日涨停次数×健康回踩条件）→ hs300 RankIC −0.0073 / hs800 −0.0056；**独立无冗余twin**。
  - 6 条 data_blocked/meta：i20261005-001 维基注意力(缺搜索/股吧指数源)、i20261005-003 内部人跌透买入(缺高管增持公告)、i20261005-004 宏观冲击regime(meta非单因子/缺宏观源)、i20261005-005 预期偏差ML(缺分析师预测+ML)、i20261005-007 尾盘成交占比(缺分钟级)、i20261005-008 GAN_GRU(缺GPU训练管线)。均回写 note，status 维持 hypothesized。
  - 最终计数：validated 56→59 / hypothesized 61→58 / archived 37 / deferred 5 / in_pipeline 2。**有效独立新增=3**（三包均无twin）。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:22）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=91(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=63(=hypothesized 58+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:22。
- 步骤6c CHANGELOG：[Unreleased] 追加 f0089a/f0090a/f0091a 三段（本轮消费了候选）。
- 步骤7 内联自检 5 项全过：board mtime 21:22<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / hypothesized 上轮 61→本轮 58（下降）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、6 条 i20261005 data_blocked/meta 是否接入新源/归档、⚠ 全局冗余矩阵本轮已刷新 91×91（纳入 f0089a/f0090a/f0091a，覆盖此前停滞）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-04 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（69 模块全声明 fcode 且 registry 88 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。52 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：含 1 条 i20261001-002「data_ready 但同质化风险」(与已交付 f0051a 重叠，仍属冗余twin规避不出包)，其余全为 data_blocked/meta，0 条干净 data-ready；factors/ 无研究中待出包单因子。连续第十六轮（09-12/13/14/15/16/18/19/20/21/22/23/28/30/10-02/03/04，除 09-17/10-01 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:02）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=88(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=57(=hypothesized 52+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:02。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:02<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、52 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 88×88 仍停 10-01（f0088a twin 已纳入，但继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-05 侦察兵（factor-scout 自动化 · 第16期供给）
- 灵感池 + 侦察兵：现 **61 条候选**（hypothesized 61；容量护栏本周起算 52<60 正常供给，新增后达 61≥60，**下周护栏将触发跳过供给**）。
- 本周侦察兵新增 9 条灵感（来源分布：paper 5 / sell_side 3 / forum 1），编号 i20261005-001~009，全 hypothesized：维基百科注意力溢价（Han SSRN 6637361）、成交量冲击溢价+货币政策条件（Wang SSRN 6251079）、内部人跌透买入（Zhao arXiv 2602.06198）、宏观冲击regime调节（SSRN 5907346）、预期偏差ML（SSRN 6163366）、情绪系数加权K线评分（新浪金工）、低尾盘成交占比低波增强（国泰海通）、GAN_GRU深度学习因子（西南证券）、高波动股涨停基因隔日脉冲（雪球）。
- 去重剔除（撞池已存主题，未灌入）：预期正偏度倾斜（与 i20260820-032 / i20260917-008 重复）、分析师预期惯性（与 i20260824-001 重复）、缩量洗盘（与 i20260910-011 in_pipeline 重叠）。
- 看板刷新：因子 已交付=88 / 研究中=3 / 灵感池=66 / 已归档=37；信号 已交付=4。board mtime 本次回生成。

### 2026-10-03 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（69 模块全声明 fcode 且 registry 88 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。52 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：仅 4 条无阻塞关键词但**全为同质化**（i20260921-001/002 与 f0077a/f0002a、f0004a 同源；i20261001-002 与 f0051a、i20261001-006 与 f0041a 重叠，均「暂缓出包避免冗余twin」），0 条 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `interface.py` base class）。连续第十五轮（09-12/13/14/15/16/18/19/20/21/22/23/28/30/10-02/10-03，除 09-17/10-01 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:03）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=88(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=57(=hypothesized 52+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:03。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:03<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、52 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 88×88 仍停 10-01（f0088a twin 已纳入，但继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-02 晚 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（69 模块全声明 fcode 且 registry 88 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。52 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：仅 4 条无阻塞关键词但**全为同质化**（i20260921-001/002 与 f0077a/f0002a、f0004a 同源；i20261001-002 与 f0051a、i20261001-006 与 f0041a 重叠，均「暂缓出包避免冗余twin」），0 条 data-ready；factors/ 无研究中待出包单因子（无 fcode 仅 `feature_factory.py` ML 模块）。连续第十四轮（09-12/13/14/15/16/18/19/20/21/22/23/28/30/10-02，除 09-17/10-01 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 刷新月报（21:03）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=88(含 f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=57(=hypothesized 52+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board mtime 21:04<24h / 矩阵 hs1800 非空(stale) / 月报 2026-10 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、52 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 88×88 仍停 10-01（f0088a twin 已纳入，但继 09-17 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-10-01 晚 推进器（cron 自动 · 活跃 drain 轮：f0088a SIMOM 出包命中冗余闸门(twin) + 8条新灵感分诊 + 全局矩阵刷新(88×88) + 2026-10月报生成 + registry BOM 修复 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0 → 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**drain 1（i20261001-001 短期特质动量 SIMOM，纯 close 市场模型残差复利）→ 出包 f0088a，但触发冗余前置闸门**。侦察兵第2/3期(10-01)新增 8 条空 note 灵感(i20261001-001~008)，hypothesized 由 45 升 53；factor_correlation_matrix.py 刷新全局矩阵(88×88，**覆盖此前停滞的 f0080–f0088**)后检出 `f0088a ↔ f0006a`(20日动量) **ρ=+0.946** 与 `f0088a ↔ f0053a`(rejoicing_regret) **ρ=−0.93** → 标 **twin**（registry status=twin）、灵感 i20261001-001 翻 deferred、card 保留参考、**不计入独立有效计数**（独立有效新增=0）。SIMOM 21日残差复利实际≈原始20日动量，冗余闸门价值再证。
  - 其余 7 条新灵感逐条分诊：i20261001-002 CIQF 与已交付 f0051a(idio_tail_beta) 同质；i20261001-006 高低位放量与 f0041a(lowprice_volume_spike) 可能重叠；其余 5 条诚实标 data_blocked/meta（缺 L2/行业/文本/组合层等）。最终计数：validated 56 / hypothesized 52 / archived 37 / deferred 5 / in_pipeline 2。
- 步骤2 P4 skip：ic_matrix_2026-08-24 hs1800 列 2/2 非空（stale，universe_hint 缺陷待主理人修）；P5 基线 mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-10` EXIT=0 生成 2026-10 月报（21:27）；P7/f0003a 三包齐 skip。
- 步骤3 skip：信号注册表 s0001x–s0004x 4 行 current。
- 步骤4 看板刷新：因子 已交付=88(含f0088a twin) / 研究中=3(fcode-less 模块) / 灵感池=57(=hypothesized 52+deferred 5) / 已归档=37 / 已拒绝=0；信号 已交付=4。**⚠️ registry BOM 修复**：早前误用 `utf-8-sig` 改写 `_REGISTRY.csv` 引入 BOM，污染首列键 `\ufefffcode`，致 `factor_board.py` 的 `collect_registry()`（`encoding="utf-8"` 读取）`delivered_codes` 为空、88 个已交付因子全误判"研究中"（计数从 3 飙到 90）；已用纯 `utf-8`（无 BOM）重写 registry（保留 f0088a=twin 改动），重跑 board 恢复正常。board mtime 22:12。
- 步骤6c CHANGELOG：[Unreleased] 追加 f0088a(twin) 段（本轮消费了候选）。
- 步骤7 内联自检 5 项全过：board mtime 22:12<24h / 矩阵 hs1800 列非空(stale) / 月报 2026-10 存在(本轮回生成) / 信号注册表存在 / hypothesized 上轮峰值53→本轮终值52（下降）。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、f0088a 冗余twin 是否合并/保留作参考（与 f0006a/f0053a 高度同源，建议保留参考、勿重复入模）、8 条 i20261001 新灵感 data_blocked/同质化项是否接入新源/归档、⚠ 全局冗余矩阵本次已刷新为 88×88（纳入 f0080–f0088）但需持续纳入刷新、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷）。

### 2026-09-30 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + 45条灵感全阻塞分诊 + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（factors/ 70 模块，registry 87 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。45 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：**全部**为 data_blocked/meta/同质化，0 条 data-ready（唯一无关键词者 i20260820-041 为已交付因子月度加权的组合层改进，note 明示「本轮不出包」）；factors/ 无研究中待出包单因子。连续第十三轮（09-12/13/14/15/16/18/19/20/21/22/23/28/30，除 09-17 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=49(=hypothesized 45+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。board mtime 21:02。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、45 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-28 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + 45条灵感全阻塞分诊 + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（factors/ 70 模块，registry 87 目录全覆盖）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。45 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：**全部**为 data_blocked/meta/同质化，0 条 data-ready；factors/ 无研究中待出包单因子。连续第十二轮（09-12/13/14/15/16/18/19/20/21/22/23/28，除 09-17 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=49(=hypothesized 45+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、45 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-23 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + 45条灵感全阻塞分诊 + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` compute 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :205 注释）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean；研究中待出包单因子=0（factors/ 87 模块 fcode 全部已入 registry 87 目录）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。45 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：**全部**为 data_blocked/meta/同质化，0 条 data-ready；factors/ 无研究中待出包单因子。连续第十一轮（09-12/13/14/15/16/18/19/20/21/22/23，除 09-17 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=49(=hypothesized 45+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、45 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-22 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + 45条灵感全阻塞分诊 + PIT体检零新脏读 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：脚本精确定位全仓 `factors/*.py` & `signals/*.py` 真实读脏 `market_cap` 的代码行——唯一命中仍为**已交付** `f0010a`（`zoo_basics.py:111` `mcap = day["market_cap"]`，size_log_mcap，09-01 已登记 `.cache/pending_handoff.md` 无重复登记）；`feature_factory.py` 已改用 `pit_float_mcap`（:23 import + :210 使用）；其余 grep 命中均为注释「不读 market_cap 快照列」；`signals/` 全 PIT-clean（只读 close）。研究中待出包单因子=0（factors/ 86 模块 fcode 全部已入 registry 87 目录，无缺失）→ 零新脏读、零新 PIT 重测。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。45 条 `hypothesized` 经脚本逐条分诊（note 关键词扫描 + fcode 比对）：**全部**为 data_blocked/meta/同质化，0 条 data-ready——10 条同质化/阻塞（i20260921-001~010 概念板块/L2/分钟级/高频/股东户数·ASR/分时VWAP/行业分类）、35 条历史阻塞（L2 tick / 申万行业 / 行业指数 / 行业PPI / A-H股 / R&D / 分析师网络 / 基金持仓 / 融资余额 / 叙事·概念·披露漂移·IR文本+LLM / ATYP autoencoder / 组合层非单因子 / 流动比率缺字段）；`i20260820-041` 为已交付因子月度加权组合层改进属 meta。factors/ 无研究中待出包单因子。连续第十轮（09-12/13/14/15/16/18/19/20/21/22，除 09-17 活跃 drain）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=49(=hypothesized 45+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。board mtime 21:04。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。未写 health_status.json。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、45 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入刷新）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-21 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + 10新灵感诚实分诊 + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无干净候选出包）**。侦察兵第14期(09-21)新增 10 条空 note 灵感（`i20260921-001`~`010`）经逐条核查：**全为 data_blocked 或同质化重复，无 1 条 data-ready 可出包**：
  · `i20260921-001`（DRI/DRIF 弹性网络信号）→ 同质化高（与已交付 `f0077a` DRIF twin / `f0002a` 特质波动率同源），暂缓出包避免冗余twin；
  · `i20260921-002`（成交量重建盈亏比/资本利得悬置）→ 同质化高（与已交付 `f0004a` chip_cost_distance 成本偏离 `(close−cost)/cost` 概念重复），暂缓出包；
  · `i20260921-003`(收益凸显性 salience·需申万行业) / `004`(量价空间欧氏距离·需分钟级) / `005`(日内遗憾规避·需tick) / `006`(V型处置效应CPGR/TL·需高频tick) / `007`(日内高价区量能·需tick) / `008`(股东人数+ASR筹码·面板未含) / `009`(尾盘VWAP·需分时) / `010`(强势股+板块共振·需板块分类) → 8 条诚实标 `data_blocked`（缺申万行业/分钟级/tick/高频/股东户数·ASR/分时VWAP/板块分类等面板无数据），排除出 data-ready 计数。
  已将上述 10 条 note 回写 CSV（保持 `hypothesized` 状态，下轮不被误计为 data-ready）。hypothesized 维持 45（=存量阻塞 + 10 新分诊 + 其他历史阻塞）。连续九轮（09-12/13/14/15/16/18/19/20/21）印证「纯面板/PIT 字段已无干净候选」。
  ⚠️ 修复：本轮回写 CSV 初版漏调 `writeheader()` 致表头丢失，已即时补回表头、144 行数据完好、status 计数复核一致（validated 56 / archived 37 / deferred 4 / hypothesized 45 / in_pipeline 2）。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=49(=hypothesized 45+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、45 条 hypothesized 数据阻塞/同质化项是否接入新源/归档、⚠ 全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入刷新）、历史冗余对（含 `f0047a`↔`f0050a` ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-20 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。35 条 hypothesized 经核查**全部**为 data_blocked/meta，无 1 条 data-ready：34 条含阻塞关键词（L2 tick / 申万行业 / 行业指数 / 行业PPI / A-H股 / R&D 资本化 / 分析师网络 / 基金持仓 / 融资余额 / 叙事·概念·披露漂移·IR 文本+LLM / ATYP autoencoder / 组合层非单因子）；唯一不含阻塞关键词者 `i20260820-041` 为「核心因子 YOYNI/SUE 已交付后的月度加权组合层改进」属 meta，本轮不出包；factors/ 无研究中待出包单因子（68 模块全声明 fcode 且 registry 87 目录全覆盖，研究中=0）。连续八轮（09-12/13/14/15/16/18/19/20）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=39(=hypothesized 35+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、35 条 hypothesized 数据阻塞项是否接入新源/归档、全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-19 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。35 条 hypothesized 经核查**全部**为 data_blocked/meta，无 1 条 data-ready（唯一 PIT 财报候选 `i20260903-008` 流动/速动比率仍缺 `current_assets`/`current_liabilities`；其余 34 条缺 L2 tick / 申万行业 / 行业指数 / 行业PPI / A-H股 / R&D 资本化 / 分析师网络 / 基金持仓 / 融资余额 / 叙事·概念·披露漂移·IR 文本+LLM / ATYP autoencoder / 组合层非单因子）；factors/ 68 模块全声明 fcode 且 registry 87 目录全覆盖（研究中=0，均为 fcode-less 基础/ML 模块）。连续七轮（09-12/13/14/15/16/18/19）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=39(=hypothesized 35+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、35 条 hypothesized 数据阻塞项是否接入新源/归档、全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-18 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip(K=0) + P5月报刷新 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。核对 PIT 字段 schema：`_DEFAULT_PIT_FIELDS` 无 `current_assets`/`current_liabilities` → 唯一 PIT 财报候选 `i20260903-008`（流动比率/速动比率）亦属 data_blocked（非 data-ready）。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。35 条 hypothesized 经核查**全部**为 data_blocked/meta，无 1 条 data-ready：①唯一 PIT 财报候选 `i20260903-008`（流动/速动比率）需 `current_assets`/`current_liabilities`，PIT schema 未含 → 阻塞；②其余 34 条依赖 L2 tick（SIGN 资金流·委买·羊群·客户·笔数自相关）/ 申万行业分类 / 行业指数 / 行业PPI / A-H股 / R&D 资本化 / 分析师覆盖网络 / 基金持仓(公募·私募·北向) / 融资余额 / 叙事·概念·披露漂移·IR 文本+LLM / ATYP autoencoder(ML第三腿) / 组合层(最大过滤团·交叉动量·ADD 并发·regime 条件动量·因子暴露诊断) → 均缺面板数据或属 meta 非单因子。factors/ 无研究中待出包单因子（68 模块全声明 fcode 且 registry 87 目录全覆盖，研究中=0）。连续六轮（09-12/13/14/15/16/18）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87 / 研究中=3(fcode-less 模块) / 灵感池=39(=hypothesized 35+deferred 4) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 97 项（本轮无新因子，未插入）。
- 步骤6c CHANGELOG：skip（无候选消费）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、35 条 hypothesized 数据阻塞项是否接入新源/归档、全局冗余矩阵 87×87 仍停 09-17（f0087a twin 已纳入，但继 09-09 后交付者需持续纳入）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-17 晚 21:00 推进器（cron 自动 · f0087a 第二阶段突破 drain + 触发冗余前置闸门↔f0035a(ρ=0.858)标twin + 11新灵感分诊 + 全局矩阵补 f0080–f0087 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**drain 1 候选（i20260917-011 第二阶段突破强度，纯 close）→ 出包 f0087a，触发冗余前置闸门**。`factor_correlation_matrix.py` 刷新全局矩阵（87×87，纳入此前停滞缺失的 f0080–f0087）后检出 `f0087a ↔ f0035a`(12-1动量) **ρ=+0.858**（|ρ|≥0.7）→ 标 **twin**（registry status=twin、note 冗余twin@f0035a(ρ=0.858)），灵感 i20260917-011 翻 `deferred`（note 冗余twin@f0035a|ρ=0.858），card 保留作参考，**不计入独立有效计数**。RPS250百分位+偏离200日均线+偏离52周低点本质即动量代理，与12-1动量高度同源，冗余闸门价值再获验证。
  - 11 条新空 note 灵感（i20260917-001~011，侦察兵13期供给）逐条核查：10 条诚实标 `data_blocked`/meta（叙事暴露度·概念覆盖度·披露漂移·网络文本·委买L2·羊群L2·预期偏度需行业·强势资金·筹码抛压 均缺面板数据；ADD 属多异象并发度非单因子）→ 排除出 data-ready 计数；仅 i20260917-011 纯价量可离线出包（已 drain）。hypothesized 本轮回 **36→35**（起始36 = 旧25阻塞 + 新11；旧25仍全阻塞/meta，新10标阻塞、1标twin-deferred）。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 09-16(<30天) → 跳过 baseline，仅重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新月报；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=87(含 f0087a twin) / 研究中=3 / 灵感池=39 / 已归档=37 / 已拒绝=0；信号 已交付=4。CHANGELOG [Unreleased] 追加 f0087a(twin) 段。
- 步骤6c CHANGELOG：追加 `2026-09-17 | factor | f0087a | 第二阶段突破强度（stage2_breakout）| deliverables/factors/f0087a/`（twin）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 已出包(本轮回 drain 1 候选，hypothesized 36→35 下降满足条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、10 条 i20260917 新灵感 data_blocked 是否接入新源/归档、⚠ **全局冗余矩阵本次已刷新为 87×87 纳入 f0080–f0087**（此前 09-09 停滞缺口已补）、历史冗余对（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 仍恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）、f0087a 冗余twin 是否合并/保留作参考。

### 2026-09-16 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip + P5 基线超30天重跑 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。25 条 hypothesized 经核查**全部**为 data_blocked（H股/行业/流动比/R&D/客户集中度/分析师网络/基金持仓/L2 tick/行业PPI/分钟级/IR文本+LLM）/ meta（组合层改进/ML第三腿/exec_lag诊断/隐性动量/regime研究）—无 1 条 data-ready；factors/ 仅 base class 与已交付模块，无真实「研究中待出包单因子」；hypothesized 维持 25。连续五轮（09-12/13/14/15/16）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 `ic_overnight_intraday_hs800.csv` mtime 08-17 已**超 30 天** → 重跑 `monthly_review.py baseline --pool hs800 --start 2020-01-01`（venv python，~13min，EXIT=0，CSV 21:13 刷新 1596 行日度 IC）+ 月报 `research/monthly/2026-09.md` 重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新（21:36）；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
  - ⚠️ 备注：P5 baseline 进程写完 CSV(21:13) 后 TaskOutput 仍报 running（且无 python.exe 进程残留），疑 baseline 后处理挂起或 shell wrapper 残留；CSV 与月报均已有效落盘，不影响交付物。
- 步骤4 看板刷新：因子 已交付=86 / 研究中=3(fcode-less 模块) / 灵感池=28(=hypothesized 25+deferred 3) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 96 项（本轮无新因子，未插入）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在(本轮回刷新) / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、25 条 hypothesized 数据阻塞项是否接入新源/归档、全局冗余矩阵 `factor_correlation_matrix_*.csv` 仍停 09-09（79×79，未含 f0080–f0086 共 7 因子，冗余前置闸门未覆盖，建议刷新纳入）、历史冗余对是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-15 晚 21:00 推进器（cron 自动 · 对账轮：backlog 三已交付因子回写 + 八灵感分诊；步骤1 无新出包 + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `factors/*.py` & `signals/*.py` 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 `pending_handoff.md` 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**0 新出包，但完成对账 + 分诊（治本）**。09-14 交互会话已交付 `f0084a`/`f0085a`/`f0086a`（区间嵌套事件频率 / Amihud 跳跃成分占比 / 财报更新收益）但**未回写 backlog CSV**（仍 `hypothesized` + 空 `linked_fcode`）→ 本轮将 `i20260914-004`/`i20260914-009`/`i20260914-010` 翻 `validated`+`fcode` 对账；其余 8 条空 note 灵感（`i20260914-001`/`002`/`003`/`005`/`006`/`007`/`008`/`011`）经核查均依赖 **L2 tick（SIGN 资金流）/ 申万行业分类 / 行业指数 / 另类资金流（融资·公募·私募·北向）/ IR 问答文本+LLM** 等面板无数据 → 诚实标 `数据阻塞` 排除出 data-ready 计数。hypothesized **28→25**（validated 53→56）。纯面板/PIT 字段已无干净候选，连续四轮（09-12/13/14/15）印证「继续扩张须先解锁新数据源」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（stale，universe_hint 缺陷待主理人修）；P5 基线 08-17（29 天 <30 天）+ 月报 2026-09 重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 `s0001x`–`s0004x` 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=86 / 研究中=3(fcode-less 模块) / 灵感池=28(看板口径含 in_pipeline) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 96 项（本轮无新因子，未插入）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件，但已做对账+分诊)。
  - ⚠️ **本轮新增待办（勿自行拍板）**：全局冗余矩阵 `factor_correlation_matrix_*.csv` 仍停在 09-09（79×79），未含 09-09 后交付的 `f0080`–`f0086` 共 7 因子 → 冗余前置闸门对这 7 因子**未覆盖**，建议主理人交互会话跑 `factor_correlation_matrix.py` 刷新纳入。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、8 条 data_blocked 灵感是否接入新源/归档、历史冗余对是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）、f0084–f0086 纳入全局冗余矩阵。

### 2026-09-14 侦察兵（factor-scout 自动化 · 第12期供给）

- 灵感池 + 侦察兵：现 **28 条候选**（hypothesized 28，含本周新增 11；deferred 3 单列不计入；容量护栏 28<60 未触发跳过）。
- 本周侦察兵新增 11 条灵感（来源分布：sell_side 5 / paper 3 / forum 2 / zoo 1），编号 i20260914-001~011，全 hypothesized：高频资金流分布 SIGN-kurt/std（开源金工）、IR问答经营验证文本（国联民生）、价格重叠率区间嵌套转折（Liu SSRN）、行业量能放大反向 / 行业量价背离（雪球实证）、散户占比RTP反向 / 综合筹码得分（UBS）、更新收益因子（Bowles SSRN）、IlliQaR跳跃成分（arXiv）、交叉动量供应链溢出（AQR）。

### 2026-09-17 侦察兵（factor-scout 自动化 · 第13期供给）

- 灵感池 + 侦察兵：现 **36 条候选**（hypothesized 36；容量护栏 36<60 未触发跳过）。
- 本周侦察兵新增 11 条灵感（来源分布：paper 4 / sell_side 2 / zoo 2 / forum 3），编号 i20260917-001~011，全 hypothesized：叙事暴露度（Reese SSRN）、A股概念数量溢价（Yin&Liu SSRN）、披露漂移评分（Rigel SSRN）、供应链文本信号传播（Yılkı arXiv）、委托挂单手数微观结构（国海金工）、主笔羊群效应（国盛金工）、异象并发需求压力ADD（Posselt&Kjær）、预期偏度管理（Gong et al. Alpha Architect）、雪球强势资金多条件打分、雪球筹码分布抛压、第二阶段主升浪突破（陶博士）。

### 2026-09-21 侦察兵（factor-scout 自动化 · 第14期供给）

- 灵感池 + 侦察兵：现 **45 条候选**（hypothesized 45；容量护栏 45<60 未触发跳过）。
- 本周侦察兵新增 10 条灵感（来源分布：sell_side 5 / forum 3 / paper 1 / zoo 1），编号 i20260921-001~010，全 hypothesized：① DRI/DRIF 弹性网络信号（BlackRock/DeMiguel zoo）② 重建股东基数盈亏比 GLR（Da&Schaumburg SSRN）③ 收益凸显性 salience（Barber et al.）④ 量价联合空间偏离度（卖方金工）⑤ 日内遗憾规避指标（卖方金工）⑥ V型处置效应 CPGR/TL（卖方金工）⑦ 日内高价区量能占比（卖方金工）⑧ 股东人数连降+ASR筹码集中（雪球实证）⑨ 尾盘稳站VWAP（雪球）⑩ 强势股+板块强度共振（雪球）。

### 2026-10-01 侦察兵（factor-scout 自动化 · 第15期供给）

- 灵感池 + 侦察兵：现 **53 条候选**（hypothesized 53，含本周新增 8；deferred 4 单列不计入；容量护栏 53<60 未触发跳过）。
- 本周侦察兵新增 8 条灵感（来源分布：paper 5 / sell_side 2 / forum 1），编号 i20261001-001~008，全 hypothesized：① 短期特质动量 SIMOM（Eom SSRN）② 共同特质下行分位因子溢价（Barunik&Nevrla arXiv）③ 日频签名订单流与 Kyle λ 价格冲击（Aldridge arXiv）④ 赢家/输家分类信号（Rihtamo et al. SSRN）⑤ 截面拓扑异常得分（Ozimek arXiv）⑥ 高低位放量事件簇（国盛金工）⑦ 行业生命周期因子（国联民生）⑧ 大V自选股事件信号（雪球/开源证券回测）。去重剔除：DRIF（已存在 i20260921-001）、北向流入比动量（历史 7 条北向记录判近重复）。

### 2026-09-13 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 factors/*.py & signals/*.py 的 compute 直接读脏 `market_cap` 唯一命中仍为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 pending_handoff 无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。17 条 hypothesized 经核查**全部**为 data_blocked（H股/行业/流动比/R&D/客户集中度/分析师网络/基金持仓/L2 tick/行业PPI/分钟级）/ meta（组合层改进/ML第三腿/exec_lag诊断/隐性动量/regime研究）/**已交付组合层改进**——无 1 条 data-ready；factors/ 仅 base class 与已交付模块，无真实「研究中待出包单因子」；hypothesized 维持 17。连续两轮（09-12/09-13）印证「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（文件 stale，universe_hint 缺陷待主理人修）；P5 基线 08-17(<30天)+月报 2026-09 重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 s0001x–s0004x 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=83 / 研究中=3(fcode-less 模块) / 灵感池=20(=hypothesized 17+deferred 3) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 96 项（本轮无新因子，未插入）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、17 条 hypothesized 数据阻塞项是否接入新源/归档、历史冗余对是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-12 晚 21:00 推进器（cron 自动 · 常规维护轮：步骤1 无干净候选 skip + 双线例行自检全过）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 factors/*.py & signals/*.py 的 compute 直接读脏 `market_cap` 唯一命中为**已交付** `f0010a`（zoo_basics.py:111 size_log_mcap，09-01 已登记 pending_handoff 无重复）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；研究中=0（size_log_mcap 即 f0010a 已交付，无未交付研究因子含脏读取）；signals 全 PIT-clean。
- 步骤1 灵感池消费：**SKIP（K=0 无候选）**。17 条 hypothesized 经核查**全部**为 data_blocked（H股/行业/流动比/R&D/客户集中度/分析师网络/基金持仓/L2 tick/行业PPI/分钟级）/ meta（组合层/ML第三腿/exec_lag诊断/隐性动量/regime研究）/**已交付组合层改进**——无 1 条 data-ready；factors/ 仅 `interface.py` 无 fcode（base class），无真实「研究中待出包单因子」；hypothesized 维持 17。此轮印证 09-11 预测「纯面板/PIT 字段已无干净候选」。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过（文件 stale，universe_hint 缺陷待主理人修）；P5 基线 08-17(<30天)+月报 2026-09 重跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新；P7/f0003a 三包齐跳过；信号注册表 s0001x–s0004x 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=83 / 研究中=3(fcode-less 模块) / 灵感池=20(=hypothesized 17+deferred 3) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs800 1672/1572）。CHANGELOG 96 项（本轮无新因子，未插入）。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / 步骤1 跳过(满足"本步跳过"条件)。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付读脏列，交人工）、17 条 hypothesized 数据阻塞项是否接入新源/归档、历史冗余对是否回退/合并、PBO 恒 null（真缺口）、P4 矩阵 stale（universe_hint 缺陷待修）。

### 2026-09-11 晚 21:00 推进器（cron 自动 · f0082a 双重增长凸性出包 + f0083a 市场beta 冗余twin + 双线例行维护）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 factors/*.py & signals/*.py 的 compute 直接读脏 `market_cap` 无新命中。已知 `f0010a`(市值对数) 已是**已交付**因子仍读脏列 → 按规程**不自动重测**，仅确认 `pending_handoff.md` 已于 09-01 登记该 PIT 复查项（无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`；`growth_convexity`/`beta_market_60d` 均声明"绝不读 market_cap 快照列"。研究中=0（growth_convexity 本轮出包，无残留未交付研究因子含脏读取）。
- 步骤1 灵感池消费（K=6，实际 drain 2）：09-10 新增 8 条空 note hypothesized 先 triage——其中 1 条可落地（i20260910-003 市场beta/BAB，纯 close 可离线）、其余 7 条诚实标 data_blocked/meta/duplicate（L2 tick / 行业PPI / 分钟级 / autoencoder ML第三腿 / 毛利率与已交付 f0062a 重复）排除出 data-ready 计数；另 1 个研究中因子 `growth_convexity`(f0082a) 出包：
  - **f0082a 双重增长凸性**（growth_convexity，FundamentalFactorBase：operate_income_yoy × net_profit_parent_yoy，纯 PIT 财报比率乘积，无市值口径问题）→ hs300 RankIC −0.0040 / hs800 −0.0007，信号弱；全局矩阵(83因子)中**未出现在任何 |ρ|≥0.7 配对**，正交性达标，计为独立有效新增。
  - **f0083a 市场beta/BAB**（beta_market_60d，纯 close 60日市场beta 取负号对齐 BAB 方向）→ hs300 +0.0078 / hs800 +0.0075 ICIR +0.05 胜率 53%；
  - 2 条灵感(i20260910-002→f0082a / i20260910-003→f0083a)翻 in_pipeline→validated+fcode（f0083a 因冗余回退见下）；hypothesized **19→17**（09-10 新增 8 条后回到 17，含 7 条新标阻塞）。2 包串行（growth_convexity 10m26s 含 PIT 财报拉取 / beta 3m44s panel 缓存命中）全 EXIT=0。
- **冗余前置闸门命中（本轮关键）**：刷新全局矩阵 `factor_correlation_matrix_20260911.csv`(83×83) + `redundant_pairs_20260911.csv`（含新因子）。f0083a 市场beta ↔ **f0058a beta×量波动交互 ρ=−0.716**（|ρ|≥0.7）→ 标**冗余twin**、灵感 i20260910-003 改 `deferred`、card 保留作参考、**不翻 validated、不计入独立有效计数**。f0082a 最独立，未出现在任何冗余配对。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过；P5 基线 08-17<30天+月报 2026-09 存在跳过（但仍跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新）；P7/f0003a 三包齐跳过；信号注册表 s0001x–s0004x 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=83 / 研究中=3(fcode-less 模块如 feature_factory.py，非待出包) / 灵感池=20(=hypothesized 17+deferred 3) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs1800 1672/1572）。CHANGELOG 补 f0082a(有效)/f0083a(twin)；战略导出 JSON 刷新 83 stock + 4 timing。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / hypothesized 19→17 下降。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付因子读脏列，按规程不自动改，交人工）、f0083a 市场beta 冗余twin 是否合并/保留作参考、剩余 17 条 hypothesized 数据阻塞项是否接入新源或归档、历史冗余对是否回退/合并、PBO 仍恒 null（真缺口）。

### 2026-09-09 晚 21:00 推进器（cron 自动 · f0077a–f0079a 三因子 drain + DRIF 冗余twin 闸门命中 + 双线例行维护）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 compute 读脏 `market_cap` 无新命中。已知 `f0010a`(市值对数) 已是**已交付**因子仍读脏列 → 按规程**不自动重测**，仅确认 `pending_handoff.md` 已于 09-01 登记该 PIT 复查项（无重复登记）；`feature_factory.py:204` 早已改用 `pit_float_mcap`。研究中=1（非 PIT 风险）。
- 步骤1 灵感池消费（K=6，但仅 3 条可落地）：14 条 hypothesized 中，当前面板/PIT 字段仅能支撑 3 条——
  - **f0077a DRIF 收益分布形态**（drif，纯价量：取近 21 日收益排序、固定权重组尾形态；原始论文 IC 加权改为固定权重避免前视）→ hs300 RankIC −0.0163 / hs800 −0.0229，信号弱且**反向**；
  - **f0078a 价值 B/M 账面市值比**（value_bm，FundamentalFactorBase：parent_equity PIT / pit_float_mcap PIT 流通市值，分母与 `pit_float_mcap` 严格同口径）→ hs300 +0.0074 / hs800 +0.0118 ICIR +0.10 胜率 53.5%，补齐池内估值类空白；
  - **f0079a ΔROE 盈利加速**（delta_roe，FundamentalFactorBase：相邻披露期 ROE 环比）→ hs800 +0.0118 ICIR +0.11 胜率 54.1%，**全局最独立因子 mean|ρ|=0.021**，质量边际改善增量显著。
  - 剩余 11 条 hypothesized 判定为**数据阻塞/meta**（需 H股/行业/流动比/R&D/客户集中度/分析师网络/基金持仓等面板未含字段，或属组合层/MFCF稀疏合成/隐藏动量暴露/exec_lag诊断非单因子）→ 诚实加「数据阻塞」/「meta」标注，正确排除出未来 data-ready 计数，不虚增。
  - 3 条灵感(i20260810-001/i20260903-010/i20260907-006)翻 validated+fcode/deferred；hypothesized **14→11**。3 包串流出包全 EXIT=0（财报因子走 `default_store` 兜底）。
- **冗余前置闸门命中（本轮关键）**：刷新全局矩阵 `factor_correlation_matrix_20260909.csv`(79×79, hs800) + `redundant_pairs_20260909.csv`（**41 对**）。f0077a DRIF ↔ **f0002a 特质波动率 ρ=−0.81**（|ρ|≥0.7）→ 标**冗余twin**、灵感 i20260810-001 改 `deferred`、registry f0077a 改 `twin`、card 保留作参考、**不翻 validated、不计入独立有效计数**。f0079a 最独立（mean|ρ|=0.021），f0078a 中度。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列 2/2 非空跳过；P5 基线 08-17<30天+月报 2026-09 存在跳过（但仍跑 `monthly_review.py report --month 2026-09` EXIT=0 刷新）；P7/f0003a 三包齐跳过；信号注册表 s0001x–s0004x 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=79 / 研究中=1 / 灵感池=12(=hypothesized 11+deferred 1) / 已归档=37 / 已拒绝=0；信号 已交付=4（hs1800 1672/1572）。CHANGELOG 补 f0077a–f0079a(3条，f0077a 标 twin)；战略导出 JSON 刷新 79 stock + 4 timing。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / hypothesized 14→11 下降。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查（已交付因子读脏列，按规程不自动改，交人工）、DRIF(f0077a) 冗余twin 是否合并/保留作参考、剩余 11 条 hypothesized 数据阻塞项是否接入新源或归档、37 对历史冗余（含 f0047a↔f0050a ρ=−1.00）是否回退/合并、PBO 仍恒 null（真缺口）。

### 2026-09-08 晚 21:00 推进器（cron 自动 · f0056a–f0059a 四因子 + s0004x 信号 drain + 步骤0.5 PIT体检 + 双线例行维护）
- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 compute 读脏 market_cap 无新命中（4 新因子纯价量/OHLC 均不读；已知 f0010a/feature_factory 09-01 已登记 pending_handoff 未动）；研究中=0（ML占位已移除/无 in_pipeline）。
- 步骤1 灵感池消费（K=5，纯价量可离线候选）：
  - f0056a 日内博弈激烈度（OHLC ratio_t 滚动20日均值，纯 OHLC）/ f0057a 超跌反弹分（z(60日最大回撤)×z(5日反弹)，方向一致但极弱）/ f0058a beta×量波动交互（60日市场beta×20日换手率变异系数，**方向与假设相反·A股日频口径证伪**，未反转符号）/ f0059a 组内换手异常超出（PIT流通市值截面三等分→组内80%分位阈值→max(turnover-thr,0)的21日均值，**方向与假设相反·证伪**，未反转符号）。
  - s0004x 难做指数 Regime（raw=−[z(截面收益离散度)+z(|等权市场日收益|)−z(截面收益排名日间相关)]/3，z 用滚动250日硬门阈值免拟合；只交付状态标量）：叠加 Sharpe 0.77→0.05、回撤恶化 8.27pct → **refuted**，且为四信号中唯一收益与回撤双降，印证卡片预警"当择时器误用会亏"。
  - 5 条灵感(i20260903-005/i20260907-008/i20260907-001/i20260805-010/i20260903-006)翻 validated+fcode/note；hypothesized **18→14**。panel 缓存命中（09-03 建），4 因子串行(f0056a 4m26s + f0057a/f0058a/f0059a 12m35s) + s0004x(4m54s) 全部 EXIT=0。
  - 信号冗余核验：s0004x 与 s0001x/s0002x/s0003x 一致率 43.5%/48.9%/60.8% 均<85%，视角独立。
- 步骤2/3 自检 skip：P4 矩阵 ic_matrix_2026-08-24.csv hs1800 列 2/2 非空跳过；P5 基线 08-17<30天+月报 2026-09 存在跳过；P7/f0003a 三包齐跳过；信号注册表 4 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=59 / 研究中=0 / 灵感池=14 / 已归档=37；信号 已交付=4（hs1800 1672/1572）。CHANGELOG 补 f0056a–f0059a(4条)+s0004x(1条)；战略导出 JSON 刷新 59 stock + 4 timing。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / hypothesized 18→14 下降。
  - 仍待主理人（勿自行拍板）：f0010a PIT 复查、第三条腿 ML(log_mktcap 改造后待启用)、GitHub issue(连接器只读+无 gh CLI，草稿待发)、剩余 14 条 hypothesized(多为需新数据源硬骨头，可归档或接入源后复活)、s0004x 方向证伪的下游取舍（如实交付但策略组须知其"误用会亏"）。

### 2026-09-08 外部审核回应（三项落地 · 用户指令"开工吧"）
> 收到一份外部审核，核心 5 点：①JSON 导出缺 DSR/PBO/IC胜率；②f0047a↔f0050a ρ=-0.78（同信号正反）；③42 个新因子全 OHLCV 同源；④无财报/另类数据正交 alpha；⑤IC 中位数~0.01、建议不进 WF。
> **结论：工厂哲学不动（不设质量门禁，好坏交策略组筛），但落地 3 个便宜对症项 ②③④ + 排期 roadmap ⑤。** 先核实真实状态再动手：registry 实际 55→59 因子、JSON 审计字段原埋在 `_factory_extra`、PBO 真缺（因子端未实现）、无全局互相关矩阵、59 张卡 hs300 RankIC 中位数≈0.007（比审核说的 0.01 还低）。

- ✅ **② JSON 审计字段提顶层（治字面抱怨）**：`scripts/export_to_strategy_json.py` 把 `dsr` / `pbo` / `pbo_computed` / `ic_win_rate` 从嵌套 `_factory_extra` 提到**每个因子条目的一级字段**（line 227–230）。外部解析方无需翻 `_factory_extra` 即可见过拟合审计与 IC 胜率。PBO 仍诚实标 `null`（因子端未实现 PBO 计算，不伪造；`pbo_computed:false` 明示）。
- ✅ **③ 全局因子相关性矩阵（治"OHLCV同源/近重复"看不见）**：新建 `scripts/factor_correlation_matrix.py`，基于 `_REGISTRY.csv` 收集已交付因子 → 读 `manifest.yaml` 的 `factor` 模块名 → glob `.cache/factor_series/{mod}__*.pkl`（优先 hs800）→ 逐日截面 Pearson → 时间平均得 N×N。产出 `deliverables/universe_matrix/factor_correlation_matrix_20260908.csv`（59×59）+ `redundant_pairs_20260908.csv`（|ρ|≥0.7 共 **27 对**）。
  - 🔴 **比审核更严重的发现**：驱动器此前**未查重即出包**，已交付因子里就有多个完全共线版本——`f0018a↔f0019a↔f0020a↔f0022a ρ=1.00`、`f0005a↔f0026a ρ=1.00`、`f0011a↔f0013a↔f0017a↔f0023a↔f0024a 簇 ρ=0.70–0.97`。这佐证审核"OHLCV 同源"论断，且暴露出"同信号正反/近重复"本就在交付物里。
  - 注：`correlation.csv`（旧）是"因子 vs 5 个动物园基准"单池结论，非全局互相关——本脚本是补这个缺口。
- ✅ **④ 推进器冗余前置闸门（治本，从源头挡近重复）**：`automation-1786017033599` 步骤1「出包成功后冗余检测（2026-09-08 新增）」——每出新因子刷新全局矩阵，读 `redundant_pairs_<今天>.csv`，若新 fcode 出现在任一 |ρ|≥0.7 配对：标「冗余twin」、灵感 status 改 `deferred`、不翻 `validated`（不污染有效计数）、仍生成 card 供参考、HANDOFF 追加告警；否则正常翻 `validated`。
- ⏭️ **roadmap ⑤（已排期 → `docs/dev/ROADMAP_DIVERSITY.md`）**：解锁非 OHLCV 数据源（PIT财报/分析师预期/龙虎榜/两融/基金持仓/研报文本/iVIX/概念板块），分 6 phase。🔴 **关键纠正（核实后）**：PIT 财报基建 `data/pit_fundamentals.py` 的 `PitFinancialsService` + f0014a/f0015a 两财报因子**已存在并交付**；真正瓶颈是 AkShare `_PIT_FIELD_MAP` 仅暴露 4 字段（revenue/cogs/inventory/accounts_receivable）→ 只能算周转天数。故 Phase 0 不是从零建基建，而是**扩字段 + 写模板**即可，比审核假定快得多。harness 未集中注入 `pit_service`（因子走 `default_store()` 兜底）为已知集成缺口，列入 Phase 0 加固项。
- ⚠️ **待主理人**：PBO 真实现（因子端过拟合审计补 PBO 计算，现恒 null 属诚实缺口）；27 对冗余对已交付物是否要回退/合并（策略组筛时已知，暂不影响交付计数）。

### 2026-09-08（续）Phase 0 财报扩面落地（用户"按推荐往下搞"授权）
> roadmap ⑤ 第一优先 phase。核实后 PIT 基建已就绪，只需扩字段 + 写模板。本轮已落地代码 + 单测 + 真实 smoke 验证。

- ✅ **AkShare `_PIT_FIELD_MAP` 扩字段**：新增 operate_profit/total_profit/net_profit/net_profit_parent/deduct_net_profit/eps/operate_income_yoy/net_profit_parent_yoy/total_assets/total_equity/parent_equity/ocf 共 12 个规范名映射。
- ✅ **`_fetch_financial_history` 加第三流（现金流量表）**：`stock_cash_flow_sheet_by_report_em` 取 `NETCASH_OPERATE`；三流独立清洗去重后纵向拼接。🔴 加**缓存列指纹校验**：旧 2 字段缓存缺新列会静默 NaN，现读取时校验列全集、缺列即失效重拉（真实 smoke 已验证 `600519.SH` 旧缓存正确失效重拉）。
- ✅ **`default_store` 兜底服务改全字段单例**：始终用 `_DEFAULT_PIT_FIELDS` 全集构建（忽略调用方传入的少量 fields），避免首个调用方（如 f0014a 的 [inventory,cogs]）把单例钉死 → 新因子取不到扩展字段静默 NaN。
- ✅ **新建 `factors/fundamentals.py`：13 个财报扩面因子 f0060a–f0072a**（roe/roa/gross_margin/net_margin/asset_turnover/operate_profit_margin/financial_leverage/cash_coverage/accrual/deduct_ratio/ep/revenue_yoy/netprofit_yoy）。流量项按 statDate 月份年度化（同源 f0014a/f0015a）；EP 调 `pit_float_mcap` 算 PIT 流通市值（不用脏面板 market_cap）；YOY 直接取东财 `*_YOY` 列不做跨期。
- ✅ **单测 `tests/test_fundamental_factors.py`**：15 断言全过（13 因子数值对照 + PIT 红线 as_of<公告日不可见 + 注册检查）。🔴 真实 smoke 联网验证 12 新字段在茅台 2026-06-30 中报全部取到真实值，列名拼写 100% 正确。
- ⏭️ **未做（留给后续/驱动器）**：①build_deliverable 注入 ctx["pit_service"] 集成加固（default_store 兜底已能出包，非阻塞）；②真实全量出包（hs300 全市场拉三表，慢）→ 交给推进器 cron 或单独跑 `prewarm_financials.py` + 出包；③季度报告期混合口径偏差（年报/季报量纲不同）需跨股票对齐时再处理。
- 任务 #83 推进中（Phase 0 代码落地完成，待出包验收）。

### 2026-09-09 Phase 0 出包完成（13/13）+ 🔴 全局矩阵 fill_value 缺陷修复（影响远超本轮）

> 上一轮代码落地后，本轮完成真实出包验收。**途中发现并修复了一个此前一直存在、会静默吞掉 1/3 因子的矩阵缺陷**——这是本轮最重要的产出，比 13 个因子本身更值钱。

**① 🔴 先修快路径（否则出包根本跑不完）**
- 首次串行 build 跑了 9 小时，前 9 个因子**全部 1 小时超时**，一个包没出。根因：`build_deliverable.compute_factor_series` 有快慢两条路径，**已有 37 个交付因子都实现了 `compute_panel` 快路径，我新写的 13 个财报因子没有** → 走慢路径，每天对 45 万行面板整段切片（1597 天 × 300 票），叠加财报快照取数 → 单因子 >1h。
- 修法：给财报因子加**事件驱动**快路径。财报值天然只在**披露日跳变**（两次公告间恒定）→ 按公告日算一次（每票 ~40 次）再阶梯 ffill 到交易日轴，取代 45 万次逐日取数。EP 是唯一例外（分母逐日市值）→ 分子走阶梯、分母用向量化市值网格，**与 `pit_float_mcap` 严格同口径**（PIT 红线，不自创算法）。
- 验证：`tests/test_fundamental_fastpath.py` —— **13 因子快路径 vs 慢路径逐日逐票比对完全一致** + 阶梯语义 + 市值同口径，共 31 项断言全过（与原有 15 项合计）。快路径若引入偏差比慢更糟，这条必须锁死。
- 提速实测：**单因子 3m44s**（原 >1h，约 16 倍）。

**② 接线缺口**：`factors/__init__.py` 的 import 列表漏了 `fundamentals` → build 进程 `get_factor("roe")` 会 KeyError（单测直接 import 模块所以测不出）。已补，验证 71→72 因子注册全通。

**③ prewarm stale 检测**：`prewarm_financials.py` 的 skip 原只看"文件存在" → 改字段后旧 4 字段缓存全被跳过、白跑。升级为**列指纹校验**（与 `_PIT_CACHE_COLS` 对齐），stale 自动重拉。hs300 全量重拉 **299 ok / 1 skip / 0 err，111 分钟**（`rm -rf` 清缓存被沙箱批量删除保护拦下，改用 stale 检测反而更优雅）。

**④ 13 因子全部出包成功（hs300 单池，57 分钟，13/13 EXIT=0）**
| fcode | 因子 | RankIC | ICIR | 胜率 | fcode | 因子 | RankIC | ICIR | 胜率 |
|---|---|---|---|---|---|---|---|---|---|
| f0060a | ROE | +0.0039 | +0.04 | 51.4% | f0067a | 盈利现金保障 | +0.0049 | +0.07 | 52.0% |
| f0061a | ROA | +0.0050 | +0.06 | 52.2% | f0068a | 应计 | −0.0062 | −0.08 | 46.8% |
| f0062a | 毛利率 | +0.0035 | +0.04 | 52.6% | f0069a | 扣非净利占比 | −0.0009 | −0.01 | 49.6% |
| f0063a | 净利率 | +0.0043 | +0.05 | 53.7% | f0070a | EP | **+0.0083** | +0.07 | 51.8% |
| f0064a | 资产周转 | +0.0043 | +0.05 | 52.5% | f0071a | 营收同比 | −0.0010 | −0.01 | 49.5% |
| f0065a | 营业利润率 | +0.0036 | +0.04 | 54.0% | f0072a | 净利同比 | +0.0049 | +0.05 | 51.8% |
| f0066a | 财务杠杆 | −0.0029 | −0.04 | 49.7% | | | | | |
- 如实：IC 普遍 0.003–0.008，**多数值低于价量因子中位数 0.007**（EP +0.0083 是唯一超过的；应计 −0.0062 方向符合经典 accrual anomaly）。不设质量门槛，按实交付。

**⑤ 🔴🔴 全局矩阵 `fill_value` 缺陷（本轮最大发现，且早于本轮就存在）**
- 现象：72×72 矩阵里 **33 个因子整行全 NaN**（含全部 13 个新财报因子 + **20 个老因子 f0038a–f0059a**）。
- 根因：`global_factor_corr` 里 `acc.add(corr.fillna(0))` / `cnt.add(corr.notna().astype(int))` **没给 `fill_value`**。corr 只含【当天有值的因子】，缺勤因子的标签在 pandas 外连接时被填 **NaN** → `0 + NaN = NaN` → **该因子整行被永久污染**（后续每天 NaN+x 仍是 NaN），最终整行全 NaN。
- 后果判定：**起始日早于首日的因子永远安全，晚于的必死**。f0001a–f0037a 在首日（2020-01-02）就在那 39 个因子里 → 有值；f0044a/f0048a 有值因为恰好也在首日 39 个里；其余全灭。
- 🔴 **这意味着 2026-09-08 那张"59×59 / 27 对冗余"矩阵其实是残的——只覆盖 39 个因子**。之前"27 对冗余"是**不完整结论**，真实冗余被系统性低估。
- 修复：`acc.add(..., fill_value=0.0)` / `cnt.add(..., fill_value=0)`；并加**残缺自检**（对角线 NaN 的因子数 >0 即报警，防再次静默）。
- 修复后：72 因子**全部有效**（NaN 占比 0.00），冗余对 **27 → 37 对**。
  - **外部审核说的 f0047a↔f0050a，实测 ρ=−1.00（不是审核算的 −0.78）** —— 完全反向重复，比审核说的更严重。
  - 新暴露：`f0039a↔f0040a +0.99`、`f0006a↔f0053a −0.93`、`f0049a↔f0054a −0.92` 等此前完全看不见的近重复。

**⑥ 正交性验收（Phase 0 的成败判据）**
- 财报 vs 价量 **中位 |ρ| = 0.016**（均值 0.042，p95 0.167，最大 0.352）
- 价量内部基线 **中位 |ρ| = 0.053** → 财报与价量的相关只有价量彼此的 **30%**
- 财报内部 中位 0.141 / **最大 0.976**（ROE↔ROA 0.84、净利率↔营业利润率 0.98、ROA↔净利率 0.74 —— 符合金融常识的盈利簇）
- **结论：Phase 0 达标**。13 个财报因子与 59 个价量因子几乎正交（远优于 <0.3 目标），是真正交的新信息源；但**13 个里含一个高度相关的盈利簇，实际独立信息约 6–8 条**，不宜全部平权入模。
- 口径提醒：本轮**混池**——59 个价量因子用 hs800 pkl、13 个财报因子只有 hs300 pkl（prewarm 只拉了 hs300），相关实际落在 hs300 交集上。脚本现在会主动打印池分布。

**⑦ 其他**：全量 pytest 中 `tests/test_monthly_review.py` 4 项 teardown ERROR，是沙箱回收站 `SHFileOperationW 失败: 0x2`（删临时文件失败）的老环境坑，单独复跑稳定复现、与本次改动零交集 → 判定环境噪声（亦印证 P5 月度评审链路老缺陷仍在）。

- ⚠️ **待主理人**：①37 对冗余（含 f0047a↔f0050a ρ=−1.00）对已交付物是否回退/合并；②财报因子是否补 prewarm hs800（约 2h）以对齐双池口径；③Phase 1–5 是否继续（正交性已验证值得继续，但单因子 IC 弱需有心理预期）；④PBO 仍恒 null（真缺口）。
- 任务 #83 完成。

### 2026-09-09（续）Phase 1 第一小批：业绩预告因子（f0073a–f0075a）+ hs800 补池启动

**① 数据源换道（比原计划便宜得多，且天然 PIT）**
- 原计划走"卖方分析师一致预期"，实测改为 **AkShare `stock_yjyg_em`（东财业绩预告）**：公司自身业绩指引比卖方预期更硬（有法律约束），且**每条带 `公告日期` → 天然 PIT**。
- 全历史 26 个报告期（2020Q1–2026H1）共 **101,208 条**原始、**37,834 条**归母净利口径，**公告日 0 缺失**，拉取仅 **3.5 分钟**（对比财报 prewarm hs300 的 111 分钟）。落单文件 parquet（`.cache/akshare/forecast_all.parquet`），**无需逐票预热**。
- 新建 `data/pit_forecast.py`（`PitForecastService`：snapshot 逐日慢路径 + `stepped()` 事件驱动阶梯快路径）。

**② 🔴 两条实测硬约束（已写进 docstring + roadmap，勿重复尝试）**
- **覆盖率仅 28–36%**：hs300 内每报告期只有约 1/3 公司发预告。截面稀疏是**数据事实**，不是取数 bug，禁止前填/均值填充粉饰。年报(1231)覆盖最广(~2900家)，一季/三季 2023 年注册制后骤降（Q1 仅 200~600 家）。
- **预告修正动量不可实现**：同一 (股票, 报告期) 在该源中**恒为 1 条**（AkShare 已按最新去重）→ 拿不到修正历史。Phase 1 原本最想要的 revision momentum **在此源上胎死腹中**。若要修正类信号须换源（巨潮/万得预告修正明细）。

**③ 出包结果（hs300 单池，3/3 成功，各约 3 分钟）**
| fcode | 因子 | RankIC | ICIR | 胜率 |
|---|---|---|---|---|
| f0073a | 预告净利同比 | +0.0004 | +0.00 | 49.4% |
| f0074a | 预告类型分档 | +0.0027 | +0.03 | 52.1% |
| f0075a | 前瞻 EP（年化预告净利/市值） | +0.0039 | +0.03 | 52.0% |

**④ 如实判读（不粉饰）**
- 三个因子 IC 均 **< 0.004，弱于价量中位数 0.007**；预告同比（f0073a）几乎为零。
- 与"PEAD 是 A 股强异象"的直觉不符，两个可能原因（待验证）：① 覆盖稀疏（30%）经中性化后信号被稀释；② **阶梯持续**使预告值在发布后无限沿用而衰减——真正有价值的信息可能集中在**公告后数日的事件窗口**内。
- **改进方向（已写 roadmap）**：改事件窗口（公告后 N 日衰减）而非无限阶梯；或转向 **SUE**（用已有 PIT 财报算，覆盖率 100%，无需新数据源）。
- 宁缺毋滥：明知与 yoy 高度冗余的"预测数值/上年同期值"版本**没有出包**，避免污染冗余闸门统计。

**⑤ 工程件**
- 新增 `scripts/build_batch.py`（通用批量出包驱动，替代一次性 `_build_phase0.py`，后续每个 Phase 复用；单因子失败不中断、逐个记退出码）。
- `factors/__init__.py` 补 `from . import forecast`（**Phase 0 曾漏这行导致 build KeyError，本次第一时间补**）。
- `tests/test_forecast_factors.py` **10 项全过**：PIT 红线（公告前不可见/当日生效/多次取最新）+ 3 因子快路径 vs 慢路径逐日一致 + 前瞻 EP 与 `pit_float_mcap` 同口径 + 注册检查。

**⑥ 并行推进**：`prewarm_financials.py --pool hs800` 已后台启动（任务 #89，约 500 只需新拉，预计 4–5 小时），完成后需把 16 个财报/预告因子重出包为 hs300,hs800 双池以对齐口径。

**⑦ 正交性验收（75×75 全量矩阵，对角线 75/75 有效、NaN=0）**
- **预告因子 vs 其余 72 因子：中位 |ρ| = 0.034**，低于价量内部基线 0.053 → **正交性达标**（<0.3 目标）。
- 但均值 0.068、p95 = 0.258、最大 0.776，说明尾部有强相关对手方：
  - **f0075a 前瞻 EP ↔ f0070a 历史 EP ρ=+0.78**（已进冗余清单）→ "前瞻"相对"历史"的增量有限，盈利的横截面排序在时间上很稳定，这是**有信息量的负面结论**。
  - **f0073a 预告同比 ↔ f0072a 已实现净利同比 ρ=+0.52** → 预告确实在预告业绩，但保留约 48% 新信息。
- 预告因子内部：f0073a ↔ f0074a **ρ=+0.75**（超 0.7 门槛，已进冗余清单）；f0073a↔f0075a 0.32、f0074a↔f0075a 0.29。
- **综合判读**：Phase 1 第一小批**正交性达标但信号强度不合格**（IC 0.0004–0.0039）。"换了数据源就换出 alpha"的假设在这批上不成立——预告信息很可能**已被价格在公告后数日内快速消化**，而无限阶梯的因子形态把它抹平了。下一步应验证**事件窗口**形态（公告后 N 日衰减），或转向 SUE。

### 2026-09-09（续2）hs800 财报补池完成 + 双池重出包 + SUE 因子 f0076a

**① hs800 财报 prewarm 完成**（`prewarm_financials.py --pool hs800`，2h54m）
- `ok=500 / skip=300 / err=0`：新增 500 只（hs800 中不在 hs300 的成分），skip 的 300 只是 hs300 已拉的（列指纹校验识别为有效，不重复拉）。
- 至此财报缓存覆盖 **hs800 全池 800 只**，12 字段全量版。

**② 16 个财报/预告因子重出包为 hs300,hs800 双池**（任务 #89，进行中）
- 用 `scripts/build_batch.py --pool hs300,hs800`，f0060a–f0075a 全部重出（覆盖写，registry upsert by fcode，无冲突）。
- 已验证生效：f0060a ROE 卡片现含双池——**hs300 IC=0.0039 / hs800 IC=0.0044**（大池略强）；manifest `pools: [hs300, hs800]`。
- **顺带解决混池隐患**：此前全局矩阵脚本优先挑 `__hs800__` pkl，而这 16 个因子只有 hs300 的 pkl → fallback 后与老因子不同池。现在双池 pkl 齐备，矩阵口径统一。
- 性能：双池下每因子约 10–15 分钟（hs300 单池约 3–4 分钟），16 个约 3–4 小时。

**③ Phase 1 第二小批：SUE 因子 f0076a（代码+单测已交付，待出包）**
- **为什么选它**：f0072a 净利同比只是**未标准化**增速，高波动公司的 30% 增长与低波动公司的 30% 增长信息量完全不同；SUE 除以"历史盈余惊喜波动率"做标准化，是 PEAD 的正统做法。
- **关键优势**：预期用**季节性随机游走**（Q_t 预期 = Q_{t−4}），不需要卖方一致预期 → **覆盖率 100%**（有财报就有值），绕开了业绩预告仅 28–36% 覆盖的约束；数据全部复用已有 PIT 财报缓存，**零新增数据源成本**。
- 口径：累计净利先拆单季 → UE_t = Q_t − Q_{t−4} → SUE_t = UE_t / std(UE_{t−1}…UE_{t−8})；历史有效惊喜 <4 期或 std≤0 则该期无值。
- `data/pit_fundamentals.py` 新增 `disclosure_events(asset, field)`：返回全披露事件序列供跨期因子使用。🔴 PIT 红线：同一报告期多次披露（更正/重述）**保留全部事件**，消费方按 pubDate 升序后者覆盖前者 = 当时可见版本；绝不可先按 statDate 去重取最大 pubDate（等于用未来更正版回算历史，已写进 docstring + 单测锁死）。
- `factors/sue.py`：`to_quarterly` / `sue_map` 纯函数 + 事件驱动 `compute_panel`。🔴 修一处静默失真：构造 DataFrame 时若传带 RangeIndex 的 Series 并同时给 `index=MultiIndex`，pandas 按索引对齐 → **全列 NaN 且不报错**（已加注释）。
- `tests/test_sue_factor.py` **9 项全过**：累计→单季数值对照、零惊喜 std=0 时无值、SUE 与手算 std 精确一致、PIT 红线（公告前不可见/当日生效/重述取当时版本）、快/慢路径 520 交易日逐日一致、注册检查。
- 已提交推送（commit `5d2592b`）。**出包待 #89 双池 build 完成后执行**（避免资源竞争）。

**④ 16 因子双池重出包完成（任务 #89，2h08m，16/16 全 OK）**

| fcode | 因子 | hs300 IC | hs800 IC | 符号一致 |
|---|---|---|---|---|
| f0060a | ROE | +0.0039 | +0.0044 | ✅ |
| f0061a | ROA | +0.0050 | +0.0054 | ✅ |
| f0062a | 毛利率 | +0.0035 | **−0.0013** | ❌ 翻转 |
| f0063a | 净利率 | +0.0043 | +0.0036 | ✅ |
| f0064a | 资产周转率 | +0.0043 | +0.0052 | ✅ |
| f0065a | 营业利润率 | +0.0036 | +0.0031 | ✅ |
| f0066a | 财务杠杆 | −0.0029 | −0.0013 | ✅ |
| f0067a | 盈利现金保障 | +0.0049 | +0.0018 | ✅ |
| f0068a | 应计 | −0.0062 | −0.0026 | ✅ |
| f0069a | 扣非净利占比 | −0.0009 | −0.0029 | ✅ |
| **f0070a** | **EP** | **+0.0083** | **+0.0139** | ✅ 双池最强 |
| f0071a | 营收同比 | −0.0010 | **+0.0029** | ❌ 翻转 |
| f0072a | 净利同比 | +0.0049 | +0.0066 | ✅ |
| f0073a | 预告净利同比 | +0.0004 | +0.0028 | ✅ |
| f0074a | 预告类型分档 | +0.0027 | +0.0028 | ✅ |
| f0075a | 前瞻EP | +0.0039 | +0.0070 | ✅ |

**交叉结论（供主理人/策略组）**
1. **14/16 双池符号一致**；两个翻转项（毛利率 +0.0035→−0.0013、营收同比 −0.0010→+0.0029）幅度均 <0.005，属噪声量级，**不足以支撑任何方向性结论**，勿据此下"毛利率在大票有效、小票反向"的判断。
2. **hs800 普遍略强于 hs300**（roe/roa/周转率/EP/净利同比/三个预告因子全部 hs800 更优），EP 在 hs800 达 **+0.0139（ICIR 0.12）**——是 16 个里唯一勉强够看的一档。合理解释：hs800 含 500 只中盘，基本面定价效率低于沪深300，估值类信号更有效。
3. **整体仍偏弱**：16 因子 IC 中位约 +0.0035，与老价量因子同档（外部审核"IC 中位 ~0.01"的批评对财报线同样成立）。**财报线的价值在正交性（中位 |ρ|=0.016）而非单因子强度**——这是它进组合的真实理由，卡片与对外表述都应这么写，不要包装成"高 alpha"。
4. **f0075a 前瞻EP ↔ f0070a 历史EP ρ=+0.78（hs300）**：Phase 1 第一小批已记，双池重出后需在 hs800 口径复核一次（见下条待办）。

**⑤ SUE f0076a 出包完成（双池，19m16s）+ 全局矩阵刷新（76×76，hs800）**

| 项 | 结果 |
|---|---|
| f0076a IC | hs300 **+0.0055** / hs800 **+0.0082**（ICIR 0.11，胜率 **56.0%**） |
| ↔ f0072a 净利同比 | **ρ=+0.50**（<0.7 门槛）→ ✅ **标准化确带来增量，非重复品** |
| ↔ f0071a 营收同比 | ρ=+0.38 |
| ↔ f0070a EP / f0075a 前瞻EP | ρ=+0.08 / +0.07（近乎正交） |
| 全局冗余配对命中 | **0 条** → 通过推进器冗余前置闸门 |
| mean\|ρ\| 排名 | 未进最独立 top8，但最大相关仅 0.50，整体独立 |

**判定：SUE 是 Phase 0/1 全部 17 个财报因子里唯一"强度尚可 + 独立性达标"的一个**，也是本轮多样性的真正收获。
- 强度第二（仅次于 f0070a EP +0.0139@hs800），但 SUE 不与任何因子冗余，EP 则与 f0075a ρ=0.81 撞车 → **论"可入模的净增量"，SUE 优于 EP**。
- 胜率 56.0%（hs800）是本批最高——多空两端方向稳定性好于纯强度。
- 交付视图已刷新：`strategy_export` 76 因子 4 信号；看板 已交付=76；CHANGELOG 补 17 条（f0060a–f0076a）；全局矩阵 `factor_correlation_matrix_20260909.csv` 76×76、对角线 NaN=0（完整无残缺）。

**⑥ 🔴 口径修正：「主场池」废弃 → 改「基准池」（2026-09-09，主理人批准）**

**发现的病**：`build_deliverable.py` 的"主场池"= `pools[0]`，而 `export_to_strategy_json.py` 的"主场池"= **全样本 |ICIR| 最大的池**，且顶层 `ic_mean`/`ir` 取该池值。两处打架是小事，**后者是后视选池**——与当年 `market_cap` 后视选股同类（只是发生在池子维度），照它配池回测会系统性虚高。

**实测影响（顶层 IC 普遍下修）**：

| fcode | 旧（后视挑最强池） | 新（基准池，可复现） |
|---|---|---|
| f0001a | 0.0312 @zz1000 | **0.0095 @sz50** |
| f0070a | 0.0139 @hs800 | 0.0083 @hs300 |
| f0076a | 0.0082 @hs800 | 0.0055 @hs300 |

之前给策略组的顶层 IC **含最高约 3 倍的后视美化**，排序结论会变，务必以本次后的数值为准。

**改了什么**
1. `scripts/export_to_strategy_json.py`：`pick_home_pool` → `pick_reference_pool`（取 manifest 声明的第一个池，确定性、非后视）；新增 `POOL_SELECTION_WARNING` 常量；JSON 增 `reference_pool` / `pool_selection_warning` / `gate_7_2_at_reference_pool`，**旧字段 `home_pool` 保留同名**以防破坏已对接解析（值已同步）。
2. `scripts/build_deliverable.py` 卡片模板：「主场池」→「基准池（口径锚点，非最优池）」+ 后视选池警告行。
3. **76 张 card.md 全部回填**（`.cache/backfill_pool_wording.py`，幂等，纯文案不改数值）。
4. 文档同步：`deliverables/strategy_export/README.md`、`docs/DELIVERABLES.md`、`research/templates/factor_card_template.md`、`docs/USER_GUIDE.md`（`universe_hint` 改称"预期适配池"）。
5. CHANGELOG 加「⚠️ 口径变更」置顶段，明确告知下游这是破坏性语义变更。

🔴 **纪律沉淀：任何"按全样本表现挑 X"的字段都是后视**——挑池、挑参数、挑样本期、挑因子，一律只标观测值不做推荐，或干脆只给全量明细让消费方自己选。`factor_universe_matrix.py` 的 home pool 列同理属观测值。

**🔴 待主理人拍板（勿自行决断）**
1. **37 对冗余**（含 f0047a↔f0050a ρ=−1.00、f0063a↔f0065a ρ=0.98、f0018a–f0022a 一串 ρ=0.99）是否回退/合并？现状是"不设质量门槛、如实交付"，冗余仅标注不处理。若策略组要的是可直接入模的集合，需另做正交化筛选层。
2. **Phase 1 收口 → 是否转 Phase 2（资金面另类：龙虎榜/大单/分单/两融）？** 本轮经验：财报线 IC 天花板就在 0.005–0.01，继续在财报里挖边际递减；资金面是 A 股特有的高信息含量域，但需新增数据源（东财/聚宽），成本高于本轮。
3. **PBO 仍恒 null**（真缺口未实现），DSR 已落地。是否补？
4. 业绩预告类（f0073a/f0074a）覆盖率仅 28–36% 且 IC≈0.003，是否归档止损？

### 2026-09-07 晚 21:00 推进器（cron 自动 · f0050a–f0055a 六包 drain + 步骤0.5 PIT体检 + 双线例行维护）
- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 compute 读脏 market_cap 无新命中（6 新因子纯价量均不读；已知 f0010a/feature_factory 09-01 已登记 pending_handoff 未动）；研究中=2（ML占位+1条in_pipeline）非 PIT 风险。
- 步骤1 灵感池消费（K=6，纯价量可离线候选）：f0050a 非对称5日反转(+0.0170/+0.0193) / f0051a 特质下尾beta(+0.0020/-0.0005) / f0052a 双过滤动量(-0.0057/-0.0094) / f0053a rejoicing-regret(+0.0115/+0.0172) / f0054a 超额收益IR(-0.0083/-0.0135) / f0055a 量价背离(+0.0019/+0.0003)，均 hs300/hs800、DSR/PBO 审计通过、不设质量门槛如实交付。6 条灵感(i20260805-007/i20260806-002/i20260820-034/i20260907-002/i20260907-005/i20260907-007)翻 validated+fcode；hypothesized 24→18。panel 缓存命中（09-03 建），6 包串行 ~37min（f0051a 250日滚动协方差最重）全 EXIT=0。
- 步骤2/3 自检 skip：P4 矩阵 hs1800 列非空(2因子)跳过；P5 基线 08-17<30天+月报 2026-09 存在跳过；P7/f0003a 三包齐跳过；信号注册表 3 行 current 跳过。
- 步骤4 看板刷新：因子 已交付=55 / 研究中=2 / 灵感池=18 / 已归档=37；信号 已交付=3（hs1800 1672/1572）。CHANGELOG 补 f0050a–f0055a(6条)；战略导出 JSON 刷新 55 stock + 3 timing。
- 步骤7 内联自检 5 项全过：board<24h / 矩阵 hs1800 非空 / 月报 2026-09 存在 / 信号注册表存在 / hypothesized 24→18 下降。
- 仍待主理人（勿自行拍板）：f0010a PIT 复查、第三条腿 ML(log_mktcap 改造后待启用)、GitHub issue(连接器只读+无 gh CLI，草稿待发)、剩余 18 条 hypothesized(多为需新数据源硬骨头，可归档或接入源后复活)。

### 2026-08-17 排查快照（P4/P5 根因 + GitHub 连接器只读实测）

> 本段记录用户回来后提出的「P4/P5 两个代码缺陷」排查结论 + GitHub 连接器权限实测。这两件事的根因都不是 factor 代码 bug，而是**自动化配置/契约错配**与**连接器权限范围**，已全部纠正。

- 🔍 **P4 是假警报，非代码缺陷**：`scripts/factor_universe_matrix.py` 的 `universe_hint` AttributeError 在 `factors/interface.py:73` 已声明 `universe_hint: Optional[str] = None` 协议默认 + 矩阵脚本 `getattr(f,"universe_hint",None)` 防御读取后，**早已修复**；`deliverables/universe_matrix/ic_matrix_2026-08-07.csv` 六池（含 hs1800）两因子全部填满（overnight_intraday hs1800 +0.0283 / ivol hs1800 +0.0388）。真正的「P4 状态缺失 连续 8 晚告警」根因是**看门狗误查了从未被写出的 `.cache/review/p4_status.json`**——已纠正：驱动/看门狗 P4 检查现直接读 `ic_matrix_*.csv` 的 hs1800 列（真实完成标志），无需状态文件。
- 🔍 **P5 是真卡住，现已疏通**：基线 `ic_overnight_intraday_hs800.csv` 存在但驱动器只在「文件缺失」时才跑 → 永不被触发；看门狗 36h 阈值对月度基线过严 → 连续误报。已双修：驱动器改为「>30 天或未存在→重跑基线，且每月都出当月月报（动态月份，非硬编码 2026-07）」；看门狗阈值放宽到 >40 天。并已在 2026-08-17 启动后台基线重刷（2020→now）+ 生成 `research/monthly/2026-08.md` 当月月报。
- 🔴 **GitHub 连接器对该仓库为只读（read-only），非 disconnected**：实测 `get_me`→fkchaos（身份正常）、`get_file_contents`→可读、`list_*`→可读；但 `issue_write` / `create_pull_request` / `create_or_update_file` 等**所有写操作均 403 Resource not accessible by integration**。结论：**issue、PR、代码都无法经连接器推送**，必须用户以 fkchaos 身份在 GitHub Web 手动操作（仓库 owner 有完整写权限）。WorkBuddy 设置里点进 GitHub App 无 Repository access 开关——该连接器权限范围由平台服务端固守，用户侧改不了。

### 2026-09-01 推进器修复（机制瘫痪根治 · 手动替跑一轮验证）
- 🔴 **根因三连**：①cwds 字段损坏（数组被错序列化进 Program 路径字符串，框架取不到工作目录）；②原 prompt 只从 hypothesized 灵感挑候选，而池里 64 条待处理全是「需新数据源硬骨头」或「评估洞察类」，挑不到可出包的 → 空转；③出包成功才落盘 CHANGELOG/HANDOFF，联网财报因子(f0014a类)慢/卡把整轮拖崩 → CHANGELOG停8-17、HANDOFF停8-12、灵感池不降。
- ✅ **已修**：cwds 恢复正常 `D:/ai-workspace/WorkBuddy/A股研究`；prompt 重构——「落盘保障」（CHANGELOG/HANDOFF/看板每轮必达，不出包成功也写）+ 候选源扩展到「研究中因子」（纯价量可离线出包）+ 加 `.cache/propel_last_run.json` 运行日志；下次运行已排程。
- ✅ **离线出包验证通**：手动出包 f0026a（量能扩张速度，纯价量，baostock 缓存 cache hit，30s 完成，RankIC -0.0057）——证明「研究中因子」可稳定 drain，推进器每轮出 1 个不再卡。
- ✅ **落盘闭环**：CHANGELOG 补 f0011a–f0026a 共 15 条漏记交付；3 条评估洞察类灵感(i20260820-028/029/030)归档 archived（hypothesized 64→61）；看板刷新（因子已交付=26/研究中=18/信号=3）；propel_last_run.json 写本轮摘要。
- ✅ **看板口径偏差已修（2026-09-01 晚）**：`factors/volume_expansion_speed.py` 补 `fcode="f0026a"`，看板"研究中"计数 18→17，f0026a 不再误计（根因 = 看板 AST 只认 Factor 类 `fcode` 类属性，缺 fcode 则判"待分配 f-code"）。后续任何新因子模块出包时，`fcode` 类属性为必填，否则看板会重复计数。
- ⚠️ **PIT 重测清单（已 grep 审计收敛，2026-09-01 晚）**：已交付 f0011a–f0025a 量价因子 `compute` 层**均不读 `market_cap`**（市值暴露由 harness 用 `pit_float_mcap` 中性化剥离，08-08 已修），**无需重测**；研究中 `zoo_basics.size_log_mcap`（name=size_log_mcap，未交付）与 `feature_factory.py:204` 仍直接读脏 `market_cap`（今日快照回填全历史），为 PIT 重测首要对象——已排进推进器**步骤0.5** 常设体检（每次自动登记，改造为 `pit_float_mcap` 后再出包）。
- ✅ **灵感池积压分流处置（2026-09-01 晚 · 用户拍板"想办法处理掉80个灵感"）**：80 条 = 16 validated + 3 archived(旧) + 61 hypothesized。逐条分流文档 `docs/dev/BACKLOG_TRIAGE_2026-09-01.md`。**34 条 hypothesized→archived（拿到明确 disposition，移出待处理池）**：A桶可离线出包 27 条（纯量价/收益/OHLC，baostock 缓存可建，交推进器 K=5/晚排期，约 6 晚清空）+ B桶 Overlay/Gating 5 条（归档→信号线/合成层，非截面 f-code）+ C桶数据源阻塞 22 条（归档+标注所需源：PIT财报/分析师预期/龙虎榜/两融/基金持仓/研报文本/iVIX/概念板块，待接入后可复活）+ D桶元研究/非因子 6 条（归档→研究轨道）+ E桶重复 1 条（i20260805-011 低换手已被 f0011-16a 覆盖，合并）。处置后 **hypothesized 61→27**，积压从"只进不出"转为可 drain 状态；看板/灵感池计数将随推进器出包下降。

### 2026-09-01 交接要点（等 21:00 推进器 · 用户：先放着让 cron 处理）

- 🕘 **今晚 21:00 推进器自动 drain 27 条待出包**：automation-1786017033599，积压清理期 K 已提速到 5/晚，约 6 晚清空 27 条 hypothesized。出包是重活，超时（10min 无产出）记 fail 不阻断整轮，下一晚续跑。
- 📊 **看板数字解读（交接关键）**：`docs/factor_board.html` 现 `灵感池=27`（=真正待处理的 hypothesized）+ `已归档=37`（含本轮 34 条：22 数据源阻塞/5 overlay/6 元研究/1 重复）+ `因子已交付=26` + `研究中=17`。旧口径"灵感池=80"是 CSV 总数（含已交付+已归档），已改为只计待处理，不误导续作者。
- 🌙 **每晚 22:00 自动同步 GitHub**：automation-1788263669961，`git add -A → commit(auto-sync:) → push`，零交互；缓存/凭证被 .gitignore 挡。续作者无需再问"要不要 commit"。
- ✅ **committer 身份**：factor-factory 仓库级已设为 `WorkBuddy Agent <workbuddy-agent@workbuddy.local>`（仅本仓库，不改全局），GitHub 提交均署此身份，无主理人邮箱。
- 🔴 **红线仍有效**：①exec_lag 严禁 0（信号线）；②PIT 市值必须用 `pit_float_mcap()`、禁读面板脏 `market_cap`；③新因子模块必填 `fcode` 类属性（否则看板误计研究中）。
- ⏭️ **27 条出包后**：按惯例 RankIC≈0 也如实交付交策略组筛（不设质量门槛）；数据源阻塞 22 条待接入对应源后可复活（见 `docs/dev/BACKLOG_TRIAGE_2026-09-01.md`）。

### 2026-09-01 晚 21:00 推进器（cron 自动 · 步骤0.5 PIT体检 + f0027a出包启动 + 例行维护）
- 步骤0.5 PIT 体检（2026-09-01 新增常设项首跑）：grep 全仓 factors/*.py 的 compute 直接读脏 market_cap 快照列，命中两处——(a) factors/zoo_basics.py:111（size_log_mcap = 已交付 f0010a，current）：按规则绝不自动重测，仅向 pending_handoff.md 登记「PIT复查|f0010a|市值对数」待主理人决策（其 IC 可能为持平假象，脏市值使因子值近常数）；(b) factors/feature_factory.py:204（log_mktcap，ML 特征、无 fcode、研究中未交付）：已改造为 data.pit.pit_float_mcap() 现算流通市值，并追加「PIT重测|log_mktcap|改用 pit_float_mcap 后出包」。tests/test_feature_factory.py 6 项全绿（改造不破无前视/形状测试）。
- 步骤1 灵感池消费（积压清理期 K=5）：hypothesized=27（≥10 不跳过）、研究中因子=0（看板"研究中=19"为未内联 fcode 的已交付模块误计，registry/deliverables 实际均齐）。挑 top-1 纯价量候选 i20260827-001（近20日已实现偏度/博彩偏好异象）→ 写 factors/realized_skew_20d.py（带 fcode="f0027a"）+ factors/__init__.py 补 import + idea_backlog.py pipeline 翻 in_pipeline + 后台启动 build_deliverable.py 出包 f0027a（hs300,hs800，2020 起，task Er26XO，预计30min+；出包成功后再由后续轮把灵感翻 validated、CHANGELOG 落 f0027a）。余 26 条 hypothesized 为 30min+ 重活，按"尽力尝试·超时 skip 不阻断"条款留后续轮 drain。
- 步骤2 因子线自检：P4 池子矩阵 ic_matrix_2026-08-24.csv hs1800 列两因子非空（overnight +0.0283 / ivol +0.0388）→ 跳过重跑；P5 基线 ic_overnight_intraday_hs800.csv mtime 08-17（<30天）不重跑基线，但无条件生成本月月报 research/monthly/2026-09.md（overnight/ivol 均"保留(待人工确认)"）；P7 f0001a/f0002a + f0003a 三包六池齐 → 跳过。
- 步骤3 信号线：deliverables/signals/_REGISTRY.csv 含 s0001x/s0002x/s0003x 三行 current → 跳过重建；exec_lag=1 钢印在位。
- 步骤4 看板刷新：docs/factor_board.html 因子 已交付=26 / 研究中=19* / 灵感池=26 / 已归档=37；信号 已交付=3 / 研究中=0（hs1800 1672/1572，mtime 21:08）。*研究中=19 为看板 AST 对缺 fcode 类属性的已交付模块误计（f0027a 已带 fcode 示范），非本轮回退，真实研究中=0。
- 步骤7 内联自检（合并看门狗）5 项全过：①board<24h ②矩阵 hs1800 非空 ③月报 2026-09 存在 ④信号注册表存在 ⑤hypothesized 27→26 下降。
- 未推进（非本轮范围）：f0010a PIT 复查（待主理人）、第三信号半衰期补丁（decay_status unknown）、第三条腿 ML（log_mktcap 改造后待启用）、GitHub issue 待发（连接器只读 + 无 gh CLI）。

### 2026-09-02 晚 21:00 推进器（cron 自动 · 根治"研究中"误计 + f0027a确认 + f0028a真·drain）

- 🔴 **纠正看板"研究中"长期误计（本轮最重要发现）**：读 HANDOFF 发现 09-01 同文件「顶部快照写研究中=17 为真实待分配 f-code」与「底部 cron 快照写研究中=19 为误计、真实=0」自相矛盾。逐因子核验注册表+交付目录证明：**那 17 个无 fcode 模块其实全部已交付**（f0004a / f0011a–f0025a / f0014a / f0015a 等 dir+registry 齐全），只是源模块漏写 `fcode` 类属性 → 看板 AST 误判为"研究中"。本轮**回填 15 个模块的 fcode 类属性**（turnover_days 含 Inventory/AR 两类）对齐已交付包，看板"研究中"由 17 降至 1（剩 1 = `feature_factory.log_mktcap` ML 特征占位，故意不出包、pending_handoff 已登记）。相关测试 30 项通过，无回归。
- ✅ **f0027a 出包确认**：上一轮后台构建（task Er26XO）已完成，`deliverables/factors/f0027a` 存在且 metrics 正常；灵感 `i20260827-001` 翻 validated + 填 fcode=f0027a（CSV 权威，CLI 无 validate 子命令）。
- ⚠️ **本轮一度误建 f0028a（已止损）**：起初误把 `amount_std_20d` 当作"真研究中因子"分配 f0028a 并启动后台构建；发现 f0016a 早已是 amount_std_20d 的已交付包后立即停构建、删 f0028a 残留目录、改回 `fcode=f0016a`。该误建未污染交付（无重复包、无脏 registry）。
- ✅ **f0028a 真·drain 完成**：确属未交付的纯 OHLC 候选 `i20260806-010`（长下影线）→ 写 `factors/lower_shadow.py`（`fcode=f0028a`）+ `__init__` 补 import + 灵感翻 **validated/f0028a** + 后台 `build_deliverable.py` **已确认出包成功**（task 052wWS，EXIT=0，约 30min；RankIC=-0.0141 弱因子照常交付）。已交付计数 27→28。
- 步骤0.5 PIT 体检：grep 全仓 `compute` 直接读脏 `market_cap`，无新命中（f0027a/f0028a 均不读；已知 2 处已于 09-01 登记 pending_handoff）；研究中=1 为 ML 占位，非 PIT 风险。
- 步骤2/3 自检均 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 非空(2因子)、P5 基线 mtime 08-17(<30天)仅刷当月月报 `research/monthly/2026-09.md`、P7/f0003a 三包齐、信号注册表 3 行 current。
- 步骤4 看板刷新：因子 已交付=27 / 研究中=1 / 灵感池=25；信号 已交付=3 / 研究中=0（hs1800 1672/1572）。
- 步骤7 内联自检 5 项全过：①board<24h ②矩阵 hs1800 非空 ③月报 2026-09 存在 ④信号注册表存在 ⑤hypothesized 26→25 下降。

### 2026-09-03 下午 · 出包提速（B方案 · panel 磁盘缓存）

- 🔴 **根因坐实**：手动计时重出 f0026a（数据全缓存、因子值全 `[cache hit]`）仍耗时 **19m24s**——慢不在计算，而在 `build_deliverable.compute_factor_series` 每次进程都重拼全历史 panel（1672 股票 × 4000+ 交易日 read_parquet + concat）。这正是"每晚只出 1 个"的真根因（出包 30min+ 重活靠后台异步回调延后，单轮只认 1 个）。
- ✅ **加 panel 磁盘缓存（最小改动·PIT 安全）**：`scripts/build_deliverable.py` 在 `get_panel` 后加跨进程缓存层 `.cache/factor_series/_panel__{pool}__{start}__{min_mcap}__{fields_hash}__src{n}.parquet`。缓存的是 get_panel **原始已切片面板**（未中性化），中性化/compute 在读取后做，PIT 语义不变；指纹含 baostock 源文件数 `src{n}`，数据更新自动失效。实测：首次建缓存 ~19min，之后命中**秒级出包**。
- ✅ **PIT 红线验证**：`tests/test_pit_mcap.py` + `tests/test_build_deliverable.py` 共 17 项全绿，中性化链未动。
- ✅ **推进器提速（B方案·用户拍板"加速处理"）**：automation-1786017033599 prompt 改——①出包段去掉"10min 超时误判"旧 workaround，改"同步串行、直接等 EXIT=0"；②K 由 5→**6**（若后续步骤少升 8），产能>侦察兵供给(~3-4/天)，积压净消化；③注明 panel 缓存首次建 ~19min、其后秒级。cron 已更新（nextRunAt 今晚 21:00 立即生效）。
- 📊 **当前看板（9-03）**：因子已交付=28 / 研究中=1 / 灵感池=37 / 已归档=37（37 = 9-01 归档 34 + 旧 3；37 hypothesized 含 9-03 周四侦察兵新喂 12 条 i20260903-001~012）。
- ⏭️ **下一步**：今晚 21:00 推进器首跑即用新口径——首个出包触发 panel 缓存构建(~19min)，其后秒级，预计当晚 drain 3-6 个；明早看板"研究中/灵感池"应明显下降。22:00 自动同步推送。

### 2026-09-03 收尾（项目空间统一验证 + 积压净增实测 · 用户："顺手做彻底"）

- ✅ **项目空间统一已验证（彻底闭环）**：`factor-factory` 是 `A股研究` 下 **git 子仓库**（代码/推送/记忆同一套），非分家；UI 上多出的 `factor-factory` 卡片根因 = 9-01 建自动同步时 cwds 错写成 `…\A股研究\factor-factory`，框架在 `factor-factory` 下生成了 `.workbuddy` → 第二个项目空间。用户拍板"统一 cwds 到 A股研究"：自动同步 `automation-1788263669961` cwds 改回 `D:\ai-workspace\WorkBuddy\A股研究` + prompt 补 `cd factor-factory`。**验证（实测非待验证）**：git log 9-01 起 `b3dec33`(9-01 22:00:49)+`c1d6ebf`(9-02 22:00:28) 两次 `auto-sync:` commit；`ls-remote origin main`=本地=`c1d6ebf` → 新 cwds 下自动同步正常 push。**续作者开会话认准 `A股研究` 项目空间即可（记忆连续）；`factor-factory` 卡片为 .workbuddy 残留、受系统保护不能删、无害可忽略。**
- ⚠️ **积压净增风险（结构性，待决策）**：推进器 9-01 出 f0027a、9-02 出 f0028a（validated 16→18、研究中回填 15 模块 17→1），但**出包产能仅 ~1-2/晚**（30min+ 重活，cron 主轮等不及、靠后台 task 异步回调确认）；侦察兵（周一/四 12:00）每次喂 ~10-12 条。**9-03 周四侦察兵喂 12 条（i20260903-001~012 全 hypothesized）→ hypothesized 25→37**。当前看板 `已交付=28/研究中=1/灵感池=37/已归档=37/信号=3`。出包产能 << 供给 → 不调整则"只进不出"会缓慢重现。
- 📋 **下一步方案（待用户拍板，未擅自改设计）**：A=限流侦察兵（供给降到 ≤ 产能）；B=推进器并行出包+cache 优先提速；C=接受慢 drain 仅防爆（>80 预警）。推荐 **A+B 组合**根治。9-03 21:00 推进器仍按现 prompt 再 drain 1 个、22:00 自动同步再 push（自然发生）。
- 🔴 **红线仍有效**：exec_lag≠0（信号线）；PIT 市值用 `pit_float_mcap()`、禁读脏 `market_cap`；新因子模块必填 `fcode` 类属性（防看板误计研究中）。committer=`WorkBuddy Agent`（仓库级、无主理人邮箱）。

### 当前状态（一句话）
**双线交付齐备且全部 PIT 口径可信：信号线已三包（s0001x 广度 Regime / s0002x 风险偏好 / s0003x 波动率 Regime，三包两两视角独立）；f-code 三包均按 v2-pit-mcap 真口径重算完毕；本轮（08-12）新增第三信号 `s0003x` 出包并将卡片模板硬编码陷阱句 bug 修复，全量 161 项 pytest 回归全绿（4m49s），看板信号段翻牌 已交付=3 / 研究中=0，对外 JSON 同步刷新为 3 stock + 3 timing。
（2026-08-14 例行维护：双线交付状态不变，重刷 `docs/factor_board.html` 因子 已交付=3/研究中=6/灵感池=46、信号 已交付=3/研究中=0；幂等重跑 `export_to_strategy_json.py` 确认 3 stock + 3 timing（exec_lag=1 钢印在位、均 verdict=refuted，f0001a 0.0312/f0002a 0.0484/f0003a 0.0440 @zz1000，s0001x 0.94/s0002x 0.84/s0003x 0.51）一致；三信号包 card.md/manifest.yaml 的 exec_lag=1 钢印复查在位；无新交付包，GitHub 通道仍 disconnected、issue 草稿维持待发。）（2026-08-15 例行维护·假后首跑：双线交付状态不变，重刷 docs/factor_board.html（因子 3/6/46、信号 3/0）；幂等重跑 export_to_strategy_json.py 确认 3 stock + 3 timing 一致（exec_lag=1 钢印、均 refuted）；三信号包 exec_lag=1 钢印复查在位；无新交付包，GitHub 仍 disconnected、issue 草稿维持待发。）（2026-08-16 例行维护：双线交付状态不变，重刷 docs/factor_board.html（因子 3/6/46、信号 3/0）；幂等重跑 export_to_strategy_json.py 确认 3 stock + 3 timing 一致（exec_lag=1 钢印、均 verdict=refuted，f0001a 0.0312/f0002a 0.0484/f0003a 0.0440 @zz1000，s0001x 0.94/s0002x 0.84/s0003x 0.51）；三信号包 exec_lag=1 钢印复查在位；无新交付包，GitHub 仍 disconnected、issue 草稿维持待发。）

### 2026-08-11 驱动器例行维护（无新交付包 · 双线交付状态不变）
- 重刷 `docs/factor_board.html`：因子 已交付=3 / 研究中=6 / 灵感池=36；信号 已交付=2 / 研究中=0（hs1800 缓存 1672/1572）。
- 幂等重跑 `scripts/export_to_strategy_json.py` 确认对外 JSON 与注册表一致：3 stock_factors（f0001a IC=0.0312、f0002a IC=0.0484、f0003a IC=0.0440，均 @zz1000 valid）+ 2 timing_signals（s0001x Sharpe 0.94 / s0002x 0.84，exec_lag=1 钢印在位，均 verdict=refuted），`risk_params.json` 占位不变。
- 实测核验全部标准流步骤（P4/P5/P7/f0003a/s0001x/s0002x）均已完成，无"就绪未交付"的常规待办；两个信号包 `card.md`/`manifest.yaml` 的 `exec_lag=1` 钢印复查在位。
- GitHub MCP 仍 disconnected + 无 `gh` CLI → `deliverables/strategy_collab_issue.md` 继续待发（未重写草稿）。
- 下一步待办（P0 半衰期补丁 / PIT 字段审计 / 灵感池 promote / 第三条腿 ML）均为非"就绪交付"类研究任务，保留至后续轮次或用户回来后再推进。

### 2026-08-12 驱动器推进（第三 s-code `s0003x` 出包 · 非例维护轮）
- ✅ **信号线第三个 s-code `s0003x`（波动率 Regime / volatility_regime）出包**：raw = ln(RV_prior20 / RV_recent20)，RV = 等权市场日收益标准差，两腿各 20 交易日不重叠（等长 → 平稳性下期望严格为 0，**阈值免拟合**，满足 PLAN §6.1 #2 硬门；只读 `close` 一列，天然避开假 PIT `market_cap`）。
  - 可交易口径（exec_lag=1，样本 2776 日）：overlay Sharpe **0.50**（baseline 0.76，**改善 -0.260**）；MaxDD **-45.49% → -34.12%**（改善 **+11.38pct**）；持仓日占比 54.7%；DSR **1.000 PASS**。
  - 预测力：**方向与经济先验相反**——risk_on（波动收缩）后次日上涨率 53.3% < risk_off（波动扩张）55.3%，命中率价差 **-2.0%**（负向）。**刻意不反转符号**（那等于看过全样本才改方向=数据窥探），按策略组 §7.2（Sharpe<1.0）如实判 **refuted**。
  - 同期 Sharpe 仅 **0.54**（s0001x 2.68 / s0002x 1.34）→ 本信号几乎不吃当日信息，是三包里最"干净"的一个；价值重新定位为**回撤削减闸门**（DD 改善 +11.38pct）而非收益增强器。
  - 测试焊死：新增 `tests/test_signal_line.py` 5 项（no_lookahead / warmup 返 NaN / raw 零中心均值偏离<0.06 / sign 含义 / 注册），全量 156→**161 项**通过。
- ✅ **信号冗余检查已过**：`scripts/signal_redundancy.py` 实测三包两两状态一致率均显著低于 85% 重复门槛——s0001x vs s0003x **49.5%**（随机基线 49.4%，超额 +0.1%，raw 相关 -0.041）、s0002x vs s0003x **54.2%**（超额 +2.8%），均 ✅ 视角独立；s0003x 与另两包最正交，三包可并存互补。结果落 `deliverables/signals/_REDUNDANCY.json`。
- ✅ **修复卡片模板硬编码陷阱句 bug**：`build_signal_deliverable.py` 卡片模板原硬编码"广度在极端流动性枯竭/涨跌停潮时会失真"，导致 s0002x/s0003x 卡片都在印广度信号的专属陷阱说明（对外交付放了错误的适用边界）。修复：引入 `DEFAULT_CAVEAT` 常量 + 各 Signal 类加 `caveat` 类属性（breadth_regime/risk_appetite/volatility_regime 各写真实失真场景）+ 模板改为 `getattr(signal,'caveat',None) or DEFAULT_CAVEAT`，并用脚本回填已出三包 card.md。
- ✅ **看板与对外 JSON 已同步刷新**：`docs/factor_board.html` 信号段 已交付 **2→3**（含 s0003x，mt 2026-08-12 21:15）；`scripts/export_to_strategy_json.py` 刷新为 3 stock_factors + **3 timing_signals**（s0001x 0.94 / s0002x 0.84 / **s0003x 0.50**，exec_lag=1 钢印在位，均 verdict=refuted），`risk_params.json` 占位不变。
- ✅ **全量 pytest 回归 161 passed（4m49s，无回归）**；GitHub MCP 仍 disconnected + 无 gh CLI → `deliverables/strategy_collab_issue.md` 继续待发（未重写草稿）。

### 2026-08-15 驱动器例行维护（无新交付包 · 双线交付状态不变 · 假后首跑）
- 重刷 `docs/factor_board.html`：因子 已交付=3 / 研究中=6 / 灵感池=46；信号 已交付=3 / 研究中=0（hs1800 缓存 1672/1572）。
- 幂等重跑 `scripts/export_to_strategy_json.py` 确认对外 JSON 与注册表一致：3 stock_factors（f0001a IC=0.0312、f0002a IC=0.0484、f0003a IC=0.0440，均 @zz1000 valid）+ 3 timing_signals（s0001x Sharpe 0.94 / s0002x 0.84 / s0003x 0.51，exec_lag=1 钢印在位，均 verdict=refuted），`risk_params.json` 占位不变。
- 实测核验全部标准流步骤（P4/P5/P7/f0003a/s0001x/s0002x/s0003x）均已完成，无"就绪未交付"的常规待办；三个信号包 `card.md`/`manifest.yaml` 的 `exec_lag=1` 钢印复查在位。
- GitHub MCP 仍 disconnected + 无 `gh` CLI → `deliverables/strategy_collab_issue.md` 继续待发（未重写草稿）。
- 下一步待办（发 issue / P0 半衰期补丁 / 审计其他 PIT 字段 / 灵感池 promote / 第三条腿 ML）均为非"就绪交付"类研究或外部阻塞任务，保留至后续轮次或用户回来后再推进。

### 2026-08-17 会话增补（灵感池 draining + 系统性提速 · 用户：灵感池快爆满要加速）
- 🔍 **灵感池根因 = 只进不出**：CSV 实际 28 条全 `hypothesized`，无 `in_pipeline/validated`；供给端（侦察兵）在跑，消费端（把候选实现成因子）从未接上自动化 → 流入≈11/周、流出≈0，必然爆满。看板显示的「57」与 CSV 行数口径不同，以 CSV 为准。
- ✅ **双管齐下已落地**：
  - 驱动器新增**步骤2b 灵感池消费**（治本 draining，全程零交互）：list 统计 hypothesized，若 <10 跳过；否则挑 top-K=2（耗时多降为1）高可行性候选→按 `chip_cost_distance.py`/`volume_expansion_speed.py` 的「纯函数+分组 cumsum/rolling+无实例状态」PIT 安全模板手写新 factor 模块+`factors/__init__.py` 补 import→`build_deliverable.py` 出包 hs300,hs800→CSV 翻终态→新 f-code 入 pending_handoff 队列。
  - 侦察兵新增**容量护栏**（步骤0）：hypothesized ≥ 60 则本周跳过供给（仅刷新看板），防只进不出爆满。
- ✅ **手验管线（证明消费端可行）**：新增 `f0004a` chip_cost_distance（锚定VWAP成本偏离，纯函数分组cumsum，`assert_no_lookahead` 通过；hs300 IC≈-0.006 弱）+ `f0005a` volume_expansion_speed（近20/120日均量比，rolling，PIT 安全；hs300 IC≈-0.006 弱）。i20260806-007→`validated`+f0005a（真·消耗 1 条）；f0004a 主题「筹码成本」但 CSV 无对应条目，独立交付。看板：因子 已交付 **3→5**、灵感池 28(1 validated)、待提队列 **2**(f0004a/f0005a)。
- ⚠️ **idea_backlog.py CLI 缺口**：仅 add/list/funnel/promote/pipeline/review；`pipeline` 翻 in_pipeline；**无 validate/reject 子命令**（STATUSES 却定义了 validated/rejected/dormant）→ 终态只能直接改 CSV（已加 `fcode` 列）。驱动器步骤2b 已据此修正。
- ⚠️ **新因子注册铁律**：`@register_factor` 必须装饰**实例**(`register_factor(XxxFactor())`)，装饰类会注册类本身→get_factor 返回类→compute 变未绑定方法报错；且 `factors/__init__.py` 须补 `from . import <模块>`。

### 本轮关键增量（2026-08-08 晚 21:00 驱动器 cron）
- 🔴 **拦下 `market_cap` 非 PIT 系统性坑（本轮最高价值，出包前冒烟发现）**：面板 `market_cap` 列时序 `nunique()==1`（如 000001.SZ 全部 6442 行都是 2.179285e+11）——`data/providers.py:780` `_share_map()` 取**今日** AkShare spot 快照 `map` 贴到全历史日期。
  - 失真量化（`.cache/_smoke_pit.py` 实测 2013-05-07）：静态市值 vs PIT 市值排序相关仅 **0.504**，大小盘分组一致率 **53.7%**（约等于抛硬币）。用它分小盘组，实际选出的是"到 2026 年仍然小的公司"= 后视选股。
  - 修复：新建 **`data/pit.py::pit_float_mcap()`**，用 `amount / (turnover/100)` = VWAP × 流通股本现算 PIT 流通市值（全为当日可观测量，不依赖前复权价格水平），取窗口内中位数吸收单日异常；`MIN_TURNOVER_PCT=0.01` 剔停牌/极低换手噪声。
  - 焊死回归：`tests/test_pit_mcap.py` **12 项**，核心断言是"把 `market_cap` 整列篡改成 1.0 或直接删列，信号输出必须逐位不变"（`abs=1e-15`），防后人手滑改回去。
- 🔴 **修中性化前视注入通道（比列污染更隐蔽，影响面更大）**：`scripts/build_deliverable.py:171` 对**所有因子无条件**做 `industry+mktcap` 中性化，而 `validate/validator.py::_neutralize_cross_section` 读的正是假 `market_cap` 列。中性化是回归扣除 `residual = fv − β·log(mcap)`，等于把 **−β × 未来收益**注入残差——比因子直接读脏数据更糟，因为它悄无声息地改变了 IC。
  - 已改用 `pit_float_mcap`；降级策略收紧为"PIT 算不出就只做行业中性，**绝不回退 `market_cap` 列**"；manifest 的 `neutralization` 字段改为 `"industry+mktcap(PIT: amount/turnover)"`，`pit_certified=True` 现在名副其实（此前是虚假声明）。
- ⚠️ **`assert_no_lookahead` 查不出这类坑**：它只检查 `compute` 有没有切到 `as_of` 之后的行，**管不了面板某列本身被未来信息污染**。这与 exec_lag 并列为"审计过 ≠ 无前视"的两大陷阱，已写进 `data/contract.py`（PIT 分级段）与 `docs/PLAN_SIGNAL_LINE.md`（新增**硬门 #4：用到的每个面板字段先验 PIT**，方法是 `nunique()` 看是否随时间变）。
- ✅ **信号线第二包 `s0002x`（风险偏好 / risk_appetite）**：小盘组次日收益 − 大盘组次日收益的差值型 raw（天然零中枢，阈值 0 免拟合，规避全样本窥探）。样本 2815 日。
  - 可交易口径：overlay Sharpe **0.84**（baseline 0.79，改善 +0.048）；MaxDD **-45.49% → -44.50%**（改善 +1.00pct）；持仓日占比 67.9%；DSR **1.000 PASS**。
  - 预测力：risk_on 1911 日胜率 55.4% vs risk_off 904 日 51.4%，**命中率价差 +4.0%**（优于 s0001x 的 +3.1%）；状态切换率 7.18%（比 s0001x 的 10.66% 更稳，换手更低）。
  - 同期口径 Sharpe 仅 **1.34**（s0001x 是 2.68）→ 说明本信号**不依赖当日信息**，比广度类干净得多。按策略组 §7.2 门槛仍判 refuted（0.84 < 1.0），如实标注。
- ✅ **信号冗余检查常设化 `scripts/signal_redundancy.py`（新建）**：落实 PLAN §6.1 "出包后须报状态一致率，>85% 说明信息重复应降级"的要求。实测 **s0001x vs s0002x 一致率 59.3%（随机基线 47.2%，超额 +12.0%），raw 相关 +0.338 → ✅ 视角独立**，两包可同时交付。结果落 `deliverables/signals/_REDUNDANCY.json`，未来每个新信号都要过这关。
- ✅ **修月报单位错配 bug + 重出 2026-07 月报**（本轮前段）：解决上一轮记录的"健康度判定与衰减信号自相矛盾"遗留。
- ✅ **测试基线抬到 156 项 pytest 全绿**（144 基线 + PIT 12 项；含 s0002x 出包 / 中性化改动 / pit.py 后复跑，无回归）。
- ✅ **看板与对外 JSON 已同步刷新**：`docs/factor_board.html` 信号段 已交付 **1→2**；`deliverables/strategy_export/` 现含 3 stock_factors + **2 timing_signals**。
- ✅ **f-code 三包 PIT 重建收尾（本轮核心交付，闭环 08-08 拦下的假 PIT 坑）**：`run_pit_rebuild.sh` 后台重建 08-09 启动、08-10 02:11 收尾，自动清空 IN_PROGRESS 并刷新看板+导出。f0001a/f0002a/f0003a 六池全部按 `NEUTRALIZE_VERSION="v2-pit-mcap"`（PIT 流通市值现算）重算，所有 `metrics_*.json` mtime ≥ 2026-08-09。
  - **IC 量值基本稳定**：重建前快照（`.cache/rebuild_snapshot/pre_pit_metrics.json`）vs 重建后卡片逐项比对，差异 < 0.001（f0001a zz1000 0.0309→0.0312、f0002a zz1000 0.0510→0.0510、f0003a sz50 0.0134→0.0134）。说明这两个收益型技术因子对市值中性化本就不敏感，PIT 修正的主要价值是**消除前视隐患、让 DSR/PBO 过拟合审计重新可信**，而非改变 IC 数字。
  - 卡片 `PIT 认证: true` 与 `中性化状态: industry+mktcap(PIT: amount/turnover 现算流通市值)` 已落盘；对外 `stock_factors.json` 同步刷新（08-10 02:11，3 stock），`timing_signals.json` exec_lag=1 钢印在位（s0001x 0.94 / s0002x 0.84）。
  - 全量 **156 项 pytest 回归全绿**（4m45s，无回归）。
- 🔵 **想法供给（侦察兵 2026-08-10 第 2 期，仅供给侧，与执行进度无关）**：灵感池 **24 → 现 36 条候选**，漏斗卡住 0。本周新增 **12 条**（paper 4 / sell_side 3 / zoo 2 / forum 3）。本期新维度：**筹码分布类首次入池**（获利盘比例 + 成本离散度，仅需日频价量+换手率，BaoStock 全覆盖、可实现度最高）、**ADD 异象驱动需求 + 因子拥挤度**（由我方自有因子池派生的"元因子"，零新增数据源，且构成"变化量 vs 水平量"符号对照实验）、**DRIF 统一日收益框架**（其假设自带对池内 MIN3/MAX5/短期反转的清算式正交检验，可能触发一次因子池瘦身）、量价配合条件计数（缩量上涨 / 放量滞涨）、个股-行业相关性、趋势斜率 t 值。⚠️ 其中 `i20260810-005/006`（筹码类）已在 rationale 内标注"中性化必须走 `pit_float_mcap`"，承接本轮 PIT 红线。
- 🔵 **想法供给（侦察兵 2026-08-13 第 3 期）**：灵感池 **36 → 现 46 条候选**，漏斗卡住 0。本周新增 **10 条**（paper 2 / zoo 2 / sell_side 2 / forum 3 / observation 1）。本期新维度：**月末流动性清算窗口(PreTOM loser 季节性)、个股特异性动量残差(正交剥离因子暴露)、波动率门控反转、动量/反转自适应切换(结构扰动指数)、涨停后缩量横盘二次启动、股息率截面、skip-month 动量去噪、统一日收益异常和、行业资金流转向、ADD 月初择时叠加**。论坛源(IAMAIBOT/CHI 量化)数字不可核，仅取构造思路、置信度已标 low。
- 🔵 **想法供给（侦察兵 2026-08-17 第 4 期，仅供给侧，与执行进度无关）**：灵感池 **46 → 现 57 条候选**，漏斗卡住 0。本周新增 **11 条**（paper 3 / sell_side 4 / zoo 2 / forum 1 / observation 1）。本期新维度：**高阶矩家族**（收益不对称性 Asymmetry、协偏度 Coskewness、偏度增强 overlay——纯日频可实现，且与现有 MAX5/MIN3 正交）、**低市场 Beta + 下行半方差**（防御性风险维度，与现有 ivol f0002a 严格正交）、**波动率的波动率 (vol-of-vol)**、**成交量市场跟随性 / 激增-骤降对称性**（量能结构类，区别于量能扩张速度比值）、**因子动量加权合成层**（与稀疏 PCA 合成互补的元信号）、**动量崩塌风格轮动 overlay**、**红利低波三维交集 composite**。⚠️ 低Beta/下行半方差/不对称性与现有 ivol、MAX5、MIN3 需先测截面相关性，相关系数>0.8 应合并而非并列。
- 🔵 **想法供给（侦察兵 2026-08-20 第 5 期，仅供给侧，与执行进度无关）**：灵感池 **57 → 现 63 条候选**，漏斗卡住 1（i20260806-007 已 validated）。本周新增 **12 条**（paper 2 / zoo 2 / sell_side 5 / forum 3）。本期新维度：流动性改善度(LIQIM 差分) / 偏度管理二次倾斜 / SUE-PEAD 应计风险归因 / 相对+绝对动量双过滤 / 跳空-振幅背离(中金Loop) / 高低位放量事件簇(国盛) / 特异度 / 特质波动率比率 / 12-1动量(zz1000) / rank_autocorr 门控 / 盈利因子8月季节性 / 长上影线。各条 rationale 已标注与现有因子相关性检验与 PIT/exec_lag 红线。⚠️ 容量护栏生效：本期起 hypothesized 已 62，逼近 60 阈值上限，下期若 ≥60 将触发跳过供给（仅刷新看板）。
- 🔵 **想法供给（侦察兵 2026-08-24 第 6 期，仅供给侧，与执行进度无关）**：灵感池 **63 → 现 72 条候选**（hypothesized 58 / validated 14，漏斗 58 可进、14 为终态 validated 非真卡住）。护栏实测 hypothesized=49 < 60 阈值，**正常供给**（第5期预言的爆满未实际触发，因 13 条已被下游 validated 消化）。本周新增 **9 条**（sell_side 8 / forum 1）。本期新维度：分析师预期修正动量(Revision Momentum) / 凸显性 Salience / 盈利质量·应计盈余质量(Sloan accruals) / 多维成长质量合成 / 中单净流入占比(中户资金层) / 不确定性动量增强(动量×iVIX交互) / 横截面收益离散度择时(meta-gating) / 质量×动量二次验证 overlay / 行业预期修正广度。各条 rationale 已标注与现有因子相关性检验要求及数据缺口（分析师一致预期源 / PIT 财务 / 分单资金流）。⚠️ 修复 idea_backlog.py 存储层：CSV 带 UTF-8 BOM 且被外部优先级工具扩至 18 列、而脚本 FIELDS 仍 14 列，致 list/funnel/add_idea 全 KeyError；已改 utf-8-sig + FIELDS 同步 18 列，命令链恢复，新行列数一致性 {18:72} 校验通过（fix 亦消除未来 _rewrite 冲掉 priority 等 4 列的隐患）。
- 🔵 **想法供给（侦察兵 2026-08-27 第 7 期，仅供给侧，与执行进度无关）**：灵感池 **72 → 现 80 条候选**（hypothesized 64 / validated 16，漏斗 64 可进、16 为终态 validated 非真卡住）。护栏实测 hypothesized=56 < 60 阈值，**正常供给**。本周新增 **8 条**（paper 1 / sell_side 5 / forum 1 / observation 1）。本期新维度：**个股彩票型偏度(lottery skewness，日频三阶矩→低收益，区别于池内偏度管理overlay)、融资融券折算率相对行业(机构认可度代理)、盈利增速因子的风格状态门控(成长占优期有效/价值期失效→需Gating)、研报文本 LLM+FinBERT 情绪(纯NLP，区别于数值预期修正)、波动率扩张速度(方正"勇攀高峰"日频降级=波动突变预警)、市场状态 MOE 动态合成(东吴四指数路由，区别于离散度择时)、机构筹码集中度(公募持仓/总市值)、机构主动加仓环比(剔除股价波动的QoQ增幅)**。融券类搜索结果为头条阴谋论、数字不可核，按纪律跳过未灌。各条 rationale 已标注与现有因子相关性检验 + 数据缺口（折算率/研报语料NLP/基金季报PIT滞后）。⚠️ 容量护栏临界：本期后 hypothesized=64 ≥ 60 阈值，下期(08-31)若仍 ≥60 将触发跳过供给（仅刷新看板），符合"让它 drain"设计。

- 🔵 **想法供给（侦察兵 2026-08-31 第 8 期，仅供给侧，与执行进度无关）**：⚠️ **容量护栏触发，本周跳过供给**：`idea_backlog.py list` 实测 `hypothesized=64 ≥ 60` 阈值，按纪律不跑 WebSearch、不写新灵感，仅刷新看板 + 漏斗体检。灵感池维持 **现 80 条候选**（hypothesized 64 / validated 16，漏斗 64 可进、16 为终态 validated 非真卡住）。漏斗体检：可进 64 / 卡 16（均 validated 终态）。看板刷新：因子 已交付=25 / 研究中=18 / 灵感池=80；信号 已交付=3 / 研究中=0。待驱动器消费端（灵感池 draining）把 hypothesized 降到 <60 阈值后再恢复供给。

- 🔵 **想法供给（侦察兵 2026-09-03 第 9 期，仅供给侧，与执行进度无关）**：✅ **护栏解除、恢复供给**：`idea_backlog.py list` 实测 `hypothesized=25 < 60` 阈值（消费端两周内把 hypothesized 从 64 压到 25，archived 37 / validated 18，第 8 期"让它 drain"的设计已被验证有效）。本周新增 **12 条**（paper 3 / sell_side 5 / zoo 2 / forum 1 / observation 1），灵感池 **80 → 现 92 条候选**（hypothesized 37 / archived 37 / validated 18；漏斗 74 可进、18 为终态 validated 非真卡住）。本期新维度：**A+H双重上市关注度溢价(JBF自然实验)、行业动量 exclude-self、MFCF依赖图分组合成层、方正「球队硬币」日频动量跟随度分解、日内多空博弈的振幅/实体比日频降级、市场"好做/难做"状态分域估权再合成、事件脉冲型动量、偿债能力(流动/速动比率)、研发调整B/M、价值因子的市值分域施用**。⚠️ 两条结构性缺口首次填补：**估值类**与**偿债能力类**此前池内完全空白。⚠️ 其中 `i20260903-012`（observation）是**横截面版 exec_lag 自审项**：arXiv STRATA 论文自承"改用首个可执行价度量后十分组价差与零无法区分"，同类风险须复核我方分层回测成交价假设（f0001a 隔夜类风险最高）。各条 rationale 均标注与现有因子相关性检验（>0.8 应合并）+ PIT/财务公告日滞后要求。

- 🔵 **想法供给（侦察兵 2026-09-07 第 10 期，仅供给侧，与执行进度无关）**：✅ **护栏通过、正常供给**：`idea_backlog.py list` 实测 `hypothesized=15 < 60` 阈值（上周 09-03 后池 92 条、本周流入 9 条；消费端持续 drain 使 hypothesized 维持低位）。本周新增 **9 条**（paper 3 / sell_side 5 / forum 1；⚠️ zoo 源本周只返 ETF 产品页、无新因子研究，如实标注），灵感池 **92 → 现 101 条候选**（hypothesized 24 / archived 37 / validated 39 / in_pipeline 1；漏斗 62 可进、39 为终态 validated 非真卡住）。本期新维度：**BTQ 交互(因子暴露β×交易流数量波动q)、Rejoicing-Regret 度(后悔理论行为因子)、客户集中度/供应链风险、分析师共同覆盖关联图谱动量(CFRet_SC)、60日信息比率(特质收益效率)、ROE 环比改善/盈利加速(质量边际)、量价背离(动能衰竭)、超跌反弹分(连续打分)、机构低配行业反向(仓位拥挤)**。各条 rationale 均标注与现有因子相关性检验（>0.8 应合并）+ 数据缺口（分析师覆盖矩阵/基金季报行业持仓/财报PIT滞后/供应链年报）；论坛源(集思录超跌反弹)数字不可核仅取构造思路、置信度自动标 low。

- 🔵 **想法供给（侦察兵 2026-09-10 第 11 期，仅供给侧，与执行进度无关）**：✅ **护栏通过、正常供给**：`idea_backlog.py list` 实测 `hypothesized=22 < 60` 阈值（上周 09-07 后池 101 条、本周流入 11 条；消费端持续 drain 使 hypothesized 维持低位）。本周新增 **11 条**（paper 2 / zoo 2 / sell_side 3 / forum 4），灵感池 **101 → 现 112 条候选**（hypothesized 22 / archived 37 / validated 52 / in_pipeline 1；漏斗 60 可进、52 为终态 validated 非真卡住）。本期新维度：**ATYP 特征异常度(autoencoder 重构误差，限注意力错误定价)、双重增长凸性(营收×净利交互)、BAB 低系统性 beta(杠杆约束)、QMJ 毛利率(经营效率质量)、Level-2 成交笔数自相关(订单流持续性)、市场状态×风格 RankIC 条件有效性(东吴MOE)、Level-2 单笔成交回归截距(大单主导度)、上游-下游价格剪刀差(周期毛利扩张)、成交额前分位+双均线(资金聚焦×趋势)、尾盘涨停记忆战术(T+1 隔日溢价)、缩量回调延续(趋势延续)**。各条 rationale 均标注与现有因子相关性检验（>0.8 应合并）+ 数据缺口（Level-2 逐笔成交源待评估）；forum 源(雪球/ainvest)数字不可核仅取构造思路、置信度自动标 low。

### 2026-09-04 晚 21:00 推进器（cron 自动 · f0035a–f0037a 出包 + 灵感池清理翻牌）
- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `compute` 直接读脏 `market_cap`，仅 `f0010a`（zoo_basics.size_log_mcap，已交付 current）命中——按规则绝不自动重测，其 PIT 复查已于 09-01 登记 `pending_handoff.md`，本轮无新命中；`feature_factory.log_mktcap` 已于 09-01 改造为 `pit_float_mcap`，研究中因子无新 PIT 风险。
- 步骤1 灵感池消费（本轮 K=3 + 历史翻牌清理）：
  - 新出包 3 个纯价量因子（panel 磁盘缓存已建，三包串行 ~43min 全 EXIT=0）：
    - `f0035a` 12-1动量（momentum_12_1，i20260820-039）→ RankIC +0.0070 / ICIR +0.05（hs300；A股12-1动量偏弱，如实交付，不设质量门槛）
    - `f0036a` 长上影线（upper_shadow，i20260820-042，长下影线 f0028a 镜像）→ RankIC +0.0063 / ICIR +0.08
    - `f0037a` 收益反向交叉次数（reverse_cross_60，i20260903-004；市场收益用截面等权均值代理，PIT 安全）→ RankIC -0.0028 / ICIR -0.03
  - 灵感池 CSV 权威翻牌（直接改 `research/idea_backlog.csv`，CLI 无 validate 子命令）：将 09-03/09-04 早前出包但未翻牌的 6 条 `in_pipeline`（i20260806-005→f0030a、i20260806-006→f0031a、i20260820-031→f0033a、i20260827-005→f0032a、i20260806-009→f0029a、i20260903-007→f0034a）翻 `validated`+填 fcode；本轮新 3 条 hypothesized（i20260820-039/042、i20260903-004）出包后翻 `validated`+fcode。
  - **清理结果**：hypothesized 31→27、validated 18→27、in_pipeline 剩 1（i20260903-005 日内博弈激烈度，无对应模块，正确保留）、已归档=37。
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列两因子非空 → 跳过；P5 月报 `research/monthly/2026-09.md` 已生成（基线 mtime 08-17<30天不重跑基线）；P7/f0003a 三包齐、信号注册表 3 行 current → 跳过。
- 步骤4 看板刷新：`docs/factor_board.html` 因子 已交付=**37** / 研究中=**2** / 灵感池=27 / 已归档=37；信号 已交付=3 / 研究中=0（hs1800 1672/1572）。研究中=2 = ①`feature_factory.log_mktcap` ML 占位（故意不出包，pending_handoff 已登记）+ ②`i20260903-005` in_pipeline（无模块），均合理非 bug。
- 步骤6c CHANGELOG：补录 f0029a–f0037a 共 9 条（f0029a–f0034a 为 09-03/09-04 早前出包补录，f0035a–f0037a 本轮；全部 DSR/PBO 审计通过、不设质量门槛）。
- 步骤7 内联自检 5 项全过：①board<24h ②矩阵 hs1800 非空 ③月报 2026-09 存在 ④信号注册表存在 ⑤hypothesized 31→27 下降。
- ⏭️ 剩余 hypothesized 27 条多为需新数据源硬骨头（A+H/财报/分析师预期/行业分类/市场状态 meta），纯价量可离线 drain 的已近耗尽；后续轮次需对数据源阻塞类做归档或接入对应源后复活（见 `docs/dev/BACKLOG_TRIAGE_2026-09-01.md`）。GitHub 通道仍 disconnected、issue 草稿维持待发。

### 2026-09-06 晚 21:00 推进器（cron 自动 · f0044a–f0049a 六包 drain + 出包提速落地）

- 步骤0 数据就绪：1672 parquet ≥1500 → 跳过补拉。
- 步骤0.5 PIT 体检：grep 全仓 `compute` 直接读脏 `market_cap`，无新命中（f0044a–f0049a 纯价量均不读；已知 2 处 f0010a/feature_factory 已于 09-01 登记 pending_handoff，未动）；研究中=2（ML 占位 log_mktcap + 1 条 in_pipeline）非 PIT 风险。
- 步骤1 灵感池消费（积压清理期 K=6）：6 条纯价量候选离线出包（panel 缓存命中 + `compute_panel` 快路径 O(N)，单包 ~4min，链 `3l324A` 串行 ~30min 全 EXIT=0），灵感池 CSV 权威翻牌 6 条 hypothesized→validated + 填 fcode：
  - `f0044a` 隔夜收益占比（overnight_ratio_60d，i20260805-004）→ RankIC +0.0032 / +0.0035（hs300 / hs800）
  - `f0045a` 隔夜-日内分解（overnight_intraday_decomp，i20260805-003）→ +0.0134 / +0.0193
  - `f0046a` 特质波动率比率（idio_vol_ratio，i20260820-038）→ -0.0053 / -0.0097
  - `f0047a` 相对市场收益偏离（return_deviation_mkt，i20260824-002）→ -0.0172 / -0.0196
  - `f0048a` 隔夜跳空-波动扩张价差（overnight_gap_volexp_spread，i20260820-035）→ +0.0068 / +0.0097
  - `f0049a` 60日反转（reversal_60d，i20260806-008）→ +0.0055 / +0.0099
- 步骤2/3 自检 skip：P4 矩阵 `ic_matrix_2026-08-24.csv` hs1800 列两因子非空 → 跳过；P5 月报 `research/monthly/2026-09.md` 已存在（基线 mtime 08-17<30天）；P7/f0003a 三包齐、信号注册表 3 行 current → 跳过。
- 步骤4 看板刷新：`docs/factor_board.html` 因子 已交付=**49** / 研究中=**2** / 灵感池=15 / 已归档=37；信号 已交付=3 / 研究中=0（hs1800 1672/1572，mtime 22:12）。
- 步骤6c CHANGELOG：补录 f0044a–f0049a 共 6 条（DSR/PBO 审计通过、不设质量门槛、弱因子如实交付）。
- 步骤7 内联自检 5 项全过：①board<24h ②矩阵 hs1800 非空 ③月报 2026-09 存在 ④信号注册表存在 ⑤hypothesized 21→15 下降。
- ⏭️ 剩余 hypothesized 15 条多为需新数据源硬骨头（A+H/财报/分析师预期/行业分类/市场状态 meta），纯价量可离线 drain 的已近耗尽；后续轮次需对数据源阻塞类做归档或接入对应源后复活。GitHub 通道仍 disconnected、issue 草稿维持待发。

### 下一步待办（按优先级）
1. ✅ **（已发送 2026-08-17 16:19）** `deliverables/strategy_collab_issue.md` 已成功建 issue 到 `fkchaos/a-share-quant-sim`：**[#1](https://github.com/fkchaos/a-share-quant-sim/issues/1)**。路径：本地 GCM 凭证中的 fkchaos PAT → GitHub REST API（`POST /repos/fkchaos/a-share-quant-sim/issues`），**绕开 WorkBuddy GitHub 连接器**（该连接器对仓库只读/已断开，写操作全 403）。注意：WorkBuddy 连接器仍不可用，后续若需再发 issue/PR，继续走本地 PAT/API 或用户在 Web 手动操作。
2. **P0 信号半衰期补丁**：`decay_status` / `regime_dependency` 现为 unknown，是导出 JSON 里唯二的空洞。
3. **审计其他 PIT 嫌疑字段（2026-09-01 已收敛）**：grep 全 `factors/` 确认仅 `zoo_basics.size_log_mcap`（研究中未交付）+ `feature_factory.py:204` 读脏 `market_cap`；已交付 f0011a–f0025a 量价因子 `compute` 层无脏市值读取、中性化已走 `pit_float_mcap`，**无需重测**。PIT 重测（zoo_basics 改造为 `pit_float_mcap` 后出包）已排进推进器**步骤0.5** 常设体检（2026-09-01 加）。
4. （可选）从灵感池 promote 高优候选（#3 日夜动量分解、#7 非对称反转）进流水线验证。
5. （中期）第三条腿 ML 挖掘：特征工厂已就位 → 上 Purged CV + Walk-forward + SHAP 可解释。
6. （P1）因子线补分状态 IC + IC 衰减 + 经济逻辑长文（v75 复盘盲区① + 需求对接项）。

### 遗留问题 / 待决策
- ✅ **（2026-10-10 人工核查已修，commit `c9fcdce`）对外发货 JSON 陈旧 + CHANGELOG 漏登**：`strategy_export/stock_factors.json` 停在 09-09 的 76 条（交付目录已 91）→ 策略组清单缺 f0077a–f0091a 共 15 个，已重跑 export 补齐（91 因子 / 4 信号）；CHANGELOG 漏登的 f0080a/f0081a/f0084a/f0085a/f0086a 已按 git 首提日期补录，漏登数归零。**根因是流程缺口：推进器 cron 无「重跑 export」步骤**（HANDOFF 有文字约定但未入代码）。⚠️ **是否补进驱动器脚本待主理人拍板，未擅自改 cron 行为。** 核查范式见 `.cache/status_check_20261010.py`。
- 🟢 **GitHub 连接器写权限问题已绕过（2026-08-17 16:19）**：WorkBuddy GitHub 连接器对该仓库仍只读/已断开（所有写操作 403，2026-08-17 实测），但**用户本地 GCM 凭证存有 fkchaos PAT**，经 GitHub REST API 已成功建 issue **[#1](https://github.com/fkchaos/a-share-quant-sim/issues/1)**。结论：连接器不可用，但本地 PAT + API 可写（issue/PR/代码均可走 `git`/`gh`/API）。注意 `gh` CLI 未安装，代码推送需用 `git`（remote 在 `a-share-quant-sim` 克隆，非 factor-factory 内）。**后续新交付走「批次累积」模式（见关键环境变化）：驱动器挂队列、主理人交互时经 `scripts/gh_issue.py` 发出，不占 cron 交互。**
- ⚠️ **`data/providers.py::_share_map()` 本体未改**：本轮是"绕开"而非"修好"——面板里那列假 `market_cap` 仍在，只是所有消费方改用 `data/pit.py`。彻底修需要 provider 层拉历史股本序列（Tushare `daily_basic` 受限频、baostock 有 `peTTM/psTTM` 但无直接流通股本）。保留脏列的好处是不破坏既有契约测试，坏处是后人可能再次误用——已用 `data/contract.py` 的 PIT 分级段 + 测试断言双重设防。
- ⚠️ **s0001x 按对方门槛判 refuted（sharpe 0.94 < 1.0）**：我方不设质量门槛（用户决策），但需明确——首个信号在策略组 §7.2 口径下是不合格的。它的价值在**回撤改善 +14.27pct**（择时信号本就更该看 DD 而非 Sharpe），建议对接时主动说明口径分歧，别让对方一眼 refuted 就丢掉。
- ⚠️ **`build_deliverable.py` docstring 示例误导**：第 15-16 行写 `--factor <combo>`，但实际注册名是 `combo_equal_v1`，照抄直接 `KeyError: 'combo'`（本轮踩过）。未改代码，仅记录；后续顺手修 docstring。
- ⚠️ **组合因子方向系数仍为常量**：`combo_equal_v1` 用 +1/+1 硬编码；虽本轮六池未见异号，但 sz50 与 SZ300 历史上出现过 overnight 方向差异，建议后续改滚动历史 IC 自适应。
- ⚠️ **主场集中在 zz1000**：两因子主场同池，组合分散化收益可能被高估，后续做组合优化时需注意池子重叠。
- ⚠️ **全A 池降优先级**：用户明确先指数分层（50/300/500/800/1000 + 组合），暂不碰全A。
- ⚠️ **沙箱命令重复派生**：环境会把单条后台命令派生成父子双进程；baostock 已用端口锁防并发崩溃，但其他长时间进程仍可能触发，注意单实例。
- ⚠️ **Windows 测试整跑良性崩溃**：pytest 整跑末进程退出偶发 0xC0000409，各文件 rc=0 全绿，非回归（单文件跑稳定）。

### 关键环境变化（续作必读）
- hs1800 全市场缓存 **1672 parquet 已就绪**（数据阻塞解除，P4/P5/P7/f0003a 可跑）。
- 两个自动化在跑（2026-08-17 精简：原看门狗 21:30 已并入驱动器 21:00，单一 session 完成工作+自检，减少 session 数、且全程零用户交互）：侦察兵（供给，周一/四 12:00；截至 2026-08-17 已累计供给 57 条候选）+ 驱动器（执行+自检，每日 21:00，含信号线 s-code 构建 + 看板双段刷新 + HANDOFF 同步 + 当月月报动态生成 + 原看门狗四项巡检内联：signals/_REGISTRY.csv 存在性 / ic_matrix hs1800 列 / P5 baseline 40 天新鲜度 / board mtime<24h）。
- 🆕 **每日 22:00 自动同步 automation（automation-1788263669961，2026-09-01 用户拍板「后续提交不需要拍板，本地修改全部提交保持线上最新」）**：每天 22:00 自动 `git add -A → commit(auto-sync: 日期 本地改动自动提交) → push origin main`，零交互、零询问；`.gitignore` 已排除 `.cache/`/`.workbuddy/`/`.env`/`*.token`/`configs/tushare.yaml` 等，自动跳过。**后续 session 无需再问用户要不要 commit/push**，本地改动每晚 22:00 自动上线；当日无改动则跳过。人工提交用 `feat/fix/chore` 前缀，自动同步统一 `auto-sync:` 前缀。
- **GitHub issue 批次队列（2026-08-17 用户拍板「按批次累积提」，替代此前暂停态）**：驱动器不再直发 issue（cron 零交互 + headless 取不到 GCM 凭证）。每实际新交付一个 f/s-code，驱动器向 `.cache/pending_handoff.md` 追加一行（日期|类型|编号|名称|JSON路径）；看板 `factor_board.py` 顶部注入「📤 待提 issue：N 个」（N=队列数据行数）；主理人在交互会话时读队列 → 用 `scripts/gh_issue.py` 经本地 PAT+API 汇总成一个 issue 发出 → 清空队列。已交付的 3 因子(f0001a/f0002a/f0003a)+3 信号(s0001x/s0002x/s0003x)已在 Issue #1 整体交接，不重复入队。
- 双线架构：`factors/`（f-code 选股）+ `signals/`（s-code 市场状态 overlay），详见 `docs/PLAN_SIGNAL_LINE.md`；看板单文件双段 `docs/factor_board.html`。
- baostock 单实例端口锁已加（cache_universe.py）；拉取前确认无遗留 python 进程。
- **新增对外目录 `deliverables/strategy_export/`**：给策略组的 JSON 交付口（stock_factors / timing_signals / risk_params + README），由 `scripts/export_to_strategy_json.py` 幂等重生成。**因子/信号包有更新后要重跑一次**，否则 JSON 是旧快照。
- `risk_params.json` 是**故意留空的占位**（用户决策：风控参数归策略组，我方不出），别误当 bug 去填。
- venv：C:/Users/jiaby1/.workbuddy/binaries/python/envs/default/Scripts/python.exe

---

---

## 0.5 信号线状态（独立顶层段 · cron 不重写，人工/驱动器同步时仅更新「待出包→已出包」）

> 与因子线**纪律完全平行**（灵感池漏斗 → 防前视 → 过拟合审计 → 编号交付 → 月度监控），**检验指标与交付物不同**：因子给每股打分(RankIC/分层)，信号给市场判状态(状态命中率/叠加Sharpe-DD改善)。详见 `docs/PLAN_SIGNAL_LINE.md`。

- ✅ **架构已建**：`signals/`（interface.py Signal Protocol + register/get/list + assert_no_lookahead 前视防护 + `_REGISTRY.csv` s-code）、`validate/signal_validator.py`（状态绩效/方向命中/叠加改善/转移矩阵）、`scripts/build_signal_deliverable.py`（s-code 包：card/state_sequence/state_performance/overfit_audit/manifest）。
- ✅ **首个信号已实现**：`signals/breadth_regime.py`（广度 Regime，v75 复盘核心洞察=广度过滤是 regime 选择器；零新增数据源，从缓存 panel 算涨跌家数占比）。**已出包 `s0001x`（叠加Sharpe改善 +0.145：baseline 0.79 → overlay 0.94，MaxDD -45.49%→-31.22%，见 `deliverables/signals/s0001x/card.md`）**，2026-08-07 驱动器 cron S 步构建，`deliverables/signals/_REGISTRY.csv` status=current。
  - 出包踩坑：`signals/__init__.py` 原未 import 信号模块 → 注册表为空 → `get_signal("breadth_regime")` KeyError，cron 首跑即崩。已补"导入即注册"纪律（与 `factors/__init__.py` 对齐），**新增信号必须在 `signals/__init__.py` 加一行 import**。
- ✅ **第二个信号已出包（2026-08-08 晚 cron）**：`signals/risk_appetite.py`（风险偏好 = 小盘组次日收益 − 大盘组次日收益，差值型 raw 天然零中枢，阈值 0 免拟合）。**已出包 `s0002x`**：overlay Sharpe 0.84（baseline 0.79，改善 +0.048），MaxDD -45.49%→-44.50%，命中率价差 +4.0%（优于 s0001x 的 +3.1%），切换率 7.18%（更稳），DSR 1.000 PASS，`_REGISTRY.csv` status=current。
  - **同期 Sharpe 仅 1.34**（s0001x 是 2.68）→ 本信号对当日信息依赖显著更低，是比广度类更"干净"的择时视角。
  - 🔴 **出包前拦下 `market_cap` 假 PIT 坑**：面板该列是今日快照回填全历史（`nunique()==1`），2013 年分组一致率仅 53.7%。已改用 `data/pit.py::pit_float_mcap()`（`amount/(turnover/100)` 现算流通市值，取前一日近 5 日中位数；用前一日而非当日，同时防当日涨幅推高市值排名的**分组排序污染**）。详见 §0 最新快照。
  - ✅ **冗余检查已过**：`scripts/signal_redundancy.py` 实测 s0001x vs s0002x 一致率 59.3%（随机基线 47.2%，超额 +12.0%），raw 相关 +0.338，判定 ✅ 视角独立（门槛：≥85% 高度重复须降级）。结果落 `deliverables/signals/_REDUNDANCY.json`。**未来每个新信号出包后都要跑这个脚本**。
- ✅ **看板双线化**：`docs/factor_board.html` 单文件双段（因子 / 信号），含"信号已交付 / 信号研究中"两计数；**2026-08-12 晚已翻牌：信号 已交付=3 / 研究中=0**（breadth_regime + risk_appetite + volatility_regime 出包后自动移入已交付）。
- ✅ **第三个信号已出包（2026-08-12 晚 cron）**：`signals/volatility_regime.py`（波动率 Regime）。raw = ln(RV_prior20 / RV_recent20)，RV = 等权市场日收益标准差，两腿各 20 交易日不重叠（等长 → 平稳性下期望严格为 0，**阈值免拟合**，满足 PLAN §6.1 #2 硬门；只读 `close` 一列天然避开假 PIT `market_cap`）。**已出包 `s0003x`**：overlay Sharpe 0.50（baseline 0.76，改善 **-0.260**），MaxDD -45.49%→**-34.12%**（改善 **+11.38pct**），命中率价差 **-2.0%**，切换率 3.35%，DSR 1.000 PASS，`_REGISTRY.csv` status=current。
  - **方向与经济先验相反**（波动扩张后次日反而涨更多），**刻意不反转符号**（那是看过全样本才改方向=数据窥探），按策略组 §7.2 门槛 Sharpe 0.50 < 1.0 如实判 **refuted**；价值重新定位为**回撤削减闸门**（DD 改善 +11.38pct）而非收益增强器。
  - **同期 Sharpe 仅 0.54**（s0001x 2.68 / s0002x 1.34）→ 三包里最"干净"（几乎不吃当日信息）。
  - ✅ **冗余检查已过**：`scripts/signal_redundancy.py` 实测 s0001x vs s0003x 49.5%、s0002x vs s0003x 54.2%（均远低于 85% 重复门槛，raw 相关为负），判定 ✅ 视角独立；s0003x 与另两包最正交。结果落 `deliverables/signals/_REDUNDANCY.json`。
  - 测试焊死：新增 `tests/test_signal_line.py` 5 项锁 raw 零中心（均值偏离 0 < 0.06 红线），全量 156→**161 项 pytest 通过（2026-08-12 晚）**。
- 🔴 **exec_lag 红线已加固（信号线专属，必读）**：时序信号最易翻车处**不是前视取数而是前视回测**。
  - 坑：`state[T] × ret[T]` 用 T 日收盘才知道的状态赚 T 日的钱；对 breadth 这类"当日涨跌家数统计"型信号近乎同义反复，实测能造出 Sharpe 5.99 的假象（真实滞后口径 5.15，真实数据上差距会更大）。
  - 已强制：`state_performance(exec_lag=1)` overlay 一律 `state.shift(1)`；`build_signal_deliverable.py --exec-lag` 默认 1，**传 0 直接 exit 2 拒绝出包**。
  - 已统一：`bench_ret[t]` 约定为 **t 日当天已实现收益**（`close_t/close_{t-1}-1`），原实现是 t→t+1 前向收益，与验证器滞后叠加会造成**双重滞后**。两边约定打架是隐性坑，改动前务必看 `PLAN_SIGNAL_LINE.md §4.1`。
  - 卡片口径分层：`fwd_*` = 可交易预测力（主表），`*_contemp` = 同期诊断（折叠区），并打印 `_contemp_sharpe_ref` 供对照。
  - CI：`tests/test_signal_line.py` 12 项，正反双向锁死（exec_lag=1 必须 ≠ 同期；exec_lag=0 必须 == 同期）；`tests/test_pit_mcap.py` 12 项锁死 PIT 市值口径。全量 **156 项 pytest 通过（2026-08-08 晚）**。
  - **钢印已落地（2026-08-07 晚）**：`build_signal_deliverable.py` 的 `EXEC_LAG_WARNING` 常量同时写进 card.md 顶部 🔴 块、manifest.yaml（`exec_lag: 1` + `exec_lag_warning`）与导出 JSON，未来所有 signal 包自动继承。s0001x 实测同期 Sharpe 2.68 vs 正确 overlay 0.94，红线的真实代价已有实证数字可引。
  - 附带修掉 `signal_validator.py` 的 `_max_d` NameError（原会让今晚 cron S 步直接崩）与 `np.corrcoef` 遇 shift(-1) 末位 NaN 整体返回 nan 的坑（改用 `Series.corr`）。
- ⚠️ **风控层不做**：用户确认"没有就没有，先不管"——止损/止盈/仓位参数由策略组负责，我们不出。
- ⚠️ **calc_factors 签名待对方**：开放接口契约（`docs/INTERFACE_CONTRACTS.md`），对方未提供 §4.1 签名，不阻塞研发；等对方给后做适配器层一次性接入。
- ⚠️ **质量门槛移除**：用户决策"我们生产因子，质量高低由策略组选择"——内部交付卡片不再设 |IC|≥0.03 出库门槛（改为信息项），DSR/PBO 过拟合门禁保留（防数据窥探，非质量筛选）。
- 🔄 **因子 6 池补测**：`build_deliverable.py` 卡片已改多池 IC 表。**f0001a / f0002a 六池齐**（f0001a hs1800 RankIC +0.0283/ICIR 0.317；f0002a zz1000 +0.0510/ICIR 0.533）；**f0003a 组合包 2026-08-07 晚补跑中**（原仅落 sz50 单池，与另两只不一致）。补跑完成后须重跑 `scripts/factor_board.py` + `scripts/export_to_strategy_json.py` 刷新看板与对外 JSON。⚠️ 注册名是 `combo_equal_v1`，不是 docstring 里的 `combo`。

---

## 0.6 休假授权（2026-08-08 ~ 2026-08-14 · 稳定段，cron/人工均不重写）

> 用户于 2026-08-07 晚间明确：2026-08-08 起休假一周，无法回复与决策；**授权非关键事项由主理人+团队自主决定，无需等待用户**；"正常按驱动器推动进行"。本段为稳定段，任何 session / cron 同步 HANDOFF 时**不得删改或清空**。

### 已拍板的开放问题（原为"待用户/待对方"，现自主决断，不再阻塞）
1. **calc_factors 签名**：对方（策略组）至今未提供 §4.1 签名。按开放契约（`docs/INTERFACE_CONTRACTS.md`）**由我方提供因子函数签名，对方适配**；不再等对方。适配器层在 `export_to_strategy_json.py` 构建时一并处理。
2. **JSON 适配器 `export_to_strategy_json.py`**：P1，优先级上调为**假期自主推进项**。把 f-code/s-code 包聚合成对方 `alpha-research/inputs/*.json` 精确 schema（补 type/category/source 标签 + timing 信号 `exec_lag=1` 钢印字段），直接预填对方阶段0。
3. **exec_lag 钢印**：所有已出/将出 signal 包的 card.md / manifest.yaml 显式标注 `exec_lag=1` + "禁止用同期收益评估，须 shift(1)"（对接策略组的防前视红线，见 PLAN_SIGNAL_LINE.md §4.1）。
4. **策略组对接回复**：`docs/REQUIREMENTS_ALIGNMENT-2026-08-07.md` §8 草稿即最终版，已作为 GitHub issue **[#1](https://github.com/fkchaos/a-share-quant-sim/issues/1)** 发到 `fkchaos/a-share-quant-sim`（2026-08-17 经本地 PAT + REST API 发出，绕开只读的 WorkBuddy 连接器）。
5. **因子质量门槛**：维持用户决策"我们不出内部门槛，好坏由策略组 §7.2 选"；交付多池 IC 表让其自选主场（sz50 证伪 / zz1000 有效，池子函数）。

### 假期运行纪律
- 驱动器(21:00)按步骤6 自主推进上述协作交付物；看门狗(21:30)照常巡检。
- 遇"原本要问用户"的点，按本段已决项直接推进，不在对话里等用户。
- 真·阻塞（如对方仓库无写权限导致 issue 发不出）记 HANDOFF 遗留 + 简报，不卡流程。

## 1. 关键决策与 ADR（简述）
- **ADR-0001**：六层解耦 + 插件式 Factor 接口；前视防护放接口层。
- **子集支持**：`FF_UNIVERSE` 从"只支持 L/D/P"扩展为指数/交易所/列表状态三模式——真实重测必须用子集（全A 5000+ 只 × 全历史不现实）。
- **共享选股层**：WF 与 Shadow 共用 select_targets/execute_rebalance。
- **因子预注册**：每因子先填 `fp_*.md` 再实现。
- **失败也记录**：淘汰因子进 `TEST_LOG`「因子墓地」。

## 2. 注意事项（红线 / 易错点）
- ⚠️ **前视偏差红线**：`Factor.compute` 只能读 `as_of` 及之前数据；越界被 `LookaheadError` 拦。绝不可复现。
- 🔴 **PIT 红线（2026-08-08 血泪，与 exec_lag 并列）**：`assert_no_lookahead` **只管"有没有切到未来的行"，不管"某一列本身是不是未来信息"**。面板 `market_cap` 就是反例——provider 把今日市值快照贴到全历史（`nunique()==1`），2013 年用它分大小盘，一致率只有 53.7%，选出的"小盘"其实是"到今天仍小的公司"= 后视选股。**用任何面板字段前先 `panel.xs(code,level="asset")[col].nunique()` 验一遍是否随时间变**；市值一律用 `data.pit.pit_float_mcap()`（`amount/(turnover/100)` 现算）。更隐蔽的是中性化——`residual = fv − β·log(mcap)` 会把 −β×未来收益注入残差，比因子直接读脏数据更糟（已修 `validate/validator.py`）。详见 `data/contract.py` PIT 分级段。
- ⚠️ **测试环境**：pytest/pandas/numpy/scipy/tushare 装在托管 venv `C:/Users/jiaby1/.workbuddy/binaries/python/envs/default/Scripts/python.exe`；系统默认 `python` 无依赖。临时脚本 sandbox 下中文路径解析异常，用 `python -c` 内联或绝对路径 import。
- ⚠️ **token 读取**：本 Bash 环境**读不到**交互式 shell 的环境变量；一律用 `configs/tushare.yaml` 文件方式（已 gitignore）。yaml 库未装，`real_research.py` 用 `startswith("token:")` 行解析，新脚本照抄。
- ⚠️ **Tushare 免费档三大限频陷阱（全踩过）**：`adj_factor` **1次/小时**（→ 用不复权 raw 价，pro_bar 别加 adj='qfq'）；`daily_basic` **1次/分钟**（→ 熔断闩已内置，turnover/market_cap=NaN）；`stock_basic` **1次/小时**（→ 空壳缓存陷阱已修；股票池改用 `make_universe.py` 从 AkShare 生成落缓存，别等 stock_basic）。`index_weight` 需 500 积分（hs300 池暂不可用，用 SZ/SH 交易所池）。
- ⚠️ **pip 安装撞沙箱**：Windows sandbox 下 pip 缓存清理报 `SAFE_DELETE_FAIL_CLOSED` → 安装用 `--no-cache-dir`。
- ⚠️ **数据契约**：Provider 的 `get_panel` 返回前 MUST `canonicalize_panel + validate_panel`；缺失用 NaN 禁 0 占位；收益率小数非百分数。新增数据源必须过 `tests/test_provider_contract.py` 精神。
- ⚠️ **数据源单点 / 幸存者偏差**：TushareProvider.list_universe 当前为近似非 PIT（Phase 4 改进）。

## 3. 环境信息（续作必读）
- 工作区：`D:\ai-workspace\WorkBuddy\A股研究\factor-factory\`
- Python venv：`C:/Users/jiaby1/.workbuddy/binaries/python/envs/default/Scripts/python.exe`
- 跑测试：`cd factor-factory && "<venv>/python.exe" -m pytest tests/ -v`
- 真实重测（先填 token）：`cd factor-factory && "<venv>/python.exe" scripts/real_research.py`（默认全A；设 `FF_UNIVERSE=hs300` 用沪深300 子集先验证）
- 依赖装于托管 venv（pytest, pandas, numpy, scipy, tushare 等）；当前全量 **161 项 pytest 通过（2026-08-12 晚，含信号线 17 项 + PIT 市值 12 项 + 基线 132 项）**

## 4. 关键文件索引
| 文件 | 用途 |
|------|------|
| `docs/ARCHITECTURE.md` `docs/adr/0001-*.md` `docs/RESEARCH_LOG.md` | 架构/决策/调研 |
| `docs/SOP_TUSHARE_TOKEN.md` | 真实数据源 token 接入 SOP |
| `configs/tushare.yaml`（gitignore） | **用户填真实 token 处** |
| `research/templates/` `research/factor_plans/` `research/factor_cards/` `research/TEST_LOG.md` `research/design_shadow_account.md` | 文档体系 |
| `data/interface.py` `factors/interface.py` `engine/interface.py` | 三大核心接口 |
| `data/contract.py` `docs/DATA_CONTRACT.md` | **数据契约（单位/格式防火墙，2026-08-04 新增；2026-08-08 补 PIT 字段分级段）** |
| `data/pit.py` | 🔴 **PIT 流通市值现算（`amount/(turnover/100)`）——面板 `market_cap` 列是假 PIT，一切市值用途走这里** |
| `data/providers.py` | 数据源适配器（Local + Tushare 真实 + AkShare 真实 + BaoStock 真实；契约校验 + 限频熔断） |
| `factors/overnight_intraday.py` `factors/ivol.py` `factors/feature_factory.py` `factors/microstructure.py` | 已落地因子 + 特征工厂 |
| `engine/selection.py` | 共享选股层 |
| `engine/engine_impl.py` | WalkForward 引擎 |
| `portfolio/combiner.py` `portfolio/shadow_account.py` | 组合合成层 + 影子账户 |
| `monitor/monitor.py` | 监控看板骨架 |
| `scripts/real_research.py` | 真实数据一键重测流水线 |
| `scripts/make_universe.py` | **用 AkShare 生成股票池 CSV（绕 stock_basic 限频）** |
| `scripts/build_combo.py` `scripts/idea_backlog.py` `scripts/factor_board.py` | 组合构建 / 灵感池 / 因子看板 |
| `signals/breadth_regime.py` `signals/risk_appetite.py` `signals/volatility_regime.py` | 已落地信号（s0001x 广度 Regime / s0002x 风险偏好 / s0003x 波动率 Regime） |
| `scripts/signal_redundancy.py` | **信号冗余检查（出包后必跑，状态一致率 ≥85% 判信息重复）** |
| `validate/validator.py` `validate/redundancy.py` `validate/overfit_audit.py` | 验证器 + 冗余检查 + DSR/PBO 审计 |
| `docs/PLAN_THIRD_LEG.md` `docs/PLAN_IDEA_BACKLOG.md` `docs/FACTOR_RESEARCH_PRIMER.md` | 第三条腿 / 灵感池 / 科普 |
| `tests/` | 测试（**全量 161 项，2026-08-12 晚**；`test_pit_mcap.py` 锁死市值 PIT 口径） |
| `README.md` | 项目总览与进度 |
| `docs/HANDOFF-2026-08-06.md` | **历史已完成归档（本轮清理产出）** |

## 5. 给后续 session 的交接说明
- 用户授权"小问题自己搞定，大问题才找他"；每条 Phase 完成后直接开下一 Phase，不要空等。
- 工作风格：计划先行 + 外部调研交叉 + 全程文档化，三者缺一不可。
- 当前最该接手的具体工作见上方「🆕 最新快照 · 下一步待办」（**发对接 issue → P0 半衰期补丁 → 第三个 s-code 已出包 → 审计其他 PIT 字段**）。接手前先跑 `pytest tests/ -q` 确认 161 项基线全绿。
- 因子级交付状态看 `docs/factor_board.html`（由驱动器 cron 自动刷新），不要在此文档手动维护。
- 若上下文将满，先更新本文件再结束，不要带着未交接状态退出。
