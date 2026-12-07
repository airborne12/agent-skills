# 四维评估细则与 Doris 领域锚点

本文档供 `doris-jira-triage` 在评估具体 Apache Doris Jira 工单时查表核对，避免不同工单或不同模型之间出现口径漂移。

---

## 一、 维度 1：业务严重度（Severity，`S0`–`S3`）

判断标准：**一旦该问题在生产触发，对用户已有业务与数据资产造成的最坏后果是什么？**

### 等级定义与典型 Doris 信号

#### `S0` — 致命 / 数据安全与不可恢复级
- **静默错误结果（Wrong Result）**：查询正常返回但数据不对（多行、少行、聚合值错、NULL 处理错、类型截断错、权限过滤漏生效、物化视图改写结果不一致）且无任何报错提示。
- **数据丢失 / 静态损坏**：写入返回成功但数据丢失；Compaction / Schema Change / Clone / Delete / MoW Delete Bitmap 错误导致 Tablet 损坏、Rowset 缺失或数据错乱。
- **元数据损坏 / 集群起不来**：FE BDBJE / EditLog 回放失败、Image 损坏、Cloud Meta KV 不一致导致 FE 无法启动或选主失败。
- **升级阻断（Upgrade Blocker）**：升级后大面积存量导入或查询不可用且无法安全回滚。
- **集群级雪崩**：单个常规请求即可引发全集群 BE 连锁宕机或 FE 持续不可用。

#### `S1` — 严重 / 服务可用性与兼容性级
- **节点 Crash / OOM / 死锁**：BE Core Dump / DCHECK 触发退出、FE OOM 或 JVM Full GC 假死、关键锁死锁导致整个节点 Hang 住。
- **核心链路报错中断**：主流导入（Stream Load / Routine Load / Broker Load / Insert Into / Flink-Doris）或高频 SQL 持续报错失败（但无静默错数、无数据损坏）。
- **版本升级不兼容**：旧版本合法的建表/SQL/导入行为，在升级后因语法、类型推导、函数行为或协议不兼容而大面积报错。
- **集群运维阻断**：关键运维操作（扩缩容、均衡、备份恢复、Tablet 修复）长期卡死导致集群退化。

#### `S2` — 一般 / 局部功能异常或明显退化
- **非核心功能报错**：边缘算子、冷门函数或特定导出/展示命令报错，不影响主业务。
- **性能明显退化但未拖垮集群**：单类查询因执行计划选错、Runtime Filter 失效或裁剪退化明显变慢，但不引发集群雪崩或大面积超时。
- **偶发可自愈报错**：瞬时 RPC/网络/锁冲突报错，客户端或系统重试即可成功。
- **后台任务延迟**：Compaction 变慢（未触发 `-235` 写入阻断）、统计信息自动收集偶发失败。

#### `S3` — 轻微 / 体验与可观测性
- 报错文案晦涩或拼写错误、无害日志刷屏、审计日志字段轻微误差、UI/Profile 显示格式小瑕疵、文档缺失或过时。

### 常见易混淆边界判定

| 场景对比 | 判定建议 |
| :--- | :--- |
| 查询报错中断 vs 查询静默返回错误结果 | 报错中断通常是 `S1`；**静默错数一律 `S0`**（用户可能基于错数做业务决策或落库污染下游）。 |
| 单条复杂 SQL 触发自身 MemLimit Exceeded vs BE 进程级 OOM 被 OS Kill | 单查询被 MemTracker 正常拦截属正常保护（非 Bug 或 `S2` 内存估算问题）；BE 进程 OOM/Crash 属 `S1`。 |
| Compaction 略慢 vs Compaction 卡死导致 `-235 (too many versions)` 写入失败 | 未阻断写入为 `S2`；已导致持续写入阻断为 `S1`（若伴随元数据/版本错乱不可恢复则为 `S0`）。 |
| 新特性自身不完善 vs 升级后存量功能失效 | 新特性自身报错按常规评估；存量功能升级后失效属于 `REGRESSION`，除严重度评估外还会触发红线 B 升档。 |

---

## 二、 维度 2：生产触发概率（Likelihood，`L3`–`L1`）

判断标准：**在真实生产环境中，用户有多大可能自然踩到这个问题？**

| 等级 | 触发条件特征 | Doris 典型样例 |
| :--- | :--- | :--- |
| **`L3`（高概率）** | **默认配置** + 常规高频业务操作即可稳定或高频触发，无需特殊组合 | • 默认 Nereids 优化器 + 常见 Join / Agg / Window / Subquery<br>• 标准 Stream Load / Routine Load / Insert Into 写入<br>• 默认 Compaction、常规 `ALTER TABLE`、正常版本升级流程<br>• 常见基础类型（INT/BIGINT/VARCHAR/DATE/DATETIME/DECIMAL） |
| **`L2`（中概率）** | 需要较常见的业务模式、较高并发或开启常用非默认参数组合 | • 高并发读写/高频 Schema Change 并发<br>• 常用复合或半结构化类型（JSON/Variant/Array/Map/Struct）<br>• 开启常用开关（Spill to Disk、物化视图透明改写、Workload Group）<br>• Unique Key MoW 部分列更新、主流湖仓外表（Iceberg/Hive/Paimon）常规查询 |
| **`L1`（低概率）** | 极苛刻并发窗口、非主流/实验配置或极端畸形输入 | • 毫秒级并发竞态（如 Drop Table 与特定后台线程并发的极窄窗口）<br>• 开启 `experimental_*` 或极冷门 FE/BE 参数组合<br>• 极端畸形 SQL（嵌套几十层子查询、异常超长表达式）或手工构造异常数据<br>• 仅在 Chaos 故障注入 / 特定压测下复现 |

**代码核实提示**：若有本地 Doris 源码，重点核实：
- `fe/fe-common/src/main/java/org/apache/doris/common/Config.java`（FE 默认配置）
- `fe/fe-core/src/main/java/org/apache/doris/qe/SessionVariable.java`（Session 默认值）
- `be/src/common/config.h`（BE 默认配置）
- 确认触发该 Bug 的开关默认值是 `true` 还是 `false`，直接决定 `L3/L2` 还是 `L1`。

---

## 三、 维度 3：客户与场景覆盖面（Blast Radius，`B3`–`B1`）

判断标准：**这个问题会影响多大比例的 Doris 客户或部署形态？**

| 等级 | 覆盖面特征 | Doris 子系统 / 场景映射 |
| :--- | :--- | :--- |
| **`B3`（全局普适）** | 绝大多数标准部署的 Doris 用户都在用的通用核心能力 | • 内表 OLAP 存储引擎（Duplicate / Aggregate / Unique 基础链路）<br>• FE 元数据管理、选主、鉴权、调度<br>• Nereids 优化器与 PipelineX 默认执行引擎<br>• 标准导入（Stream/Routine/Broker Load / Insert）与通用升级路径 |
| **`B2`（主流细分场景）** | 影响某一类重要但非全部的典型客户群体 | • 存算分离（Cloud 模式 / Meta Service / File Cache）<br>• 湖仓一体（Hive / Iceberg / Paimon / Hudi / JDBC Catalog）<br>• Flink / Spark Connector 高吞吐实时链路<br>• Unique Key MoW（Merge-on-Write）高级特性、倒排索引 / 全文检索<br>• CCR 跨集群同步、异构架构（ARM64） |
| **`B1`（长尾 / 极窄）** | 仅影响极少数客户或非推荐/边缘能力 | • 已标记 Deprecated 的老链路（如旧版规划器/老引擎残留路径）<br>• 实验性 Feature、冷门外部 Catalog 或特定第三方插件<br>• 单一客户定制环境、特殊内核/文件系统组合 |

---

## 四、 维度 4：可恢复与规避能力（Recoverability & Workaround，`W0`–`W2`）

判断标准：**在补丁发布前，能否低成本绕过？一旦触发，受损业务/数据能否恢复？**

| 等级 | 定义 | 典型 Doris 规避/恢复表现 |
| :--- | :--- | :--- |
| **`W0`（不可恢复 / 无规避）** | 已损坏数据/元数据无法常规恢复，或核心链路无任何开关/改写可绕过 | • 副本/元数据损坏且无健康副本可修<br>• 默认必经代码路径且无 Config/SessionVariable 开关<br>• 升级中途卡死且不可直接回滚 |
| **`W1`（高成本缓解）** | 可以恢复或绕过，但运维或业务改造代价高 | • 需要重启 FE/BE 集群、切主或人工清理/修复元数据与 Tablet<br>• 需要业务侧大面积改写存量 SQL 或改造上游导入作业<br>• 关闭某关键特性后查询性能断崖下跌（如被迫关掉整套向量化/并行/缓存能力） |
| **`W2`（低成本规避 / 自愈）** | 可一键低成本绕过，或系统具备自动恢复能力 | • 通过 `SET GLOBAL/SESSION` 调整单个参数（如 `disable_nereids_rules`、`enable_xxx = false`）或动态调整 FE/BE Config 立即绕过，且副作用可控<br>• 仅需微调单条 SQL 写法即可避开<br>• 系统重试机制自动恢复，无持久残留影响 |

---

## 五、 `NEED_INFO` 最小信息清单

当工单缺少以下任意**决定性信息**且无法从日志/代码推导时，必须停止打分并走 `NEED_INFO`：

1. **真实版本信息**：Doris 版本号（更优：FE/BE 启动日志或 Crash 栈中的 `git commitID`），以及是否为近期升级后才出现。
2. **明确现象与影响**：是返回错误结果、查询/导入报错、BE Crash/FE OOM，还是仅性能变慢？
3. **复现条件与关键配置**：最小复现 SQL / 建表 DDL / 导入方式，以及是否开启了非默认 FE/BE Config 或 Session Variable。
4. **原始诊断证据**：报错完整栈（`be.out` / `fe.warn.log`）、Query Profile 或错误码。
5. **业务影响面**：出现在生产环境还是测试/压测环境？是否可重试恢复或已知规避手段？
