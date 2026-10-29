# PostgreSQL 关系数据库配方

```toml
format = "recipkg/1"

[package]
name = "postgresql"
version = "0.1.0"
kind = "software"
description = "关系型数据库系统：SQL、事务并发、持久化恢复、客户端协议、备份与复制。"
entry = "BUILD_PROMPT.md"

[dependencies.quality]
git = "https://github.com/recipkg/recipkg.git"
rev = "7f05425ae9843b7e8ce15cb80917977eedb36bdd"
subdir = "recipes/software-quality"
```

固定目标是 PostgreSQL 稳定版 18.6，官方源码标签 `REL_18_6` 对应提交 `724edf9bde9d356724ad384a2e196edc3c9f80f7`。项目按 PostgreSQL License 发布。精确来源、许可及证据状态见 `SOURCES.md` 和 `COVERAGE.md`。

目标是重建 PostgreSQL 数据库服务器及其客户端、管理工具和固定源码中随附的扩展能力，不是只实现一个 SQL 子集或 CRUD 服务。配方当前仍处于提取阶段；协议细节、SQL 边界、存储格式、恢复和扩展兼容都没有完整覆盖。

`quality` 提供数据完整性、事务失败恢复、代码组织和性能证据合同；它不是 PostgreSQL 运行时依赖。PostgreSQL 自身的系统库、编译器、加密库、平台功能和外部扩展必须按目标构建单独记录和验收。
