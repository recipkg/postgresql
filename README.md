# PostgreSQL · Recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1438104561.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872253000&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

**为关系、事务和持久化恢复建立可审阅的重建配方。**

[![GitHub stars](https://img.shields.io/github/stars/postgres/postgres?style=social)](https://github.com/postgres/postgres)
[![PostgreSQL License](https://img.shields.io/badge/license-PostgreSQL-blue)](https://www.postgresql.org/about/licence/)
[![Recipkg](https://img.shields.io/badge/Recipkg-recipe-5b6ee1)](https://github.com/recipkg/standard-library)

[标准库](https://github.com/recipkg/standard-library) · [配方](RECIPE.md) · [构建提示词](BUILD_PROMPT.md) · [验收计划](ACCEPTANCE.md) · [覆盖记录](COVERAGE.md) · [来源与许可](SOURCES.md)

## 系统主链路

```mermaid
flowchart LR
    C[SQL 客户端] <-->|前后端协议| S[会话与认证]
    S --> P[解析 · 规划 · 执行]
    P <--> T[事务 · MVCC · 锁]
    T <--> D[表与索引存储]
    T --> W[WAL · 检查点]
    W --> R[崩溃恢复与复制]
    D --> B[备份与恢复工具]
    P --> E[扩展与过程语言]
```

图示根据 PostgreSQL 18 官方手册和固定源码设计说明整理，描述需要还原的系统职责；不表示该配方已实现或性能已验收。

## 固定目标

- 上游：[PostgreSQL 18.6](https://github.com/postgres/postgres/tree/724edf9bde9d356724ad384a2e196edc3c9f80f7)
- 固定提交：`724edf9bde9d356724ad384a2e196edc3c9f80f7`
- 上游许可证：PostgreSQL License
- 2026-10-29 星数快照：22,636；星数不等于配方覆盖或数据库可靠性
- 标准库分类：数据与存储 / 关系数据库

本仓库仅保存 Markdown 配方，不包含 PostgreSQL 源码、数据库文件或安装脚本。配方处于**提取中**，未启动上游服务器，也未独立重建。完整性、恢复和兼容缺口见 [COVERAGE.md](COVERAGE.md)。

## 依赖

| 别名 | 用途 | 边界 |
| --- | --- | --- |
| `quality` | 数据完整性、错误恢复与性能证据合同 | 不是 PostgreSQL 运行库 |

编译器、操作系统接口、加密库、文件系统和外部扩展按构建目标单独固定。数据库工具、客户端协议与复制能力属于目标自身，不当成第三方配方依赖。

## 检查配方包

```sh
out_dir="$(mktemp -d)"
recipkg pack . -o "$out_dir/postgresql-0.1.0.recipe.tar.gz"
recipkg check "$out_dir/postgresql-0.1.0.recipe.tar.gz"
recipkg build "$out_dir/postgresql-0.1.0.recipe.tar.gz" --lang zh-CN --output "$out_dir/build.md"
```

这些命令只检查配方材料和递归依赖，不能证明 PostgreSQL 已经重建或备份可恢复。
