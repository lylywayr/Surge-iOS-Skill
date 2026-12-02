# AGENTS.md — Surge skill 仓库约定

> 面向所有自动化 agent（Minis、Claude Code、Codex、Copilot、Cursor、Gemini CLI 等）。
> 在修改、提交或发布本仓库之前，先读完本文件。

## 0. 一句话规则

只要做的是 **Surge 的 agent skill**——`SKILL.md`、MCP/CLI 参考、诊断文档、同步脚本、回归测试、README——就落在本仓库：

```
https://github.com/lylywayr/Surge-iOS-Skill
```

**不要**把 skill 内容放进 `NetWork-Module` 或其他仓库；反过来，Surge 模块（`.sgmodule`）、信息面板、规则清单、订阅脚本、配置片段属于 `NetWork-Module`，不要塞进本仓库。两个仓库的边界是「agent 怎么操作 Surge」与「Surge 跑什么模块/规则」。

仓库旧名 `surge-ios-skill` 由 GitHub 自动重定向到新名；新链接、raw 地址、README 一律使用 `Surge-iOS-Skill`。

## 1. 仓库结构

```text
Surge-iOS-Skill/
├── README.md                     仓库说明、安装、更新记录
├── AGENTS.md                     本文件（agent 约定）
├── CLAUDE.md                     指向本文件的短入口
├── .github/copilot-instructions.md
├── SKILL.md                      Minis 加载的技能正文（保持可移植）
├── references/
│   ├── command-reference.md      官方 CLI 参考（§1.1 为 Minis 适配）
│   ├── mcp-tools.md              由运行时 tools/list 生成，禁止手改工具清单
│   ├── cli-commands.md           官方 CLI / MCP / 本技能命令对照
│   ├── manual-index.md           官方手册入口
│   ├── diagnostics.md            路由、DNS、日志、抓包、性能诊断
│   ├── rulesets.md               规则集选源与 DOMAIN-SET
│   ├── plugin-authoring.md       官方插件文档（macOS 专用，只读）
│   └── UPSTREAM_VERSION          上次同步的官方 Mac 包版本
└── scripts/
    ├── surge_cli.py              Minis 命令映射客户端
    ├── surge_mcp.py              HTTP API / MCP 后端
    ├── sync_upstream_zip.sh      无 Mac 时下载官方 Mac 包并比对
    ├── sync_upstream.sh          有 Mac 时 SSH 拉取
    ├── test_mcp_backend.py       离线回归（不连 Surge）
    └── test_policy_descriptor.py 未入库节点的连通性测试
```

## 2. 事实来源的优先级

发生冲突时按这个顺序判断，**不要凭记忆或旧文档猜**：

1. 当前实例的运行时 schema：`surge-cli mcp tools`、`surge-cli mcp schema <tool>`
2. 官方手册：<https://manual.nssurge.com/>（`llms.txt` 是纯文本索引）
3. Surge Mac 应用内置的官方 skill（`Surge.app/Contents/Resources/Skills/surge/`，用 `sync_upstream_zip.sh` 获取）
4. 本仓库的参考文档

- 官方 `SKILL.md` **永不自动覆盖**。它是给 Mac + 官方 `surge-cli` 二进制写的（`/Applications` 路径、`plugin`/`vmnet`/`device`、流式 `hasMore`），照抄会引用 iSH 里不存在的命令。只手工合并新增工作流。
- `references/command-reference.md` 可以整份同步，但必须保留 §1.1 的 Minis 适配说明（MCP、默认 6171、`mcp tools|schema|call`）。
- 官方 Mac 包版本以 `Info.plist` 的 `CFBundleShortVersionString (CFBundleVersion)` 为准，写进 `references/UPSTREAM_VERSION`；不要把 iOS core 版本（如 6.13.0）当成 Mac 技能包版本。

## 3. 更新技能的固定流程

按顺序做，缺一步视为未完成：

1. `surge-cli --raw version` 记录 Surge build、Controller Protocol、core 版本。
2. `surge-cli mcp tools` 导出当前 `tools/list`，对比 `references/mcp-tools.md` 的**工具数、名称、必填/可选参数**。数量不一致时重新生成，不允许手改一两行凑数。
3. `scripts/sync_upstream_zip.sh`（无 Mac）或 `scripts/sync_upstream.sh <host>`（有 Mac）比对官方包；加 `--apply` 才写 `command-reference.md` / `plugin-authoring.md` / `UPSTREAM_VERSION`。
4. 同步修改 `SKILL.md` 正文、参考表、`README.md` 中的工具数与版本记录；三处数量必须一致。
5. 跑 `python3 scripts/test_mcp_backend.py`，要求全绿；再做只读实机冒烟（`status`、`profile current`、`rule match`、`mcp tools`）。
6. 版本号 patch +1（`SKILL.md` 的 `version:`），在 README「更新记录」写清改了什么、依据哪个版本。
7. 一次逻辑一个提交，推送后复查远端文件大小/工具数。

**当前基线（2026-12-02）**：Surge iOS 6.100.0 build 4048，Controller Protocol 46，64 个 MCP 工具，core 6.13.0；官方 Mac 包 6.12.0 (12900)；30 项离线回归。版本变化后以运行时为准并更新这段基线。

## 4. `SKILL.md` 的写作边界

- 保持可移植：**不写**仓库名、分支、推送命令、CI、个人路径、本机环境变量值。仓库/流程内容放 README 和本文件。
- 只写 agent 操作 Surge 需要的东西；官方语法细节放 `references/`，正文保持精简。
- 命令必须区分三类：
  - 官方 `surge-cli`（Mac 二进制）
  - 本技能的 `surge-cli`（命令映射，不是官方 CLI）
  - 只能 `mcp call` 的官方 MCP 工具（如 `get_diagnostic_settings`、`set_diagnostic_setting`）
- 已知易错语义必须保留：MCP 是单次 JSON、`watch` 1–60 秒有界窗口、结果约 256 KiB 会截断、`profile section` 回写要 revision、`rule explain` 的结论字段不是 `steps`、`policy avoid` 是软避让。
- 不泄露 `dump profile`、代理密码、订阅地址、API key；示例用占位符。

## 5. 验证与提交

- 声称「已修复 / 已通过 / 已同步」之前，必须运行对应命令并读过输出；没有新证据就不下结论。
- 离线测试：`python3 scripts/test_mcp_backend.py`。涉及映射的改动必须先补失败用例。
- 实机只读命令可以跑；写操作（改 profile、切模式、启停模块、重启引擎、抓包）只在用户明确要求时做，并先记录原状态。
- 不追加 `reload`；`profile section set` 自己会校验并重载。临时规则只清理自己加的。
- 提交信息用 `feat(skill):` / `fix(skill):` / `docs:` / `chore:`，首行说明结果，正文写依据（版本、工具数、测试）。
- 不用 `--force` 推送；不改写已发布的历史。

## 6. 安全

- `SURGE_CLI_PASSWORD` 只从环境变量或 `--password-stdin` 读取，**不入库、不进 argv、不进日志、不进回复**。
- 不把 `dump profile` / 抓包内容 / 脚本日志原文提交或贴出；需要排查时先脱敏。
- `--check` 会把文件上传到 `services.nssurge.com`：不自动上传当前 Profile，含凭据时用脱敏副本并告知用户。
- API key 等于 Surge 的完全控制权（含运行脚本、停 Surge）；只在可信网络监听，未开 TLS 时视为明文。
- 本仓库是公开仓库：任何提交前先 `rg -n 'password|token|secret|http-api'` 自检。

## 7. 与其他仓库的关系

| 内容 | 仓库 |
|---|---|
| Surge agent skill、MCP/CLI 参考、诊断文档、同步/测试脚本 | **本仓库** |
| Surge 模块（`.sgmodule`）、面板、脚本订阅 | `lylywayr/NetWork-Module` |
| 规则清单 / 规则集 / 配置片段 | `lylywayr/NetWork-Module/<客户端>/Rules/` |

用户当次明确指定仓库或说「先别上传」时，以用户当次指令为准；否则按上表。
