# Context Memory Manager

当前版本 **0.3.0-rc.2**，发布候选版。这是一个本地工具证据归档与历史上下文管理层，不是另一套 RTK 命令过滤器。

默认不需要模型 Key、账号或云服务；先保存实际观察到的结果，保留首次使用，历史压力出现后再生成可找回的精简视图。

[English / 完整说明](README.md) | [平台接入](docs/INTEGRATIONS.md) | [运维与配置（英文）](docs/OPERATIONS.md) | [验证记录](docs/RELEASE_VALIDATION.md) | [全部文档](#文档在哪)

## 先运行离线演示

需要 **Node.js 22.16 或更新版本**（Node 22 中首个 `node:sqlite` 内置 FTS5 的版本），推荐 Node 24 LTS 及以上；CMM 进程会屏蔽 Node 22 的 SQLite 实验性警告，Hook 不向宿主 stderr 输出，其他警告照常显示。解压带预构建程序的 ZIP，在项目目录打开 PowerShell：

```powershell
node .\dist\src\cli.js demo
```

如果拿到的是 Git 源码而不是 ZIP，仓库里没有 `dist` 目录，要先构建一次：

```powershell
npm ci --ignore-scripts
npm run build
```

演示使用临时存储，不访问你的真实归档，不调用付费 API。它验证首次保留、低压力不修改、历史批处理、视图稳定、日志中段搜索、完整找回和固定后恢复。

## 本地管理面板

选择已有的 CMM 存储目录启动：

```powershell
node .\dist\src\cli.js dashboard --storage "C:\已有的CMM存储目录" --open
```

提供实时活动看板、证据检索与精确下载、会话与链、模型配置与调用账本、策略和诊断维护。
只监听 `127.0.0.1`；启动链接包含一次性凭据，请保持私密。Ctrl+C 同时停止服务与数据库工作进程（再按一次强制退出）。
面板不会隐式创建空归档，也不会自动调用付费模型。[操作与边界说明](docs/DASHBOARD.md)。

## 接入一个项目

当前历史压缩主路径是 **OpenCode**：

```powershell
node .\dist\src\cli.js setup opencode --workspace "D:\MyProject" --dry-run
node .\dist\src\cli.js setup opencode --workspace "D:\MyProject"
```

setup 会根据 `opencode --version` 选择插件接口。OpenCode 2.x 可以一次安装到用户配置，所有项目生效，归档仍按项目隔离：

```powershell
cmm setup opencode --global --dry-run
cmm setup opencode --global
```

先预览，再写入配置。安装后重启 Agent，按宿主要求确认权限。不要移动安装目录；移动后需重新 setup。

| 平台 | 默认行为 | 边界 |
| --- | --- | --- |
| OpenCode 1.x / 2.x | 归档、首次保留、压力触发历史投影 | 1.x 用实验性接口，2.x 用 `context` Hook |
| Claude Code | 归档与 MCP 找回 | 入口 Bash 压缩需显式开启 |
| Codex | 原生归档与 MCP 找回 | 不声称原生历史改写 |
| Kimi Code 2.x | 用户级 Hook 按工作区归档，MCP 找回 | Kimi 只传前 2,000 个 UTF-16 单元，达到上限的结果标为 partial；不改写 |
| MCP 代理 | 转发一次、归档、保留输出 | 压缩需显式开启且工具声明只读 |

仅安装记忆 MCP 服务器不等于自动观察原生工具。搜索和诊断时必须使用相同 agent、workspace 和 storage。

## 它怎么处理证据和历史

**完整性不再混同于哈希校验。** 普通观察、上游过滤、截断片段和 RTK 导入都有来源标记。校验通过只证明本地保存的字节没有变，不会把摘要冒充完整原文。

**不再为压缩而压缩。** 默认关闭首次入口压缩；只处理当前请求真正包含的历史，低压力不改写，小收益不批处理。生成后的投影按字节复用，但不承诺模型缓存命中或账单节省。

**日志中段可搜索。** 每个输入或输出字段最多索引 8 Mi UTF-16 单元，返回索引覆盖范围。搜索不到不代表原文没有；`recall --find` 仍可定位超出索引的部分。

**评分默认确定性，模型可选。** 保留评分默认使用本地保守规则；可为 retention、capsule、chain 三种角色分别配置 OpenAI 兼容、Anthropic 或 Gemini 服务，retention 还可用本地原生 `systemone` 评分器。失败或超时统一回到保守回退，原文归档不受影响。见 [配置说明](docs/OPERATIONS.md#configuration)。

**RTK 可选互操作。** 只读导入 v0.50.0 格式的恢复数据，不执行日志提示中的命令。截断片段保留为 partial；提示关联不等于已证明的调用关系。不需要安装 RTK 才能运行 CMM。

## 从旧版升级

升级前停止 Agent，备份整个存储目录，包括数据库侧文件和 blobs。本版迁移到 schema v4，旧可执行程序不能再写入。使用 `verify` 校验、`reindex` 重建旧数据索引。旧投影标记不会被自动当成可信凭据。

旧 Windows 接入须重新运行 `setup codex`，再在 Codex 审阅并信任变更后的命令。

## 验证到哪一步

这是本地发布候选版，未发布到 npm。数字与边界以 [验证记录](docs/RELEASE_VALIDATION.md) 为准。

已经验证的：

- **Windows 全套测试（2026-10-10）**：323 项，322 通过、0 失败、1 项 Windows 文件符号链接跳过；同一构建在 Node 22.16.0 上 321 通过、2 项跳过。包含原版回归、真实旧结构迁移、字节损坏、面板 HTTP/worker 测试和实际 CLI 子进程。
- **远程 CI**：[38039102635](https://github.com/usermbzlj/context-memory-manager/actions/runs/38039102635) 在 Ubuntu/Windows/macOS × Node 22.16.0/22/24/26 共 12 个任务连续 4 次全部通过；此前的失败已修复，见验证记录。
- **离线安装包和 Windows 冒烟脚本**：离线安装包与 PowerShell 5.1/7 的 `scripts/windows-smoke.ps1` 均实际执行生成的 Codex Hook，完成原文召回和哈希校验。
- **Kimi Code 2.1.1**：在隔离目录中配合本地脚本化模型实测通过（Hook 归档、2,000 字符截断标 partial、MCP 找回、卸载还原）。
- **Codex 0.162.0-alpha.2**：能读取本项目配置并发现 5 个 MCP 工具；捕获 hook 仍需用户信任，原生捕获闭环尚待验收。
- **OpenCode 2.0.26**：以全局插件加载，在免费模型的两次合成会话中完成归档、直接调用召回工具、出站请求内的历史投影（持久化会话不变）和投影后的精确找回。

**还没有验证的：** 真实模型下的 Kimi、Claude、Codex、OpenCode 1.x，RTK 实际二进制，真实任务质量/账单对照，原生/远程评分的真实模型质量，以及用户对面板的浏览器验收。

演示的 **95.51%** 只是合成日志的字符缩减，不是任务费用或质量证明。

## 隐私

归档是本地明文，可能含源码和密钥，不要提交到 GitHub。默认不自动删除原文。更多见 [安全与隐私边界（英文）](SECURITY.md)。

## 文档在哪

现行说明（除本页外均为英文）：

| 文档 | 内容 |
| --- | --- |
| [README.md](README.md) | 英文完整说明，比本页详细 |
| [docs/INTEGRATIONS.md](docs/INTEGRATIONS.md) | 各平台的接入命令和边界 |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | 存储位置、配置、诊断与恢复、删除策略、备份升级回滚 |
| [docs/DASHBOARD.md](docs/DASHBOARD.md) | 本地管理面板的操作与边界 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 架构 |
| [docs/UPSTREAM_CONTRACTS.md](docs/UPSTREAM_CONTRACTS.md) | 上游宿主接口的依据，含 RTK 来源细节 |
| [docs/RELEASE_VALIDATION.md](docs/RELEASE_VALIDATION.md) | 验证记录，原始输出在 `docs/validation/` |
| [SECURITY.md](SECURITY.md) | 安全与隐私边界 |
| [CHANGELOG.md](CHANGELOG.md) | 各版本变更 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 参与开发 |

历史记录（保留当时的快照，其中的数字和“计划中”的说法不代表现状）：

| 文档 | 内容 |
| --- | --- |
| [docs/PROJECT_REVIEW.zh-CN.md](docs/PROJECT_REVIEW.zh-CN.md) | 2026-10-10 全面复审，含更早几次的记录 |
| [docs/DASHBOARD_PLAN.zh-CN.md](docs/DASHBOARD_PLAN.zh-CN.md) | 2026-10-09 面板方案，实际实现以 DASHBOARD.md 为准 |
| [docs/IMPLEMENTATION_REPORT.zh-CN.md](docs/IMPLEMENTATION_REPORT.zh-CN.md) | 2026-10-05 完善报告 |
| [docs/IMPROVEMENT_PLAN.zh-CN.md](docs/IMPROVEMENT_PLAN.zh-CN.md) | 2026-10-02 至 10-03 的评估与改造方案 |
| [docs/AUDIT.md](docs/AUDIT.md) | 2026-10-02 工程审计（英文） |
| [docs/legacy/](docs/legacy/) | v0.1 和 v0.2.0-rc.1 的旧文档 |
