# 来源覆盖与验证状态

**状态：提取中。** 固定目标为 PostgreSQL 18.6。已查阅官方 18.6 更新说明、部分 PostgreSQL 18 手册及几个上游设计说明；没有编译、启动服务器、运行上游测试、故障注入或独立重建。

## 固定来源

- 上游 Git 镜像：[postgres/postgres](https://github.com/postgres/postgres)
- 稳定标签：[`REL_18_6`](https://github.com/postgres/postgres/tree/724edf9bde9d356724ad384a2e196edc3c9f80f7)
- 固定提交：`724edf9bde9d356724ad384a2e196edc3c9f80f7`
- 许可证：PostgreSQL License；GitHub 仓库 API 未识别为 SPDX 许可证，许可结论依据固定源码根 `COPYRIGHT` 与 [PostgreSQL 官方许可证页面](https://www.postgresql.org/about/licence/)。
- GitHub API 于 2026-10-29 查询：22,636 stars、源码仓库大小 805,959 KB。是快照，不能表示质量、完整度或运行规模。
- PostgreSQL 19 在本次核查时仍处于 RC 阶段；标准库先固定稳定维护版本 18.6。具体发布状态以官方页面记录为准。

## 已观察

- 官方协议手册说明 PostgreSQL 18 的前后端协议为 3.2，包含启动、认证、简单/扩展查询、COPY、异步消息、请求取消和终止等消息流程。协议文件定义的消息、错误字段和编码不是本次逐项实现或测试的结果。
- 官方并发控制文档描述 MVCC 快照、隔离级别、显式锁、死锁和序列化失败；WAL 文档说明先持久化日志再写数据页并在崩溃后重放。
- 官方 18.6 发布说明给出发布日期 2026-08-13，记录本次维护修复及升级注意事项；PostgreSQL 18.5 未发布。
- 官方认证文档区分 PostgreSQL role、客户端身份与连接授权规则；备份文档区分 SQL dump、文件系统备份和连续归档。
- 固定源码 `COPYRIGHT` 存在 PostgreSQL License 文本。定点阅读 `src/backend/access/transam/README`（事务状态与提交/中止路径）、`src/backend/storage/lmgr/README`（锁管理）和 `src/backend/optimizer/README`（规划器的数据结构与路径选择）。这些设计说明不代表完整代码审阅。
- GitHub 固定标签解析为提交 `724edf9bde9d356724ad384a2e196edc3c9f80f7`；官方 API 查询的星数和仓库大小记为日期快照。

## Recipkg 依赖审阅

- `quality` 固定为 Recipkg 提交 `7f05425ae9843b7e8ce15cb80917977eedb36bdd` 中的 `recipes/software-quality`。适用于数据不变量、兼容边界、错误路径、代码组织和性能证据。它不是 PostgreSQL 运行库，也不能替代数据库行为验收。
- 未加入 `design-directions`：本配方目标接口为数据库服务、SQL、协议与 CLI，没有复用独立数据库管理 UI。
- 未加入其他软件配方作为数据库引擎依赖。编译库、操作系统、扩展和复制端是外部依赖或待提炼配方，必须按所选构建与部署配置分别记录。

## 未覆盖与未知

- 没有审阅完整 PostgreSQL 18.6 源码、上游测试、所有 SQL 语法/类型、系统视图、客户端工具或 `contrib/` 扩展。
- 没有导出可核对的 SQL feature matrix；新旧客户端协议行为、驱动差异、错误码和数据格式仍有大量缺口。
- 没有实测多会话事务、MVCC、隔离、锁、死锁、约束竞争、查询规划、执行器或大数据量性能。
- 没有验证 WAL 刷盘、进程崩溃、操作系统崩溃、掉电、磁盘故障、文件系统语义、备份恢复、时间点恢复、复制追赶和故障切换。
- 没有验证认证配置、TLS/GSS/SASL、角色继承、对象授权、扩展 ABI、编译选项、平台差异、升级工具和数据目录迁移。
- 没有任何独立实现。验收文件是计划，不是结果；官方文档和源码说明不能代替真实运行。

Recipkg 打包、锁文件、归档校验或重建提示词生成只能证明交付材料结构完整，不能证明 PostgreSQL 已重建或数据可靠。
