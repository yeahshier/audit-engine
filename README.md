# audit-engine
最小化单机版智能账目审计分析系统  - 严格遵循 DDD 分层：`domain` / `application` / `infrastructure` / `interfaces`。 - 所有 TypeScript 文件必须 `export interface`（或与模块导出策略一致地导出类型契约），并使用 Zod 做运行时校验与类型推导。 - 审计准则插件必须实现 `AuditPlugin` 接口（含 `standard` 字段）。 - 所有重计算必须放入 Worker 线程（Web Worker / Node worker_threads 等），不得阻塞主线程/UI。 - 跨账户分析必须同时包含：**交易匹配**、**Tarjan 环检测**、**Benford 独立计算**
