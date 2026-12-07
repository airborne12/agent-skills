# Doris 修复意见与分支策略指南

本指南用于指导 Agent 在完成四维分级后，输出**可工程执行、权衡了回归风险的修复意见**。

---

## 一、 核心原则：先止血、分轨道、控风险

1. **止血与根治解耦**：
   - 遇到 `W2`（有低成本参数/规则开关规避）时，**第一时间明确给出止血方案**，给研发留出做充分测试与根因修复的窗口，避免急匆匆合入未经验证的高风险补丁。
   - 遇到 `S0 + W0`（无规避且持续丢数据/错数）时，**优先止血**（例如先合入 Fail-Fast 拦截或关闭问题优化规则），再在 Master 推进彻底重构。
2. **Master 与维护分支（LTS / Hotfix）双轨策略**：
   - **Master 分支求治本**：允许状态机重构、优化器规则重设计、锁粒度重构等根本性治理。
   - **活跃维护分支（如 2.1 / 3.0 / 客户 Hotfix）求稳**：严控改动半径，优先采用**最小侵入式安全补丁（`MINIMAL_SAFE_PATCH`）**、防御性校验或默认保兼容开关。若彻底修复需要大规模重构，且维护分支存在 `W2` 规避手段或安全兜底补丁，则**老分支只合最小止血/防御补丁，彻底重构仅留在 Master**。
3. **量化修复风险（Fix Risk）**：
   - 在建议 Backport 前，必须评估改动是否波及核心高频路径（如 Nereids 公共表达式框架、Storage 通用读写路径、FE EditLog 序列化格式）。
   - 若工单属于 `B1 + L1 + W2` 且修改核心公共代码可能引发更大回归，应明确建议 **仅合 Master** 或 **`WONT_FIX`（改文档/报错提示）**。

---

## 二、 修复方式（`code_fix_approach`）选型速查

| 策略枚举 | 适用场景 | 核心做法 |
| :--- | :--- | :--- |
| `FAIL_FAST_PLUS_ROOT_CAUSE` | 静默错数、静默数据损坏、复杂并发状态错乱 | 老分支先加前置条件检查/断言或降级拦截（宁可报错也不返回错数/写坏数据）；Master 彻底修根因。 |
| `MINIMAL_SAFE_PATCH` | 紧急 Hotfix、活跃维护分支 Backport、边界空指针/越界/资源泄漏 | 最小范围修复触发点，不改动协议、元数据格式与外围接口。 |
| `ROOT_CAUSE_FIX` | 根因清晰、改动边界收敛，或 Master 分支的长期架构/逻辑缺陷 | 从根源修正状态机、生命周期、并发协议或优化器语义。 |
| `COMPAT_GUARD_OR_PRECHECK` | 版本升级不兼容、SQL/类型行为变更、元数据升级风险 | 增加兼容开关（默认兼容存量行为）或升级前置检查脚本/告警，避免强迫所有客户停服改造业务。 |
| `ERROR_MSG_OR_DOC_ONLY` | 废弃特性、用户误用、修复收益远低于回归风险的边缘场景 | 将模糊 Crash/内部异常改为清晰可读的用户报错，或在文档/Release Notes 中明确限制与替代方案。 |

---

## 三、 分支与发布策略（`branch_policy`）选型

| 策略枚举 | 对应等级与条件 | 说明 |
| :--- | :--- | :--- |
| `HOTFIX_ALL_ACTIVE` | `P0`（以及已影响线上客户且 `W0/W1` 的严重回归） | 合入 Master 并紧急 Cherry-pick 到所有受影响的活跃维护分支，必要时基于客户当前发布 Tag 拉 Hotfix。 |
| `BACKPORT_NEXT_PATCH` | `P1`（以及零风险小改动的 `P2`） | 合入 Master，随受影响活跃 LTS 分支的下一个常规 Patch 版本发布。 |
| `MASTER_ONLY` | 大部分 `P2`、涉及较大改动/重构的修复、`P3` 中有价值的改进 | 仅合入 Master（随下个 Minor/Major 版本发布），避免扰动稳定分支。 |
| `NONE` | `WONT_FIX` / `MISUSE` / `DUPLICATE` / `NEED_INFO` | 不做代码合入。 |

---

## 四、 5 类典型 Doris 缺陷的专项修复检查表

输出修复意见时，按问题类型检查以下专项要点：

### 1. 静默错误结果（Wrong Result）
- **立即止血**：检查是否属于某条 Nereids 重写规则、物化视图透明改写、谓词下推或 Runtime Filter 问题——若是，先给 `disable_nereids_rules` / 对应 Session Variable 规避方案。
- **代码修复**：优先确保语义边界完整（NULL、空表、常量列 `ColumnConst`、Nullable 包装、Decimal/Date 精度溢出、Outer Join 补 NULL）。
- **强制验证**：必须要求补充覆盖边界条件的 **P0 Regression Test**，严禁只跑单条用户 SQL。

### 2. 数据 / 元数据损坏或丢失（Storage / FE Meta / Cloud Meta）
- **立即止血**：评估是否需要暂停 Compaction / Schema Change / 特定写入任务，或先通过配置/Fail-Fast 阻止损坏继续扩散。
- **代码修复**：既要修根因，也要在关键写入/落盘/回放路径加一致性校验（防御同类 bug 再次静默落盘）。
- **强制配套**：必须回答“**已经损坏的数据/元数据怎么办？**”——明确是否需要提供 `DATA_RECOVERY_SOP`（如坏副本清理重建、Meta 修复命令、存量数据校验脚本）。
- **元数据兼容性**：涉及 EditLog / Image / Protobuf 变更时，必须验证**跨版本滚动升级与回滚兼容性**。

### 3. BE Core Dump / FE OOM / Hang（稳定性）
- **区分根因层**：区分内存越界/空指针/DCHECK（常可用 `MINIMAL_SAFE_PATCH` 快速止血）与锁顺序死锁/生命周期悬垂指针/内存泄漏（需审慎评估并发与析构顺序）。
- **验证要求**：BE Crash 优先要求在 **ASAN** 环境下通过 `BE_UT` 或最小复现用例验证；并发竞态需补充 `FAULT_INJECTION_TEST`（如 DebugPoint / SyncPoint）确保可稳定复现并验证修复。

### 4. 版本升级与兼容性破坏（Upgrade & Compatibility）
- **兼容性优先**：对存量业务合法用法被破坏的情况，不能只说“让用户改 SQL/改上游”，应优先评估是否通过 `COMPAT_GUARD_OR_PRECHECK` 恢复兼容或提供兼容开关。
- **双端协议检查**：FE 与 BE 滚动升级期间存在版本混跑窗口，修复必须检查 Thrift/Protobuf 字段向后兼容与默认值行为。
- **强制验证**：补充 `UPGRADE_COMPAT_TEST`（旧版建表/写入 → 升级 → 读写验证）。

### 5. 性能退化 / 执行计划选错（Nereids / Execution）
- **先核实真实瓶颈**：若有 Query Profile，可结合 `doris-profile-reader` 区分真实算子耗时与等待/背压耗时、区分 Join Order/RF 方向问题与执行器问题。
- **止血与修复**：先看能否通过统计信息（`ANALYZE TABLE`）、Hint 或开关临时止血；代码修复需评估对其他标准基准（TPC-H / TPC-DS）是否引入计划回退。

---

## 五、 与其他技能的衔接

- **工单取证与分支现状核查**：结合 `jira` 读取完整工单，或用 `jira-watch` 的 `pick-advice` 核实是否已有上游 PR、已在哪些分支/Tag 落地，避免重复评估已修复问题。
- **进入修复实施**：当决定 `should_fix: true` 且准备写代码时，转入 `doris-tdd-pr-workflow` 按 TDD 门禁落地 PR。
- **执行多分支合入**：当 `branch_policy` 为 `HOTFIX_ALL_ACTIVE` 或 `BACKPORT_NEXT_PATCH` 且 Master PR 已合入时，转入 `pick-pr` 执行跨分支 Backport。
