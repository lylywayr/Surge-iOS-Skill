# surge-ios-skill

Surge 的 Minis 技能：让 AI agent 通过 Surge 的 **HTTP API / MCP** 或 Mac Controller 检查和控制 Surge。

- 后端：`POST /v1/mcp`（JSON-RPC，`X-Key` 或 Bearer 鉴权），默认 `http://127.0.0.1:6171`
- 平台：MCP 支持 **iOS 6.0.0+ / Mac 6.11.0+**，需要 `http-api-mcp = true`；Mac Controller 行协议仍可用
- 实测：Surge **6.100.0 (4026)**，Controller Protocol **41**，**61 个 MCP 工具**（2026-11-14，iOS 27.0.1）
- 派生自 Surge Mac 应用自带的官方技能，做了 iOS / HTTP-MCP 适配，并按官方 MCP schema 补齐命令映射

## 安装（Minis）

```sh
cd /var/minis/skills
git clone https://github.com/lylywayr/surge-ios-skill.git surge-ios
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
surge-cli profile section get General   # 返回 content + revision
surge-cli module show <模块名>          # 官方写法；也接受 module get
surge-cli capture-session list          # 官方写法；也接受 capture sessions
surge-cli mcp tools                     # 官方 MCP 全量 schema
surge-cli mcp schema watch_events
surge-cli --raw mcp call evaluate_script args.json
```

- `surge-cli` 是命令映射客户端，不是官方 CLI；官方写法已兼容，映射没覆盖的参数用 `mcp call`。
- 61 个 MCP 工具见 `references/mcp-tools.md`；官方 CLI 对照见 `references/cli-commands.md`。
- 规则集选源与 DOMAIN-SET 见 `references/rulesets.md`。

## 平台差异

- MCP：iOS 6.0.0+ / Mac 6.11.0+，无状态 Streamable HTTP，每次 POST 返回单个 JSON；不是 JSON Lines
- `watch` 在 MCP 上是有界窗口（1–60 秒），不是无限流
- 无 MCP 端点：`plugin` / `vmnet` / `device` / `reconnect-device` / `lsp` / `managed-profile` / `unattended-upgrade` / `profile list|check`
- 无模块卸载端点（只能 App 内左滑删除）
- Profile 只能按节读写（`profile section get|set`），MCP 回写必须带 revision

## 测试

```sh
python3 scripts/test_mcp_backend.py
```

离线映射回归，不连接 Surge、不改配置。

## 更新官方技能

官方 skill 随 Surge Mac 应用发布（`/Applications/Surge.app/Contents/Resources/Skills/`），官网没有单独下载。有 Mac 时：

```sh
scripts/sync_upstream.sh <ssh主机> [--apply]
```

没有 Mac 时按官方 MCP/CLI 更新：`surge-cli --raw version` → `surge-cli mcp tools` → 对照官方 [CLI](https://manual.nssurge.com/tools/cli.html) / [HTTP API](https://manual.nssurge.com/tools/http-api.html) 修改参考与映射，并跑回归测试。

## 更新记录

- 2026-11-14（2.0.0）：按官方 MCP schema（61 工具）与 CLI 更新；修正 2024-11-05 协议下的 watch/script/profile 语义；新增 `mcp tools|schema|call`、`policy-avoid`、`module show`、`capture-session`；新增 `references/cli-commands.md`；29 项离线回归
- 2026-11-14：补充 `profile section get` 回写、`--check` 校验器滞后、规则集参考与 DoH 不抗污染
