# PostgreSQL 来源与许可记录

## 固定源码

- 项目：[postgres/postgres](https://github.com/postgres/postgres)。GitHub 仓库是官方 PostgreSQL Git 仓库的镜像，上游说明不通过该镜像接受 PR。
- 版本：PostgreSQL 18.6，官方 [18.6 Release Notes](https://www.postgresql.org/docs/release/18.6/)，发布日期 2026-08-13。
- 固定标签：[REL_18_6](https://github.com/postgres/postgres/tree/REL_18_6)
- 固定提交：[`724edf9bde9d356724ad384a2e196edc3c9f80f7`](https://github.com/postgres/postgres/tree/724edf9bde9d356724ad384a2e196edc3c9f80f7)
- 上游根版权文件：[COPYRIGHT](https://github.com/postgres/postgres/blob/724edf9bde9d356724ad384a2e196edc3c9f80f7/COPYRIGHT)，GitHub API blob `0a397648dcd3c2177acc58bd7daecd11ad64be62`。
- 许可：[PostgreSQL License](https://www.postgresql.org/about/licence/)。该许可证由固定版 COPYRIGHT 与官方许可证页面声明；第三方库和扩展各自的许可还需单独检查。
- GitHub API 于 2026-10-29 查询到 22,636 stars、仓库大小 805,959 KB。数字为当日快照，不表示实际展开体积、用户数、质量或配方覆盖。

## 固定源码设计说明

- [事务状态、提交与中止 `src/backend/access/transam/README`](https://github.com/postgres/postgres/blob/724edf9bde9d356724ad384a2e196edc3c9f80f7/src/backend/access/transam/README)
- [锁管理 `src/backend/storage/lmgr/README`](https://github.com/postgres/postgres/blob/724edf9bde9d356724ad384a2e196edc3c9f80f7/src/backend/storage/lmgr/README)
- [查询规划器 `src/backend/optimizer/README`](https://github.com/postgres/postgres/blob/724edf9bde9d356724ad384a2e196edc3c9f80f7/src/backend/optimizer/README)

只定点阅读以上说明和部分发布材料，没有完整审计源代码或测试。

## 官方文档与发布资料

以下 PostgreSQL 18 官方手册及项目页面于 2026-10-29 查阅。文档解释 18 系列；只有 release notes 明确记录 18.6 特有更新，其他功能是否逐项对应固定源码仍待核验。

- [PostgreSQL 18 手册](https://www.postgresql.org/docs/18/index.html)
- [PostgreSQL 18.6 发布说明](https://www.postgresql.org/docs/release/18.6/)
- [18.6 维护版发布公告](https://www.postgresql.org/about/news/postgresql-186-1711-1615-1424-and-19-beta-3-released-3365/)
- [官方许可证说明](https://www.postgresql.org/about/licence/)
- [SQL 语言](https://www.postgresql.org/docs/18/sql.html) 与 [数据定义](https://www.postgresql.org/docs/18/ddl.html)
- [并发控制与 MVCC](https://www.postgresql.org/docs/18/mvcc.html)
- [WAL 配置与崩溃恢复](https://www.postgresql.org/docs/18/wal-configuration.html)
- [客户端认证](https://www.postgresql.org/docs/18/client-authentication.html)
- [备份与恢复](https://www.postgresql.org/docs/18/backup.html)
- [高可用、负载均衡与复制](https://www.postgresql.org/docs/18/high-availability.html)
- [前后端协议](https://www.postgresql.org/docs/18/protocol.html)，该协议文档指出 PostgreSQL 18 支持协议 3.2。

## Recipkg 依赖

| 别名 | 固定来源 | 用途与边界 |
| --- | --- | --- |
| `quality` | [Recipkg `recipes/software-quality`](https://github.com/recipkg/recipkg/tree/7f05425ae9843b7e8ce15cb80917977eedb36bdd/recipes/software-quality)，提交 `7f05425ae9843b7e8ce15cb80917977eedb36bdd` | 数据完整性、错误恢复、代码组织和可复现性能要求；不是数据库运行时组件。 |

未将 PostgreSQL 源码、普通文档、客户端工具或外部扩展冒充为已有 Recipkg 配方依赖。所需运行时库应按具体平台构建记录并另行提炼。
