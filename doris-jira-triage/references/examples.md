# Doris Jira 分级分类与修复意见示例

以下示例覆盖 `P0`、`P1`、`P2`、`WONT_FIX`、`NEED_INFO` 等典型场景（所有 Jira Key 与环境信息均已脱敏为占位符）。

---

## 示例 1：`P0` — 默认路径下的静默错误结果（虽有 Workaround 仍为 P0）

### 输入摘要
- **工单**：`DORIS-10001`（Doris 3.0.4）
- **现象**：常规 `LEFT JOIN` 查询带 `WHERE right_table.col IS NULL` 和表达式折叠时，开启默认 Nereids 优化器会静默漏掉部分满足条件的行，无任何报错；通过 `SET disable_nereids_rules = 'XXX_RULE'` 后结果恢复正确。

### Triage 结论
- **类型 / 模块**：`BUG` / `NEREIDS`
- **四维评估**：
  - `Severity = S0`：查询静默返回错误结果（Wrong Result），无报错提示，可能污染业务报表与下游写库。
  - `Likelihood = L3`：默认开启 Nereids，且 `LEFT JOIN + IS NULL` 为高频常规 SQL。
  - `Blast Radius = B3`：覆盖所有使用默认优化器的标准部署客户。
  - `Recoverability = W2`：可通过 `disable_nereids_rules` 单参数一键规避。
- **触发红线**：`WRONG_RESULT_FLOOR`（命中 `S0 + L3 + B3` → **`P0`**）。
- **是否修复**：**必须立即修复**。
- **修复意见**：
  1. **立即止血**：立即告知受影响用户通过 `SET GLOBAL disable_nereids_rules = 'XXX_RULE'` 规避，停止错误结果继续产生。
  2. **代码修复**：`ROOT_CAUSE_FIX`（修正该重写规则在 Outer Join Nullable 语义下的谓词下推/折叠守卫条件）；若根因复杂，老分支可先 `FAIL_FAST_PLUS_ROOT_CAUSE`（暂时保守跳过该重写）。
  3. **分支策略**：`HOTFIX_ALL_ACTIVE`（合入 Master 并紧急 Backport 到所有受影响的活跃维护分支）。
  4. **修复风险**：改动位于 Nereids 规则守卫条件，可能使极少数可安全下推的查询失去该优化；优先保正确性，再优化覆盖范围。
  5. **验证要求**：补充覆盖 `LEFT/RIGHT/FULL OUTER JOIN` + `NULL` + `ColumnConst` 的 `P0_REGRESSION_TEST`。

### 对应结构化 JSON 输出示例

```json
{
  "issue_key": "DORIS-10001",
  "triage_status": "CLASSIFIED",
  "issue_type": "BUG",
  "affected_component": "NEREIDS",
  "assessment": {
    "severity": {
      "level": "S0",
      "evidence": "LEFT JOIN with IS NULL silently drops matching rows without raising an error."
    },
    "likelihood": {
      "level": "L3",
      "evidence": "Triggered under default Nereids optimizer with standard LEFT JOIN + IS NULL query."
    },
    "blast_radius": {
      "level": "B3",
      "evidence": "Affects all standard Doris deployments using the default query optimizer."
    },
    "recoverability": {
      "level": "W2",
      "workaround": "SET GLOBAL disable_nereids_rules = 'XXX_RULE'",
      "evidence": "Disabling the specific rewrite rule restores exact expected rows."
    }
  },
  "guardrails_triggered": ["WRONG_RESULT_FLOOR"],
  "decision": {
    "priority": "P0",
    "should_fix": true,
    "fix_strategy": {
      "immediate_mitigation": "Apply disable_nereids_rules='XXX_RULE' immediately to stop silent wrong results.",
      "code_fix_approach": "ROOT_CAUSE_FIX",
      "branch_policy": "HOTFIX_ALL_ACTIVE",
      "master_vs_release_note": "Fix the rule guard in master and backport the minimal guard patch to all affected active release branches.",
      "fix_risk": "Conservative rule guard may skip optimization on a small subset of safe queries; acceptable trade-off for correctness.",
      "extra_requirements": ["P0_REGRESSION_TEST"]
    }
  },
  "confidence": "HIGH",
  "needs_human_review": false,
  "missing_info_questions": []
}
```

---

## 示例 2：`P0` — 版本升级兼容性回归阻断存量导入

### 输入摘要
- **工单**：`CIR-10002`（从 2.1.x 升级至 3.0.x）
- **现象**：客户升级后，线上几十个存量 Routine Load 任务全部报错退出，原因是新版本对某日期/字符串格式的隐式转换校验变严；无配置开关可切回旧行为，业务实时数据链路已中断。

### Triage 结论
- **类型 / 模块**：`REGRESSION` / `UPGRADE` + `INGESTION`
- **四维评估**：
  - `Severity = S1`（核心实时导入链路全部报错中断，升级不兼容）。
  - `Likelihood = L3`（存量正常升级路径必现）。
  - `Blast Radius = B3`（影响大量从 2.1 升级到 3.0 的存量客户）。
  - `Recoverability = W0`（无配置开关可绕过，无法立刻要求业务全量改上游 Kafka 数据）。
- **触发红线**：`UPGRADE_REGRESSION_BOOST`（矩阵已是高优，叠加升级回归确认 **`P0`**）。
- **是否修复**：**必须立即修复**。
- **修复意见**：
  1. **立即止血**：评估是否可先在升级窗口回滚，或提供紧急 Hotfix 恢复导入。
  2. **代码修复**：`COMPAT_GUARD_OR_PRECHECK` — 增加兼容配置开关保留旧版本合法格式解析，或修正过严的隐式转换逻辑；同时评估是否需在升级检查/Release Notes 中明确行为差异。
  3. **分支策略**：`HOTFIX_ALL_ACTIVE`（Master + 3.0 维护分支紧急合入）。
  4. **修复风险**：放宽解析需防止引入静默错值（对真正非法日期仍应按原语义处理或显式转为 NULL/过滤）。
  5. **验证要求**：补充 `UPGRADE_COMPAT_TEST` 与 Routine Load 边界格式回归用例。

---

## 示例 3：`P1` — 窄场景低概率但导致数据损坏（红线 A 兜底）

### 输入摘要
- **工单**：`DORIS-10003`（Doris 2.1.x）
- **现象**：仅在使用 Unique Key MoW 表 + 开启冷门非默认合并参数 + 极端并发 Schema Change 与 Cumulative Compaction 重叠时，偶发 Delete Bitmap 丢失一条标记，导致极少量已删除行重新可见。

### Triage 结论
- **类型 / 模块**：`BUG` / `STORAGE`
- **四维评估**：
  - `Severity = S0`：已删除数据“复活”属于静默数据正确性/损坏问题。
  - `Likelihood = L1`：需非默认参数 + 极窄并发窗口才触发。
  - `Blast Radius = B1`：仅影响同时使用 MoW 与该冷门参数的极少数集群。
  - `Recoverability = W1`：可通过关闭该非默认参数避免后续再发，但已错乱的 Delete Bitmap 需人工触发重算/修复。
- **触发红线**：`WRONG_RESULT_FLOOR`（尽管 `L1 + B1`，严禁降级为 `P2/P3`，红线兜底 **`P1`**）。
- **是否修复**：**当前版本必修**。
- **修复意见**：
  1. **立即止血**：通知使用该非默认参数的客户立刻关闭该参数，避免继续产生坏 Bitmap。
  2. **代码修复**：`FAIL_FAST_PLUS_ROOT_CAUSE` — Master 修正 Schema Change 与 Compaction 并发期间的 Delete Bitmap 锁/版本交接根因；老分支合入最小并发保护补丁并增加 Bitmap 一致性断言/检测。
  3. **分支策略**：`BACKPORT_NEXT_PATCH`（Master 根治，活跃维护分支随下个小版本发布）。
  4. **修复风险**：涉及 MoW 并发锁顺序，需严格排查是否引入死锁或显著拖慢 Compaction。
  5. **验证与恢复配套**：必须补充基于 DebugPoint/SyncPoint 的 `FAULT_INJECTION_TEST` 稳定复现该并发窗口，并输出 `DATA_RECOVERY_SOP`（指导受影响集群如何检测并重建受损 Tablet 的 Delete Bitmap）。

---

## 示例 4：`P2` — 非默认实验特性下的局部报错（可低成本规避）

### 输入摘要
- **工单**：`DORIS-10004`（Doris 3.0.x）
- **现象**：客户手动开启某实验性会话参数 `experimental_xxx = true` 后，执行特定多维 `GROUPING SETS` 查询时 BE 报错返回异常（无 Crash、无错数）；关闭该参数后查询正常执行。

### Triage 结论
- **类型 / 模块**：`BUG` / `EXECUTION`
- **四维评估**：
  - `Severity = S2`：单条查询显式报错，未导致节点宕机或数据问题。
  - `Likelihood = L1`：依赖手动开启非默认实验参数 + 特定查询形态。
  - `Blast Radius = B1`：仅影响试用该实验特性的少量用户。
  - `Recoverability = W2`：关闭 `experimental_xxx` 即可一键恢复。
- **触发红线**：无。
- **优先级与是否修复**：`P2`（若该实验特性计划转正，纳入排期修复；否则可归为 `P3`）。
- **修复意见**：
  1. **立即止血**：建议用户关闭 `experimental_xxx`。
  2. **代码修复**：`ROOT_CAUSE_FIX`（补齐该实验算子对 `GROUPING SETS` 的处理，或在不支持的算子组合上自动回退默认执行路径）。
  3. **分支策略**：`MASTER_ONLY`（仅合入 Master，不建议扰动稳定维护分支）。
  4. **修复风险**：低（改动隔离在实验特性路径内）。
  5. **验证要求**：补充对应 `P0_REGRESSION_TEST` / `BE_UT`。

---

## 示例 5：`WONT_FIX` — 已废弃老特性边缘场景，修复风险远大于收益

### 输入摘要
- **工单**：`DORIS-10005`（Doris 2.1.x）
- **现象**：手动强制关闭 Nereids（切回已标记 Deprecated 的旧版规划器）并结合冷门 Hint 写法时，特定复杂子查询规划报错。默认 Nereids 下完全正常。

### Triage 结论
- **类型 / 模块**：`BUG` / `OTHER`（Deprecated Legacy Planner）
- **四维评估**：
  - `Severity = S2`（查询报错，无数据/稳定性风险）。
  - `Likelihood = L1`（需主动回退废弃规划器 + 特定写法）。
  - `Blast Radius = B1`（已废弃路径，极窄覆盖）。
  - `Recoverability = W2`（使用默认 Nereids 即可正常执行）。
- **优先级与是否修复**：**`WONT_FIX`（不建议改旧规划器核心代码）**。
- **修复意见**：
  1. **立即止血**：切回默认 Nereids 规划器。
  2. **代码修复**：`ERROR_MSG_OR_DOC_ONLY` — 不改动已冻结的旧规划器核心逻辑，避免引入难以回归测试的新问题；如报错不直观，可仅补充提示引导迁移至 Nereids。
  3. **分支策略**：`NONE`。
  4. **修复风险**：强行修改已废弃规划器耦合代码极易破坏存量极少数依赖旧规划器的查询，得不偿失。

---

## 示例 6：`NEED_INFO` — 信息不足拦截，拒绝瞎猜

### 输入摘要
- **工单**：`CIR-10006`
- **现象**：标题仅写“线上查询偶发报错且偶尔数据看着不对”，正文只贴了一句截图里的 `Internal error`，没有版本号、没有 SQL、没有 `fe.warn.log` / `be.out` 堆栈，也没有说明是否升级后出现。

### Triage 结论
- **状态**：**`NEED_INFO`**（触发红线 C 安全保护：提到“数据看着不对”，不能草率判低优，但也缺乏任何核实依据，必须追问）。
- **置信度**：`LOW`（`needs_human_review: true`）。
- **追问清单（`missing_info_questions`）**：
  1. 请提供集群准确的 Doris 版本号（最好附上 FE/BE 日志中的 `git commitID`），以及问题是否为近期升级后出现。
  2. 关于“数据看着不对”，是确认出现了**静默错误结果**（同一查询结果与预期不符且无报错），还是写入/查询报错导致数据不完整？请提供具体对比样例。
  3. 请补充触发问题的脱敏 SQL、相关表 `SHOW CREATE TABLE` 及对应 `query_id` 在 `fe.warn.log` / `be.INFO` / `be.out` 中的完整报错栈。
  4. 集群是否调整过非默认 FE/BE Config 或 Session Variable？目前重跑该 SQL 是必现还是偶发？
