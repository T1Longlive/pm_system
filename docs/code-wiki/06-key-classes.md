# 06 · 关键类与核心函数说明

聚焦系统内**最复杂、最值得理解**的实现。路径均相对 `backend/src/main/java/com/pm/`（后端）与 `frontend/src/`（前端）。

## 1. 启动与配置

### `PmApplication`（启动类）
- `@SpringBootApplication` + `@MapperScan("com.pm.mapper")` + `@EnableScheduling`。
- `main()` → `SpringApplication.run()`。

### `config/WebConfig`
- **CORS**：`/**` 全路径，来源取 `CORS_ALLOWED_ORIGINS`（逗号分隔，默认 `http://localhost:5173,http://localhost:8081`），允许 GET/POST/PUT/DELETE/PATCH/OPTIONS、任意头、`allowCredentials(true)`、预检缓存 3600s。**没有使用 `*` 通配**，避免携带凭证的跨站请求被放行。
- **拦截器注册**：`JwtInterceptor` 拦截 `/api/**`，排除 `/api/auth/login`。
- **静态资源**：`/upload/**` → `file:{pm.upload-dir}/`（路径统一正斜杠并以 / 结尾，兼容 Windows）。

### `config/MybatisPlusConfig`
- 注册 `MybatisPlusInterceptor` + `PaginationInnerInterceptor(DbType.MYSQL)` 分页插件。

### `config/FileStorageProperties`
- `@ConfigurationProperties(prefix = "pm")`，字段 `uploadDir`（默认 `D:/pm-upload`）。

### `config/ClockConfig`
- 提供全局 `Clock` Bean（`Clock.systemDefaultZone()`）。业务代码通过注入 `Clock` 获取「今天/此刻」，单测可替换为固定或可拨动时钟，用于验证状态派生、跨月顺延等时间驱动逻辑。

## 2. 认证与公共支撑

| 类 | 关键成员 | 说明 |
|----|------|------|
| `security/JwtUtil` | `generateToken(Long userId, String username)`、`parseToken(String token)` | HS256；subject=userId；有效期 = now + `jwt.expire` 分钟。解析失败抛异常由拦截器转 401 |
| `security/JwtInterceptor` | `preHandle()` | 校验 `Bearer` 头 → 解析 → `request.setAttribute("userId"/"username")`；失败输出 HTTP 200 + code 401 |
| `security/CurrentUser` | `getUserId(request)`、`getAdminUserId(request)` | 静态工具（@PostConstruct 注入静态 UserMapper）；后者查库校验 is_admin，非管理员抛 403 |
| `common/Result<T>` | `success()`、`success(T)`、`error(code,msg)` | 统一 `{code,message,data}`，成功 200 |
| `common/BizException` | `BizException(message)`、`BizException(code, message)` | 业务错误载体（默认 code 500），全局处理器转 HTTP 200 + 业务码 |
| `common/GlobalExceptionHandler` | `@RestControllerAdvice` | BizException/参数校验（400「参数错误：xxx」）/上传超限（400）/兜底（HTTP 500 + 日志） |
| `common/CraftConstants` | `PLANNER/FE/BE/OPS/QA/UI`、`ALL_CRAFTS`、`CRAFT_NAMES` | 六工种常量；**PM 不是工种** |
| `common/NotifyTypes` | 10 个通知类型常量 | 见 [02-backend-modules.md](02-backend-modules.md) 第 14 节 |

## 3. `RequirementServiceImpl` —— 需求 CRUD 与编号生成

> 状态流转已**不在此类**：除取消（CANCELLED）/归档（ARCHIVED）两个人工作为外，其余阶段全部由 `RequirementStageServiceImpl` 派生对账（见第 4 节）。本类负责创建（PENDING）、编辑、取消、归档。

| 方法 | 签名要点 | 核心逻辑 |
|------|------|------|
| `generateReqNo` | 私有，`REQ-{缩写}-%04d` | Redis key `seq:req:{projectId}`；key 缺失时 `selectMaxSeq`（`MAX(CAST(RIGHT(req_no,4) AS UNSIGNED))`）经 `setIfAbsent` 回填，再 `increment` 取号 |
| `createRequirement` | `@Transactional`，返回需求 id | 权限=项目 PM 或 PLANNER 成员（403）；参与人按 `userId:craft` 去重且必须是该项目对应工种成员（400）；策划默认当前人；初始 PENDING；插入参与人并逐个发 `REQ_PARTICIPANT_ADDED`；附件落库；写 CREATE 日志 |
| `updateRequirement` | `@Transactional` | 权限=PM 或创建人；终态 400；**乐观锁**（dto.updatedAt 毫秒 vs 库值，不一致 409）；四段变更检测：①基础字段（null=不改）②参与人 diff（`applyParticipantDiff`：新增插入+**已有排期月份补行**+通知，移除物理删除+**排期行标 VOID**+通知）③附件 diff（非 null 全量替换）④有实际变更才 `updateById` 并用 `nextVersionTime()` 显式推进 updated_at + `buildUpdateSummary` 变更摘要日志；末尾 `syncStage` 对账 |
| `applyParticipantDiff` | 私有 | 参与人变更的**排期联动**核心：新增 → `syncParticipantScheduleRows`（该需求已有排期行的所有月份补生成行；曾被移除的 VOID 行复活为 TODO）；移除 → 其全部排期行（跨全部月份）标 VOID（保留历史，不参与统计）；完成后 `syncStage` 对账 |
| `cancelRequirement` | `@Transactional` | 仅 PM；ARCHIVED 400、CANCELLED 重复操作 400；置 CANCELLED + 取消三字段；写 CANCEL 日志；通知全部参与人+策划（LinkedHashSet 去重） |
| `archiveRequirement` | `@Transactional` | 仅 PM；仅 ARCHIVING 可归档；置 ARCHIVED；写 ARCHIVE 日志；通知参与人 |
| `pageRequirements` | — | 状态/优先级合法性校验；`excludeTerminal` 排除终态；全局可见模型（不按成员过滤）；批量组装项目名/参与人/**craftSchedules**/myRole |
| `listLogs` | — | 权限：管理员或该项目 PM（否则 403） |
| `writeLog` | 私有 | 需求日志恒 `round_no=1`，bizType=REQUIREMENT，含 project_id |

## 4. `RequirementStageServiceImpl` —— 状态派生对账（状态派生化核心）

「排期数据 + 日期 = 唯一真相源，需求 status 是它的实时投影」。**本类是唯一写需求 status 的派生入口**（归档/取消除外）。详见 [09-state-derivation.md](09-state-derivation.md)。

| 方法 | 签名要点 | 核心逻辑 |
|------|------|------|
| `deriveStage` | `(Requirement req, List<RequirementGroupAggVO> groups, LocalDate today) → String` | **纯函数，无副作用**。① 终态直接沿用（CANCELLED/ARCHIVED 不派生）；② `groups.isEmpty()` 或任一组未排满（`plannedEffort` 空/≤0/组内跨月格子合计 < 工期）→ PENDING；③ 存在非 QA 组且非 QA 组未"每行有格子且最大格子日 < 今天" → DEV；④ 全部组（含 QA）每行有格子且最大格子日 < 今天 → ARCHIVING，否则 TEST |
| `syncStage` | `(requestId, operatorId) → boolean` | 单需求对账：终态跳过；`deriveStage` 派生后 `applyIfChanged`。返回是否实际变更 |
| `syncAllStages` | `() → int` | 全量对账（定时任务）：查全部非终态需求，`selectGroupAggBatch` 一次聚合避免 N+1，逐需求派生对账，返回变更数 |
| `applyIfChanged`（私有） | — | 派生值与库中不一致时**条件更新**（`eq 旧状态` 防并发覆盖，被取消/归档/他人变更则不更新）；更新成功 → 通知参与人；**operatorId 非空**（用户触发）才写 `STAGE_SYNC` 日志（定时对账无操作人，不写） |
| `allRowsPassed`（私有） | — | 窗口判定：组内每行都有格子（`rowsWithCells ≥ rowCount`，空行阻塞推进）且组内最大格子日 < 今天 |

## 5. `ScheduleServiceImpl` —— 排期核心（全系统最复杂）

常量：行状态 `TODO/VOID`（DONE 已废弃，行完成态由前端按「工期 vs 已排合计」派生）；`EFFORT_MAX = 999.99`；可排班日 = `WORKDAY/ADJUSTED`。**本服务不直接写需求 status**，全部写路径末尾调 `RequirementStageService.syncStage` 收口。

| 方法 | 权限 | 核心逻辑 |
|------|------|------|
| `createMonth` | 管理员或任意项目 PM | 年月唯一（400「该月排期表已存在」） |
| `addRequirement` | 该需求项目的 PM | 需求必须非终态；同需求同月只生成一次；按 `requirement_participant` 逐行生成（一行=工种×负责人，status=TODO），`seq = 当月需求数+1`；末尾 `syncStage` 对账；返回行数（参与人为空返回 0） |
| `removeRequirement` | 该需求项目的 PM | 删除该需求在该月的全部排期行及其格子（其他月份不受影响）；写 SCHEDULE_REMOVE 日志 + 通知参与人；末尾 `syncStage` 对账（全部月份无行 → 回退 PENDING）；返回删除行数 |
| `saveRow` | 该项目 PM | 见下方六步详解 |
| `copyRequirementToNextMonth` | 该项目 PM | **整个需求添加到下月**：该需求全部排期组（工种×负责人，跨全部月份去重）逐组插入下月新行（格子空白、工期带原值跨月共用，TODO）；下月表不存在自动创建（跨年进位）；幂等（下月已有同组行跳过）；终态需求拒绝；返回 {monthId, duplicated, insertedCount} |
| `getMonthView` | 登录 | 月信息 + 整月日历（灰显依据）+ 当月全部行（含 VOID）按「工种+id」排序 → 按需求分组（GroupVO），groups 按 seq 升序；每行附 `scheduledSum`（排期组跨全部月份格子之和，前端「已排」列与状态派生用） |
| `listIncompleteRequirements` | 登录 | 退出拦截用：仅返回**当前用户为项目 PM** 的可修复需求（非终态 + 组未排满 + 存在已开工开发工种），普通成员返回空不拦截 |

### `saveRow` 执行链（格子保存核心）

1. **权限与行状态**：仅该项目 PM；需求非终态（ARCHIVED/CANCELLED 拒绝）；行非 `VOID`。
2. **乐观锁**：`dto.updatedAt`（毫秒）与库中 `updated_at` 比对，不一致抛 409。
3. **计划工期校验 `checkPlannedEffort`**：可空；非空时 `> 0`、一位小数（0.1 步进）、`≤ 999.99`。
4. **格子校验 `checkAndNormalizeCells`**：日期可解析且属于本月；必须可排班日（否则「X日为非工作日」）；单格 `0 < v ≤ 1` 且为 0.1 整数倍（BigDecimal：`v×10` 与最近整数差 ≤1e-8），规范化一位小数落库。
5. **组内已排不得超工期**：`selectGroupCellsSum` 取其他月份已排 + 本月新格子；若 `> plannedEffort` 直接 400，提示先修改计划工期。
6. **同人同日限额 `checkUserDayTotal`**：SQL 统计该用户该日除本行外全部非 VOID 行格子合计，`day` 为绝对日期天然跨月对齐，合计 ≤1 否则 400。
7. **落库与全组同步**：**全量替换**该行格子（先 delete 后逐格 insert，空 map=清空）；`LambdaUpdateWrapper` 更新 `plannedEffort`（null=清空）并显式推进 `updated_at`；同一（需求×工种×负责人）其他月份行同步工期（不动其乐观锁版本）。
8. **跨月顺延 `checkAndCreateOverflow`**：条件 = 计划工期非空 且 组内跨月已排合计（其他月份 + 本月新格子）< 计划工期 且 当月剩余可排工作日为 0 → 下月表不存在则自动创建（跨年进位）→ 幂等检查 → 插入 `is_overflow=1` 顺延行（planned_effort=原工期，格子空白）→ 通知负责人 `SCHEDULE_OVERFLOW`；返回 OverflowVO{year, month, carriedEffort=剩余工期}。
9. **状态对账与通知**：末尾调 `syncStage` 按排期数据对账（排满自动进 DEV，不再排满自动回退 PENDING）；格子实际变化才通知行负责人 `SCHEDULE_CHANGED`；返回新 updatedAt + overflow。

## 6. 其他 Service 要点

| 类 | 关键方法/要点 |
|----|------|
| `AuthServiceImpl` | `login`：查用户 →「用户名或密码错误」统一提示（防探测）→ BCrypt.matches → 停用拦截 → 签发 token 组装 LoginVO；`changePassword`：校验原密码 → BCrypt 落库 → `forceChangePwd=0` |
| `UserServiceImpl` | 常量 `DEFAULT_PASSWORD="Pm@123456"`；`createUser`：用户名唯一校验、密码空则默认、`forceChangePwd=1`；`updateStatus`：不允许停用自己；VO 只映射白名单字段（密码绝不出参） |
| `ProjectServiceImpl` | `pageProjects`：管理员全量 / 普通用户「成员或创建者」过滤，成员数 `COUNT(DISTINCT user_id)` 去重、buildMyRole；`createProject`（@Transactional）：code 唯一、创建者=PM 不写 member；`addMember`（@Transactional）：工种合法性 + **增量合并**（仅插新工种行）；`removeMember`：带 craft 删单工种 / 不带删全部，并调用 `RequirementService.removeParticipantByProjectMember` 联动删除需求参与人、排期行标 VOID、状态对账 |
| `CalendarServiceImpl` | 实现 **ApplicationRunner**：启动时预生成 `[当月, 今天+12个月]` 缺失日期（周末规则，幂等）；`getMonthDays`：库中记录优先，缺失按周末推导回退（不落库），供排期校验与顺延判定；`updateDay`：类型校验，插入或更新，name=null 清空 |
| `FileServiceImpl` | 白名单：图片 png/jpg/jpeg/gif/webp ≤10MB（IMAGE）/ 文档 pdf/doc/docx/xlsx/zip ≤50MB（DOC）；文件名剥离路径、扩展名小写、截断 100 字符；落盘 `{upload-dir}/{yyyy}/{MM}/{32位uuid}.{ext}`；返回 url=`/upload/...` |
| `NotificationServiceImpl` | `send`：同步落库，content 超 300 字截断（`substring(0,299)+"…"`）；`unreadCount`/`markAllRead`：is_read 条件查询/更新 |
| `BugServiceImpl` | Excel 化编辑模型（详见第 6.1 节） |
| `DashboardServiceImpl` | `summary`：四张卡片 —— 未读通知数、我参与的非终态需求数、本自然月我的排期工时合计、我负责且未归档的待处理 Bug 数；`myRequirements`：我参与的非终态需求，更新时间倒序取 20 条。 |
| `ReportsServiceImpl` | 三张报表：`requirementStatus`（项目×状态分布，含终态）、`workload(months)`（按人×自然月统计排期工时，排除 VOID）、`projectOverview`（成员数按人去重 / 非终态需求数 / 未归档 Bug 数）；均纯查询、无写库。 |
| `SearchServiceImpl` | `search(userId, keyword)`：跨 项目 / Bug / 需求 / 人员 四类各 `LIMIT 5`；项目与 Bug 按用户可见范围过滤，需求全员可见（含终态），人员仅返回公开字段；空 keyword 直接返回空结构。 |
| `OperationLogServiceImpl` | `pageLogs`：管理员看全部项目、PM 看自己创建的项目（`project_id IN`），越权过滤 403；`listOperators`：SQL 层 DISTINCT 返回可见范围内出现过的操作人。本类只负责**查询**，写入由各业务 Service 直接操作 `BizOperationLogMapper`。 |

### 6.1 `BugServiceImpl` —— Bug Excel 化编辑核心

「最后写入胜出」模型：**无乐观锁、无通知**，靠归档态约束写入；但**写操作日志**（2026-09 起）。

> 变更提示：早期版本 Bug 完全无审计。现每次 `CREATE` / `UPDATE` / `ARCHIVE` / `RESTORE` / `DELETE` / `ADD_IMAGE` / `DELETE_IMAGE` 均落 `biz_operation_log`（`biz_type=BUG`）。仍**不发通知**——Bug 是「表格协作」场景，通知噪声过大。

| 方法 | 权限 | 核心逻辑 |
|------|------|------|
| `pageBugs` | 登录 | projectId 必选（400「请先选择项目」）；archived 仅 0/1；size 上限 1000；keyword 模糊匹配 feature 或 bugNo；`assembleVOs` 全部 **in 批查 + 分组**（截图/项目/用户名/myRole，避免 N+1），截图按 id 升序、第一张即缩略图 |
| `createBug` | 任何登录用户 | 仅需 projectId：生成 `BUG-{缩写}-%04d`、测试人=当前用户、archived=0，其余留空；落 `CREATE` 日志 |
| `updateBug` | 任何登录用户（未归档行） | **逐格部分更新**：进度值域校验 → `LambdaUpdateWrapper` 显式 set（null=不改、""=清空、0=清空 ID/数值）；**不用 `updateById`**（忽略 null 无法表达清空）；落 `UPDATE` 日志（记录变更字段） |
| `archiveBug` / `reopenBug` | 项目 PM 或管理员 | 归档置 archived=1+时间/人（重复归档 400）；重新打开显式 set null 清归档三字段并**置空 handle_status / accept_status**；分别落 `ARCHIVE` / `RESTORE` 日志 |
| `deleteBug` | 任何登录用户（含归档行） | 物理删除行 + 连带删除该 Bug 的 IMAGE 附件记录；落 `DELETE` 日志 |
| `addImages` / `deleteImage` | 任何登录用户（未归档行） | 逐张插入（仅 IMAGE）返回 id 列表；删除校验附件归属（biz_type=BUG + biz_id + IMAGE，否则 404）；分别落 `ADD_IMAGE` / `DELETE_IMAGE` 日志 |
| `generateBugNo` | 私有 | Redis `INCR seq:bug:{projectId}`，key 缺失时 `selectMaxSeq` 回填（SETNX 防竞态），与需求编号同套路 |

> 日志埋点：`writeLog` 在创建、逐格更新、归档、重新打开、删除、增删截图各写路径调用（`biz_type=BUG`，`round_no=1`）。

## 7. Mapper 自定义 SQL（其余为纯 BaseMapper）

| Mapper | 方法 | 用途 |
|------|------|------|
| `ScheduleRowMapper` | `countRequirementsInMonth` | 当月已有需求数 → 新需求 seq |
| | `selectUserDayTotal` | 同人同日已排合计（跨需求跨月） |
| | `selectGroupAggBatch` | 批量取各排期组的「跨全部月份已排合计」，供状态派生（`allRowsPassed` 判定）与列表回显 |
| | `selectGroupCellsSum` | 某排期组（需求×工种×负责人）跨全部月份、排除指定行后的格子合计（保存校验/顺延判定） |
| | `selectStartedDevReqIds` | 已有开发行存在排期格子的需求 id 集合（「已开工」判定，退出拦截用） |
| | `selectCraftDateRange` / `selectCraftDateRangeBatch` | 取某需求某工种涉及的全部格子日期区间（判定该工种是否「全部完成」→ 派生 TEST/ARCHIVING） |
| `RequirementMapper` | `selectMaxSeq` | `MAX(CAST(RIGHT(req_no,4) AS UNSIGNED))` 流水回填 |
| `BugMapper` | `selectMaxSeq` | `MAX(CAST(RIGHT(bug_no,4) AS UNSIGNED))` Bug 编号流水回填（COALESCE 0） |

> 已移除：`selectReadyReqIdsWithDueDevCell`（旧「READY → DEV」爬坡任务的查询，随状态派生化重构删除）。

## 8. 定时任务 `task/RequirementStatusTask`

状态派生化重构后，本任务**不再做「读取事件 → 推进下一状态」的爬坡**，只做**全量对账**：

- `@Scheduled(cron = "0 0 * * * *")` **每小时整点**执行 `syncAllStages()`：遍历全部非终态需求，对每个需求调 `RequirementStageService.syncStage(reqId, null)` 重算派生状态并按需落库。
- 应用启动时挂 `ApplicationReadyEvent` 再执行一次（补齐停机期间跨过的日期，避免「服务重启后状态滞后一天」）。
- `operatorId = null` 时**不写 `STAGE_SYNC` 日志**——定时对账属于系统行为，避免日志表被每小时全量刷爆；只有用户触发的 `syncStage`（如 `saveRow` 末尾）才落日志。
- 由启动类 `@EnableScheduling` 启用。多实例部署需注意避免重复执行（见 [08-run-deploy.md](08-run-deploy.md)）。
- 派生规则细节见 [09-state-derivation.md](09-state-derivation.md)。

## 9. 前端关键实现

| 文件 | 关键实现点 |
|------|------|
| `api/request.ts` | 双拦截器：请求带 Bearer token；响应按业务 code 分支（401 清 token 跳登录 / 非 200 统一 ElMessage 弹错）——页面无需重复处理错误 |
| `router/index.ts` | **四段守卫 + 两条改密重定向**：① 无 token（含 pinia/localStorage 漂移自愈）→ `/login`；② 有 token 无 userInfo → `fetchUserInfo` 回填；③ `meta.admin` 非管理员 → 回 `/dashboard`；④ `forceChangePwd` 锁死在 `/change-password`，以及已改密用户访问改密页时回 `/dashboard`。⚠️ `operation-logs` 路由上写了 `meta.pmOrAdmin`，但 **RouteMeta 类型未声明该字段、守卫中也没有对应分支** —— 属已知缺口，实际仅靠页面内部再判 myRole（见 [05-frontend-modules.md](05-frontend-modules.md)） |
| `stores/user.ts` | token/userInfo/forceChangePwd 手动 localStorage 双写（与 request.ts 读 localStorage 一致）；`markPwdChanged()` 改密成功后清标记；新增 `isPm` getter（userInfo.myRole 含 'PM'） |
| `views/module/Schedule.vue` | ① `mergeCells` 按 `GROUP_COL_INDEXES=[0,1,4,5,6]` 计算需求级纵向合并；② 日期列 `:key` 用**日号**而非完整日期（避免 vxe-table 动态列全量重建导致 staticColumns 收集错乱），数据加载后 `refreshColumn()` + `setMergeCells()`；③ 自动保存：`savingRows/dirtyRows` 两个 Set 实现「在途合并脏标记」，同行串行提交；④ 409 冲突整表刷新；⑤ 单格编辑状态 `rowId|day` 全局唯一 |
| `components/ProgressSteps.vue` | `currentIndex = STEP_STATUS.indexOf(status)` 驱动点亮；DEV 按参与人工种扇出分支卡；SVG Bézier 三类路径（merge/fan/straight）连接线；头像色板按 userId 取模稳定取色 |
| `components/RequirementFormDialog.vue` | 项目下拉按 myRole 过滤；参与人「工种→该工种成员」级联动态行；wangEditor `customUpload` 复用附件接口；编辑提交带 `updatedAt` 乐观锁，409 时 emit `conflict` |
| `views/module/Bugs.vue` | ① 单元格 DIY 编辑（照 Schedule.vue 模式）：`editingKey = 行id|字段名` 全局唯一，Enter/失焦提交、Esc 取消，textarea 自适应高度（v-focus 指令挂载聚焦）；② 清空哨兵：文本 '' / 数值与 ID 0，本地先置 null 再 PUT，失败回滚旧值；③ 截图管理弹窗：上传 + **窗口 paste 事件粘贴上传**（打开挂载/关闭移除），缩略图 = images[0]；④ 视频弹窗：上传（mp4/webm/mov ≤50MB）或粘贴外链，保存一次 PUT 双字段（videoUrl+videoName），名称兜底取 URL 尾段 |
| `views/module/Dashboard.vue` | 首页看板：调 `/api/dashboard/summary` 渲染统计卡 + `/api/dashboard/my-requirements` 列表；ECharts 6 绘制状态分布饼图（注意与 vxe-table 的按需引入分层） |
| `views/module/Reports.vue` | 报表页：状态分布 / 工作量（可选 `months` 区间）/ 项目总览三块；ECharts 柱图 + 折线；数据全部来自 `/api/reports/*` |
| `views/module/OperationLogs.vue` | 操作日志页：`meta.pmOrAdmin` 路由；筛选条件（项目/操作人/类型/时间）；管理员见全量、PM 见自己项目；`action` 经前端枚举映射为中文标签（含 `STAGE_SYNC`） |
| `components/ScheduleFilterHeader.vue` | 排期页顶部筛选头（项目/需求/工种/负责人），与 Schedule.vue 状态解耦，便于复用 |

## 10. 容易误改的「雷区」（源自代码注释与实现约定）

1. **排期已排工作量不落库**：`planned_effort` 只是计划值，实际已排 = `SUM(schedule_cell.value)`；跨月顺延按二者比较。不要在 `schedule_row` 上存实时工期。
2. **空格子不落库**：`schedule_cell` 只存已填的（行 × 工作日），一切统计基于现有格子集合。
3. **0.1 步进必须 BigDecimal 精确判断**：浮点误差（如 0.30000000000000004）会导致校验误判，落库前规范化为一位小数。
4. **组内已排不得超过计划工期**：保存排期时若「其他月份已排 + 本月新格子 > plannedEffort」直接 400，必须先改工期。跨月顺延只在「已排 < 工期 且 当月无可排日」时触发。
5. **状态是派生的，不要直接写 DB**：`requirement.status` 是 `RequirementStageService.deriveStage(需求, 排期组, today)` 的**纯函数投影**。任何改状态的地方都必须走 `syncStage`（内部 `applyIfChanged` 条件更新），不要手写 `UPDATE requirement SET status=...`。人工可决策的只有**归档 / 取消**两个终态跃迁。`READY` 已不再是存储态。
6. **`applyIfChanged` 的 `eq(旧状态)` 保护不能删**：它防的是「A 线程刚派生 PENDING→DEV，B 线程基于旧值又写回」的并发覆盖。删掉就会与取消/归档并发时把终态冲掉。`nextVersionTime()` 显式推进版本也是同一目的（同秒多次编辑）。
7. **乐观锁版本显式推进**：同秒内多次编辑需 `nextVersionTime()` 保证版本严格递增，直接依赖数据库时间可能导致同秒版本不变。
8. **PM 不写 project_member**：PM 身份 = `project.creator_id`，前端 `myRole` 中的 `PM` 由代码组装（创建者与工种可并存）。
9. **`updateById` 忽略 null 字段**：MyBatis-Plus 的固有行为——凡需「清空字段」的更新（Bug 逐格编辑、重新打开置空进度）必须用 `LambdaUpdateWrapper` 显式 `set(field, null)`。
10. **Bug 无乐观锁是有意设计**：Excel 化「最后写入胜出」模型，不要给 Bug 编辑补加 updatedAt 比对（与需求/排期的乐观锁是两套并存的并发策略）。
11. **Bug 会写日志但不发通知**：这是刻意的非对称——Bug 高频单元格编辑若发通知会淹没用户；但审计追溯必须留痕。别以「Bug 没通知」为由顺手把日志也删了。
