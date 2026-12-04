# Surge-iOS-Skill

Surge 的 Minis 技能：让 AI agent 通过 Surge 的 **HTTP API / MCP** 或 Mac Controller 检查和控制 Surge。

> 仓库约定见 [AGENTS.md](AGENTS.md)：本仓库只放 Surge **agent skill** 相关文件；Surge 模块、面板、规则集、订阅脚本请放 `lylywayr/NetWork-Module`。

- 后端：`POST /v1/mcp`（JSON-RPC，`X-Key` 或 Bearer 鉴权），默认 `http://127.0.0.1:6171`
- 平台：MCP 支持 **iOS 6.0.0+ / Mac 6.11.0+**，需要 `http-api-mcp = true`；Mac Controller 行协议仍可用
- 实测：Surge **6.100.0 (4048)**，core **6.13.0**，Controller Protocol **46**，**64 个 MCP 工具**（2026-12-02，iOS 27.0.1）
- 派生自 Surge Mac 应用自带的官方技能，做了 iOS / HTTP-MCP 适配，并按官方 MCP schema 补齐命令映射

## 安装（Minis）

```sh
cd /var/minis/skills
git clone https://github.com/lylywayr/Surge-iOS-Skill.git surge-ios
ln -sf /var/minis/skills/surge-ios/scripts/surge_cli.py /usr/local/bin/surge-cli
chmod +x /var/minis/skills/surge-ios/scripts/surge_cli.py
```

没有 git 时，直接下载 zip 解压到 `/var/minis/skills/surge-ios`。

## 配置

1. Surge → 设置 → 通用 → HTTP API，开启并记录密码
2. 打开 MCP Server（`http-api-mcp = true`）
3. Minis 环境变量里加 `SURGE_CLI_PASSWORD`

## 用法

```sh
surge-cli status
surge-cli policy-group list
surge-cli policy-avoid list            # 官方写法；也接受 policy avoid
surge-cli rule match www.google.com
surge-cli rule explain https://x       # 结论取 rule-policy / matched-sub-rules
surge-cli profile section get General   # 返回 content + revision
surge-cli module show <模块名>          # 官方写法；也接受 module get
surge-cli capture-session list          # 官方写法；也接受 capture sessions
surge-cli mcp tools                     # 官方 MCP 全量 schema
surge-cli mcp schema watch_events
surge-cli --raw mcp call evaluate_script args.json
```

- `surge-cli` 是命令映射客户端，不是官方 CLI；官方写法已兼容，映射没覆盖的参数用 `mcp call`。
- 64 个 MCP 工具见 `references/mcp-tools.md`；官方 CLI 对照见 `references/cli-commands.md`。
- 规则集选源与 DOMAIN-SET 见 `references/rulesets.md`。

## 平台差异

- MCP：iOS 6.0.0+ / Mac 6.11.0+，无状态 Streamable HTTP，每次 POST 返回单个 JSON；不是 JSON Lines
- `watch` 在 MCP 上是有界窗口（1–60 秒），不是无限流
- 无 MCP 端点：`plugin` / `vmnet` / `device` / `reconnect-device` / `lsp` / `managed-profile` / `unattended-upgrade` / `profile list|check`
- 无模块卸载端点（只能 App 内左滑删除）
- Profile 只能按节读写（`profile section get|set`），MCP 回写必须带 revision

## 诊断陷阱

`rule explain` / `match_rule` 的结论在 `rule-policy`、`final`、`matched-sub-rules`、`rule` 字段；
**`steps` 在 `explain=true` 时恒为空数组**，拿它拼结论会一律显示 FINAL。
规则集内的 IP 索引与 ASN 索引只在 `matched-sub-rules` 里出现（如 `IP-ASN,4837`）。

## 测试

```sh
python3 scripts/test_mcp_backend.py
```

离线映射回归，不连接 Surge、不改配置。

## 更新官方技能

官方 skill 只随 Surge Mac 应用发布（`Surge.app/Contents/Resources/Skills/surge/`），没有单独下载，但 Mac 包本身是公开 zip：

```sh
scripts/sync_upstream_zip.sh           # 下载官方 zip、解包、与本地 diff
scripts/sync_upstream_zip.sh --apply   # 写入 command-reference.md / plugin-authoring.md
```

没有网络下载条件时，也可按 `surge-cli --raw version` → `surge-cli mcp tools` → 对照官方 [CLI](https://manual.nssurge.com/tools/cli.html) / [HTTP API](https://manual.nssurge.com/tools/http-api.html) 手工更新，并跑回归测试。

官方 `SKILL.md` 永不自动覆盖：它是给 Mac + 官方 `surge-cli` 二进制写的（`/Applications` 路径、`--remote`、`plugin`/`vmnet`/`device`、流式 `hasMore`），照抄会引用 iSH 里不存在的命令。

## 更新记录

- 2026-12-02（仓库）：更名为 `Surge-iOS-Skill`；新增 `AGENTS.md`、`CLAUDE.md`、`.github/copilot-instructions.md`，明确「skill 在本仓、模块/规则在 NetWork-Module」的边界
- 2026-12-04（2.3.0）：同步官方 **Surge 6.13.0 (13000)** 包 —— `diagnostic-setting`（设备级日志/调试设置，profile 里的旧 key 已废弃）、TLS `client-fingerprint` / `ech-config` / REALITY ML-DSA-65、Tailscale `listen-port` 与 `magic-dns-short-name`、WireGuard `private-key-keystore-name`、ECDSA P-256 MitM CA；新增 `references/surge-613.md`；MCP 映射补 `get_diagnostic_settings` / `set_diagnostic_setting`，回归 34 项；`sync_upstream_zip.sh` 支持 `SURGE_SKILL_ZIP_URL` 跟内测包
- 2026-12-02（2.2.2）：重新生成 `references/mcp-tools.md` 到 **64 工具**，补 `get_diagnostic_settings` / `set_diagnostic_setting` / `restart_ponte_server`；修正 `UPSTREAM_VERSION` 为官方 Mac 包 **6.12.0 (12900)**；移除本地遗留的 `UPSTREAM_VERSIONCNmOIG`
- 2026-12-02（2.2.1）：适配 build 4048 / 协议 46 / 64 工具；`references/diagnostics.md` 补 `rule explain` 字段契约（`steps` 恒空，ASN 只在 `matched-sub-rules`）；正文移除仓库与推送流程等环境内容
- 2026-11-19（2.2.0）：适配 build 4034 / 协议 45 / 62 工具；补 `rulesets.md`、`plugin-authoring.md`、`sync_upstream_zip.sh`
- 2026-11-14（2.0.0）：按官方 MCP schema（61 工具）与 CLI 更新；修正旧协议下的 watch/script/profile 语义；新增 `mcp tools|schema|call`、`policy-avoid`、`module show`、`capture-session`、`references/cli-commands.md`
