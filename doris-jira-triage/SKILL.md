---
name: doris-jira-triage
description: >-
  Classify and triage Apache Doris Jira issues and bugs across four orthogonal
  dimensions (business severity, production trigger likelihood, customer/scenario
  blast radius, and recoverability/workaround), apply non-negotiable database
  guardrails, and produce actionable fix recommendations (whether to fix,
  immediate mitigation, code fix approach, Master vs maintenance branch policy,
  and verification/recovery requirements). Use when triaging Doris Jira tickets,
  evaluating bug priority (P0-P3 / WONT_FIX / NEED_INFO), deciding whether and
  how to fix or backport a Doris defect, or reviewing bug severity assessments.
  适用于对 Doris Jira 问题/Bug 做分级分类、判断严重程度与影响面、决策是否修复、给出具体修复意见与分支/止血策略。
---

# Doris Jira Triage & Fix Advisor

## 目标

对 Apache Doris（含内表、湖仓外表、存算分离等形态）的 Jira 工单做**有证据支撑、维度解耦**的分级分类，并输出**可工程落地的修复意见**——不仅判断“修不修（`P0`–`P3` / `WONT_FIX` / `NEED_INFO`）”，还要给出“怎么止血、怎么修代码、合到哪些分支、如何验证与恢复”。

## 必读参考（按需渐进加载）

1. [references/rubric-and-anchors.md](./references/rubric-and-anchors.md) — 四维评估细则、Doris 各子系统判定锚点、常见默认/非默认配置与 `NEED_INFO` 最小信息清单。
2. [references/fix-strategy-guide.md](./references/fix-strategy-guide.md) — 修复意见生成指南：止血优先原则、Master 与维护分支双轨策略、5 类高频 Doris 缺陷的专项修复检查表、风险评估。
3. [references/examples.md](./references/examples.md) — 6 个覆盖全等级的 Doris Jira 分级与修复意见示例（含标准 JSON 输出示例）。

---

## 执行流程

### Step 0：取证与前置分流（Pre-Triage）

1. **收集事实**：
   - 若只提供 Jira Key（如 `DORIS-10001` / `CIR-10001`），优先通过已安装的 `jira` 或 `jira-watch` 技能获取工单描述、评论、版本字段、堆栈与附件。
   - 若堆栈中包含真实 BE/FE commit ID，以 commit 反查到的版本为准，不盲信手填版本字段。
   - 若本地可访问 Doris 源码，优先做**定向代码核实**（确认触发路径是否默认开启、是否存在 FE/BE Config 或 Session Variable 可规避、改动影响半径）；在结论中明确区分**已核实代码事实**与**工单自述假设**。
2. **前置分流**（仅前 3 类进入四维评分）：
   - `BUG`：功能、正确性、稳定性、兼容性缺陷 → 进入 Step 1。
   - `REGRESSION`：版本升级后出现的退化（旧版正常、新版异常） → 进入 Step 1，并打上回归标记。
   - `PERFORMANCE`：显著性能退化、资源暴涨或计划劣化 → 进入 Step 1。
   - `NEED_INFO`：缺少版本、现象、复现条件或堆栈/日志，无法判断严重度或影响面 → **停止打分**，按 `references/rubric-and-anchors.md` 输出精准追问清单，禁止臆测优先级。
   - `FEATURE` / `MISUSE` / `DUPLICATE`：纯新需求、用户误配置/误用、已知重复单 → 不套 Bug 评分卡，直接给出路由/关闭/文档或关联建议。

---

### Step 1：四维独立评估

必须对四个正交维度分别评级，且**每一维都必须附带可核查证据（`evidence`）**。严禁把“覆盖面广度”与“可恢复/规避性”混在一起打分。完整 Doris 模块锚点见 `references/rubric-and-anchors.md`。

| 维度 | 等级 | 判定核心 |
| :--- | :--- | :--- |
| **1. 业务严重度** (`Severity`) | `S0` 致命/数据级<br>`S1` 严重/服务级<br>`S2` 一般/降级<br>`S3` 轻微/体验 | **S0**：静默错误结果（Wrong Result）、数据丢失/损坏、元数据不可恢复、升级阻断核心导入/查询。<br>**S1**：BE Core Dump / FE OOM / 死锁 Hang、主流导入或查询明确报错不可用、升级兼容破坏导致存量业务失败。<br>**S2**：非核心功能报错、明显性能退化但未拖垮集群、重试可恢复。<br>**S3**：报错信息不清晰、日志噪音、文档或格式瑕疵。 |
| **2. 生产触发概率** (`Likelihood`) | `L3` 高概率<br>`L2` 中概率<br>`L1` 低概率 | **L3**：默认配置 + 常规高频主链路操作（建表、标准导入、常用 SQL、正常 Compaction、常规升级）即可稳定或高频触发。<br>**L2**：需要常见业务特征或常用配置组合（高并发、常见复杂类型、MoW/Unique、常用优化开关、主流湖仓外表）。<br>**L1**：极罕见并发竞态、极端畸形 SQL/数据、冷门或实验性配置、仅压测/故障注入复现。 |
| **3. 客户与场景覆盖面** (`Blast Radius`) | `B3` 全局普适<br>`B2` 主流细分<br>`B1` 长尾极窄 | **B3**：绝大多数标准部署的 Doris 集群/通用 OLAP 核心链路都会命中。<br>**B2**：影响某一类典型客户群（Cloud 存算分离、Iceberg/Hive/Paimon 湖仓、Flink/Spark 写入、CCR 等）。<br>**B1**：已废弃（Deprecated）特性、实验性 Feature、冷门插件或单一客户定制环境。 |
| **4. 可恢复与规避能力** (`Recoverability`) | `W0` 无规避/不可恢复<br>`W1` 高成本缓解<br>`W2` 低成本规避/自愈 | **W0**：数据/元数据已损坏难恢复，或核心路径必经且无配置/SQL 手段绕过，只能等补丁或回滚。<br>**W1**：可恢复/绕过但代价大（需重启/切主、人工修 Tablet、大改业务 SQL、关闭关键能力导致性能断崖）。<br>**W2**：调单个 FE/BE Config 或 Session Variable 即可一键绕过（如禁用某优化规则）、简单 SQL 改写或系统自动重试自愈。 |

---

### Step 2：硬性红线兜底（Non-Negotiable Guardrails）

在查决策矩阵之前，必须先检查以下不可违背的红线。**禁止用简单加权求和覆盖红线。**

1. **红线 A（数据安全与静默错数地板）**：凡涉及「数据丢失 / 数据或元数据损坏 / 静默返回错误结果（Wrong Result）」，无论触发概率与覆盖面多低，严重度强制 `S0`，最终优先级**不得低于 `P1`**；若同时满足 `L ≥ L2` 或 `B ≥ B2`，直接升级为 **`P0`**。
2. **红线 B（版本升级回归加权）**：明确属于版本升级导致的 `REGRESSION`（老版本正常，升级后导入/查询报错、不兼容或性能断崖），最终优先级在矩阵基础结果上**自动上调一档**（最高至 `P0`）。
3. **红线 C（安全不确定性保护）**：若证据不足以排除“静默错数”或“数据损坏”，禁止降级为 `P3` 或 `WONT_FIX`，必须标记 `needs_human_review: true` 并列出待核查点。
4. **红线 D（不盲从工单自标与机器人初评）**：提单人填写的 Blocker/Critical 或值班机器人（如 aibot）的结论只能作为待核查线索，不能替代四维锚点与源码/日志证据。

---

### Step 3：优先级与“是否修复”决策矩阵

| 最终等级 | 典型判定组合（叠加红线后） | 是否修复 | 默认处置定位 |
| :--- | :--- | :--- | :--- |
| **`P0`** | • `S0` + (`L ≥ L2` 或 `B ≥ B2`)<br>• `S1` + `L3` + `B3` + `W0`<br>• 命中红线 B 升至 `P0` | **必须立即修复** | 最高优阻断，立刻止血 + 紧急 Hotfix / 全活跃分支 Backport |
| **`P1`** | • `S0` + `L1` + `B1`（红线 A 兜底）<br>• `S1` + (`L ≥ L2` 且 `B ≥ B2`)<br>• `S1` + `W0/W1` | **当前版本必修** | 纳入当前迭代必修；若有 `W2` 先给 Workaround 止血再稳妥合入，随活跃 LTS 下个小版本发布 |
| **`P2`** | • `S1` + `L1` + `W2`<br>• `S2` + (`L ≥ L2` 且 `B ≥ B2`) | **纳入排期修复** | Master / 下一个 Minor 版本根因修复；老维护分支仅在改动极小且零回归风险时选择性 Backport |
| **`P3`** | • `S2` + `L1` + `B1`<br>• 所有 `S3` | **暂缓 / 按需修** | 放入 Backlog 或顺带重构清理；**不建议**向老维护分支 Backport |
| **`WONT_FIX`** | • 已废弃特性 / 极端非标准用法 + `B1` + `W2`<br>• 修复引入的回归风险远大于问题本身收益 | **不修代码** | 明确说明原因，提供替代方案/Workaround、报错提示优化或文档限制说明 |

---

### Step 4：生成工程可落地的“修复意见”

每条进入四维评估的工单，都必须给出以下 5 项具体修复意见（详细决策树见 `references/fix-strategy-guide.md`）：

1. **立即止血方案（`immediate_mitigation`）**：
   - 若为 `W2`，先给出**可直接执行的配置项 / Session Variable / SQL 改写**（未核实源码时明确标注“待核实配置名”），避免仓促上高风险补丁。
   - 若为 `W0` 且在持续造成破坏，明确止血动作（暂停相关任务、回滚版本、拦截问题 SQL/导入、加防御开关）。
2. **代码修复方式（`code_fix_approach`）**：明确选择并解释具体思路：
   - `FAIL_FAST_PLUS_ROOT_CAUSE`：静默错数或损坏风险场景，老分支优先快速拦截/报错止血（Fail-Fast），Master 彻底修复根因。
   - `MINIMAL_SAFE_PATCH`：最小侵入式安全补丁（适合老维护分支/紧急 Hotfix，严控改动半径）。
   - `ROOT_CAUSE_FIX`：状态机、优化器、锁或生命周期层面的彻底治理。
   - `COMPAT_GUARD_OR_PRECHECK`：升级与兼容性问题，提供兼容配置开关或升级前置校验，避免强迫存量业务大改。
   - `ERROR_MSG_OR_DOC_ONLY`：不改核心逻辑，仅完善报错信息、限制校验或文档。
3. **分支与发布策略（`branch_policy`）**：
   - 严格区分 **Master（求根治）** 与 **活跃维护分支 / LTS（求稳、防回归）**。
   - 明确取值：`HOTFIX_ALL_ACTIVE` / `BACKPORT_NEXT_PATCH` / `MASTER_ONLY` / `NONE`。
   - 若后续需要落地编码或 cherry-pick，可衔接 `doris-tdd-pr-workflow` 与 `pick-pr` 技能。
4. **修复风险与边界评估（`fix_risk`）**：指出该修法可能影响的相邻模块、兼容性或性能副作用，以及为什么该/不该合入老分支。
5. **配套验证与恢复要求（`extra_requirements`）**：
   - 必需测试类型（如 `P0_REGRESSION_TEST`、`BE_FE_UT`、`FAULT_INJECTION_TEST`、`UPGRADE_COMPAT_TEST`）。
   - 若涉及已损坏数据/元数据，必须明确是否需要补充 `DATA_RECOVERY_SOP` 或存量检测/修复脚本。

---

### Step 5：输出契约

- **默认输出（面向人阅读）**：严格按以下结构输出简洁中文报告：
  1. **结论摘要**：工单类型、受影响模块、最终优先级（`P0`–`P3` / `WONT_FIX` / `NEED_INFO`）、是否修复、置信度与是否需人工复核。
  2. **四维评估与证据表**：`Severity`、`Likelihood`、`Blast Radius`、`Recoverability` 各自的等级、原文/日志/代码证据与触发的红线规则。
  3. **修复意见**：按「立即止血 → 代码修复思路（含 Master vs 维护分支差异）→ 分支/Backport 策略 → 修复风险 → 验证与恢复配套」5 点展开。
  4. **待核实项 / 追问清单**（若有）：列出尚待源码核实或需向提单人确认的关键问题。
- **结构化输出（面向脚本/自动化流水线）**：当用户要求 JSON 或接入自动化系统时，输出符合以下 Schema 的严格 JSON（示例见 `references/examples.md`）：

```json
{
  "issue_key": "DORIS-10001",
  "triage_status": "CLASSIFIED | NEED_INFO | NON_BUG",
  "issue_type": "BUG | REGRESSION | PERFORMANCE | FEATURE | MISUSE | DUPLICATE",
  "affected_component": "FE_META | NEREIDS | EXECUTION | STORAGE | INGESTION | LAKEHOUSE | CLOUD | UPGRADE | OTHER",
  "assessment": {
    "severity": { "level": "S0 | S1 | S2 | S3", "evidence": "..." },
    "likelihood": { "level": "L3 | L2 | L1", "evidence": "..." },
    "blast_radius": { "level": "B3 | B2 | B1", "evidence": "..." },
    "recoverability": { "level": "W0 | W1 | W2", "workaround": "... or null", "evidence": "..." }
  },
  "guardrails_triggered": ["WRONG_RESULT_FLOOR", "UPGRADE_REGRESSION_BOOST"],
  "decision": {
    "priority": "P0 | P1 | P2 | P3 | WONT_FIX",
    "should_fix": true,
    "fix_strategy": {
      "immediate_mitigation": "...",
      "code_fix_approach": "FAIL_FAST_PLUS_ROOT_CAUSE | MINIMAL_SAFE_PATCH | ROOT_CAUSE_FIX | COMPAT_GUARD_OR_PRECHECK | ERROR_MSG_OR_DOC_ONLY",
      "branch_policy": "HOTFIX_ALL_ACTIVE | BACKPORT_NEXT_PATCH | MASTER_ONLY | NONE",
      "master_vs_release_note": "...",
      "fix_risk": "...",
      "extra_requirements": ["P0_REGRESSION_TEST", "DATA_RECOVERY_SOP", "COMPATIBILITY_CONFIG"]
    }
  },
  "confidence": "HIGH | MEDIUM | LOW",
  "needs_human_review": false,
  "missing_info_questions": []
}
```

---

## 常见误判与反合理化对照表

| 常见偷懒想法 | 正确做法 |
| :--- | :--- |
| “虽然结果算错了，但触发条件很偏，给个 P3 放着吧” | **严禁**。静默错数命中红线 A，强制 `S0`，至少 `P1`；宁可先 Fail-Fast 报错也绝不静默返回错误数据。 |
| “提单人标了 Blocker，所以直接判 P0” | 工单优先级字段常见虚高；必须按四维锚点重新核验是否有低成本 Workaround、是否仅限非默认实验特性。 |
| “有参数可以绕过，所以不算严重问题，可以不修” | `W2` 影响的是**止血节奏与老分支策略**，不降低 `Severity`。主链路默认配置下触发的高危问题仍需按 `P0/P1` 排期根治。 |
| “把 Master 上的大重构顺手 Backport 到老版本最彻底” | 老维护分支以稳为先。大重构直接 Backport 极易引入新回归；老分支应优先最小安全补丁或防御开关，Master 再做根因重构。 |
| “工单没写版本和复现步骤，我先猜个 P2 吧” | 信息缺失强行打分会误导排期。直接走 `NEED_INFO` 并输出精准追问清单，比瞎猜有价值得多。 |
| “数据已经损坏了，修完代码防止再发生就行” | 存量受损集群不会因代码修复自动变好；对 `S0 + W0` 数据/元数据损坏，修复意见必须包含检测与恢复 SOP/工具评估。 |
