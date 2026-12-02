# pm-system 项目 Code Wiki

> 面向新加入 / 接手本仓库的开发者的工程知识库。本文档基于仓库当前源码逐项核对整理：
> `backend/`（Spring Boot 4.1.1，134 个 Java 源文件）与 `frontend/`（Vue 3 + TypeScript，74 个 `src` 文件，含测试）。
> 最近核对：2026-12-02。

---

## 1. 项目一句话概述

**pm-system 是一套前后端分离的内部项目管理系统**，覆盖研发管理主链路：
**需求立项 → 月度排期 → 状态派生 → Bug 跟踪（Excel 化表格编辑）→ 统计分析**，
并内置项目/成员管理、人员管理、工作日历、站内通知、操作日志、全局搜索、工作台、附件上传、首次登录强制改密等支撑能力。

## 2. 技术栈总览

| 层 | 技术 | 版本 / 说明 |
|------|------|------|
| 前端框架 | Vue 3 + TypeScript | Composition API；`vue-tsc` 严格类型检查 |
| 前端构建 | Vite | 5.x |
| UI 组件 | Element Plus | 2.14（全量注册 + 中文语言包） |
| 表格 | vxe-table / vxe-pc-ui | 4.x（排期矩阵页、Bug 列表页局部引入） |
| 图表 | ECharts | 6.x（工作台 / 统计报表按需引入） |
| 富文本 | wangEditor | 5.x（需求描述图文混排） |
| 状态管理 | Pinia | 4.x（用户会话） |
| 路由 | Vue Router | 4.x（history 模式 + 全局守卫） |
| HTTP | Axios | 统一实例 + 请求/响应双拦截器 |
| 后端框架 | Spring Boot | 4.1.1（Java 17；Spring Framework 7 / Jackson 3） |
| ORM | MyBatis-Plus | 3.5.17（`spring-boot4-starter` + 分页插件） |
| 数据库 | MySQL | 8.x，`pm_system` 库，13 张业务表 |
| 缓存 | Redis | 需求 / Bug 编号流水号（`INCR`） |
| 认证 | JWT（jjwt 0.11.5）+ BCrypt | 自定义拦截器，未引入完整 Spring Security |
| 测试 | JUnit 6 / Testcontainers / Vitest / Playwright / k6 | 单元 + 集成 + E2E + 性能冒烟 |
| 部署 | Docker / Docker Compose / Nginx | 前端容器托管 SPA 并反向代理 `/api`、`/upload` |

## 3. 目录结构

```
pm-system/
├── settings.xml                 # Maven 阿里云镜像配置
├── docker-compose.yml           # 生产编排：frontend / backend / mysql / redis
├── docker-compose.e2e.yml       # E2E 依赖：MySQL + Redis
├── contracts/openapi.json       # 前后端接口契约唯一事实来源
├── backend/                     # Spring Boot 后端
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd          # Maven Wrapper
│   ├── Dockerfile               # 多阶段构建（Maven → JRE）
│   └── src/
│       ├── main/java/com/pm/
│       │   ├── PmApplication.java   # 启动类（@MapperScan + @EnableScheduling）
│       │   ├── controller/          # 13 个 REST Controller
│       │   ├── service/ (+impl)     # 14 个 Service 接口 + 14 个实现
│       │   ├── mapper/              # 13 个 MyBatis-Plus Mapper
│       │   ├── entity/              # 13 个实体（对应 13 张表）
│       │   ├── dto/                 # 23 个入参 DTO（含少量登录/用户 VO）
│       │   ├── vo/                  # 30 个出参 VO
│       │   ├── config/              # 4 个配置类（Web / MyBatis-Plus / 文件 / Clock）
│       │   ├── security/            # JWT 工具、登录拦截器、当前用户助手
│       │   ├── common/              # 统一返回、异常、常量
│       │   └── task/                # 需求状态全量对账定时任务
│       ├── main/resources/
│       │   ├── application.yml      # 端口 / 数据源 / Redis / JWT / 附件目录
│       │   └── db/                  # init.sql + 2 个迁移脚本
│       └── test/                    # 单元测试、架构守护、契约测试、Testcontainers 集成测试
├── frontend/                    # Vue 3 前端
│   ├── package.json / vite.config.ts / playwright.config.ts / vitest.config.ts
│   ├── Dockerfile / nginx.conf  # 构建产物 + SPA fallback + /api 反向代理
│   ├── e2e/                     # Playwright E2E 与本地编排脚本
│   ├── perf/                    # k6 性能冒烟
│   └── src/
│       ├── main.ts / App.vue
│       ├── router/              # 路由表 + 可单测的 authGuard
│       ├── stores/user.ts       # Pinia 会话（token / userInfo / forceChangePwd）
│       ├── api/                 # request.ts + 13 个领域 API 模块
│       ├── layout/MainLayout.vue# 侧边栏 + 顶栏（全局搜索 / 通知轮询）
│       ├── components/          # 4 个公共组件
│       ├── constants/           # 工种、需求状态/优先级、Bug 处理/验收进度
│       ├── utils/               # 排期、Bug、需求表单纯函数
│       └── views/               # Login + ChangePassword + module/ 下 11 个业务页
├── infra/ansible/               # 服务器基线、审计与漂移检查 playbook
├── scripts/                     # deploy.sh / rollback.sh / 镜像转存等
└── .github/workflows/           # 测试门禁、构建部署、基础镜像刷新
```

## 4. 文档导航

| 文档 | 内容 |
|------|------|
| [01-architecture.md](01-architecture.md) | 整体架构：分层结构、请求链路、核心业务流程、角色权限、横切机制 |
| [02-backend-modules.md](02-backend-modules.md) | 后端模块职责：13 个 Controller 全量接口清单 + Service 职责 + 通知/日志常量 |
| [03-database-design.md](03-database-design.md) | 数据模型：13 张表结构、ER 关系、需求状态派生化口径、编号规则 |
| [04-security-auth.md](04-security-auth.md) | 安全与鉴权：JWT 链路、三层权限模型、统一响应、错误码、并发控制 |
| [05-frontend-modules.md](05-frontend-modules.md) | 前端模块：路由/守卫/状态/API 层/页面/公共组件/已知缺口 |
| [06-key-classes.md](06-key-classes.md) | 关键类与函数：核心 Service 方法、Mapper 自定义 SQL、前端关键实现、易踩雷区 |
| [07-dependencies.md](07-dependencies.md) | 依赖关系：Maven / npm 依赖明细、内部模块依赖图、前后端耦合点、测试体系 |
| [08-run-deploy.md](08-run-deploy.md) | 运行方式：本地启动、配置、打包、Docker Compose 部署、CI、FAQ |
| [09-state-derivation.md](09-state-derivation.md) | 需求状态派生化：纯函数规则、排期组聚合、写路径对账、定时兜底 |

## 5. 核心领域概念

系统围绕 4 个核心业务实体展开：

1. **项目（Project）**：研发单元，含 2-6 位大写字母缩写 `code`（编号前缀），**创建者即项目经理（PM）**。成员通过 `project_member` 挂载，按「工种」建行——一人可挂多个工种 = 多行。六个工种：策划 PLANNER / 前端 FE / 后端 BE / 运维 OPS / 测试 QA / UI。**PM 是角色不是工种**，不写入 `project_member`。
2. **需求（Requirement）**：从属项目，编号 `REQ-{项目缩写}-{4位流水}`（Redis INCR 生成）。状态是**「排期数据 + 当前日期」的实时派生投影**（见 [09-state-derivation.md](09-state-derivation.md)），有效取值 `PENDING → DEV → TEST → ARCHIVING → ARCHIVED`（终态）或 `CANCELLED`（终态）。仅**归档 / 取消**是人工落库决定，其余阶段由 `RequirementStageService` 对账写入。
3. **排期（Schedule）**：月度排期表（`schedule_month`，一年一月一张）→ 排期行（`schedule_row`，需求 × 工种 × 负责人，由需求参与人生成）→ 排期格子（`schedule_cell`，按日填写工作量 0~1、0.1 步进，稀疏存储）。**排期组 = 同（需求, 工种, 负责人）跨全部月份的行集合**，工期组内共用、已排 = 组内跨月格子之和。计划工期超出当月可排日自动**跨月顺延**。
4. **Bug**：从属项目，编号 `BUG-{项目缩写}-{4位流水}`（Redis INCR 生成）。采用**Excel 化编辑模型**：进入页面先选项目，列表/归档表双 Tab 一页全量展示，所有登录用户可直接在单元格内编辑未归档行（最后写入胜出，无乐观锁）；归档/重新打开限项目经理或管理员（重新打开会清空处理与验收进度）；删除所有人可用。**Bug 变更会写操作日志，但不发站内通知**。

## 6. 请求链路总览

```
浏览器（Vue 3 SPA）
  │  axios baseURL=/api，请求头 Authorization: Bearer <token>
  ▼
Vite dev proxy / Nginx
  │  /api/**      → Spring Boot :8080
  │  /upload/**   → Spring Boot 静态资源映射
  ▼
JwtInterceptor（/api/**，白名单 /api/auth/login）
  │  解析 token → request.setAttribute("userId"/"username")
  ▼
Controller（@Valid 参数校验、CurrentUser 取当前用户）
  ▼
Service + Impl（权限、事务、业务规则、状态对账、日志、通知）
  ▼
Mapper（MyBatis-Plus BaseMapper + 少量注解 SQL）
  ▼
MySQL（13 张表） / Redis（编号流水号）
```

## 7. 快速开始

```bash
# 1. 初始化数据库（建库 + 13 张表 + 种子管理员 admin/Pm@123456）
mysql -uroot -p < backend/src/main/resources/db/init.sql

# 2. 启动后端（默认 8080；需本机 MySQL root/123456、Redis 密码 123456）
cd backend && ./mvnw spring-boot:run

# 3. 启动前端（默认 5173）
cd frontend && npm install && npm run dev

# 4. 浏览器访问 http://localhost:5173，使用 admin / Pm@123456 登录
```

网络受限时可加 `-s ../settings.xml` 走阿里云镜像；生产 / 联调部署见 [08-run-deploy.md](08-run-deploy.md)。

## 8. 当前实现状态速览

| 模块 | 状态 |
|------|------|
| 登录认证 / 人员管理 / 项目与成员管理 | ✅ 完整实现 |
| 需求管理（富文本、参与人、附件、日志、取消/归档） | ✅ 完整实现 |
| 排期管理（月矩阵、格子编辑、跨月顺延、状态派生对账、需求移除、退出拦截） | ✅ 完整实现（系统最复杂模块） |
| Bug 管理（Excel 化列表、归档表、截图/视频、逐格编辑、操作日志） | ✅ 完整实现 |
| 工作日历 / 站内通知 / 附件上传 | ✅ 完整实现 |
| 首次登录强制改密 | ✅ 完整实现 |
| 工作台 Dashboard | ✅ 完整实现（`/api/dashboard`） |
| 统计报表 Reports | ✅ 完整实现（`/api/reports`，前端 ECharts） |
| 全局搜索 | ✅ 完整实现（`/api/search`，四类聚合各 5 条） |
| 操作日志 | ✅ 完整实现（`/api/operation-logs`） |
| 404 路由 | ⚠️ 未定义 catch-all，未知路径渲染空白 |
| 操作日志路由守卫 | ⚠️ `meta.pmOrAdmin` 未在守卫中消费，仅靠菜单显隐 + 后端数据范围过滤 |

## 9. 阅读约定

- 文中文件路径相对仓库根目录；后端包根 `com.pm`，前端源码根 `frontend/src`。
- 接口统一响应体 `{code, message, data}`：成功 `code=200`；业务错误 HTTP 恒 200（除兜底 500），靠业务码区分（400/401/403/404/409/500）。
- **PM** = 项目经理 = 项目创建者（`project.creator_id`），不是工种；列表/详情 VO 中的 `myRole: string[]` 含 `PM` 或工种码，空数组 = 只读。
- **需求 `status` 是派生值**：排期数据 + 日期是唯一真相源，写路径统一经 `RequirementStageService.syncStage` 对账；`READY` 不再是存储阶段，仅保留历史兜底。
- 「已排」= `SUM(schedule_cell.value)`，不落库；「空格子」不落库。
