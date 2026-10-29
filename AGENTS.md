# PostgreSQL · Recipkg 配方维护

- 固定目标为 PostgreSQL 18.6，标签 `REL_18_6`，提交 `724edf9bde9d356724ad384a2e196edc3c9f80f7`。
- 先读 `RECIPE.md`、`BUILD_PROMPT.md`、`ACCEPTANCE.md`、`COVERAGE.md` 和 `SOURCES.md`。
- `COVERAGE.md` 中的未知项和未测试路径属于当前目标；不能把示例 SQL、文档或包检查写成兼容结果。
- 区分源码、文档、上游运行、独立实现、崩溃恢复、备份恢复和性能测量证据。
- 配方归档仅包含 UTF-8 Markdown；不得添加实现源码、二进制、真实数据库目录、凭据或安装钩子。
- `quality` 是软件质量合同，不是运行时服务；依赖扩展和编译组件须逐项固定。
- 运行破坏性数据库、断电或数据恢复场景时只使用可丢弃隔离数据目录。
