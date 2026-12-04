# Surge 6.13 新配置项

来源：官方 Mac appcast 6.13.0（13000）发布说明 + 官方手册。iOS 6.100 对应 core 6.13.0，写法两边一致；本地 iSH 侧只能读写 profile 文本，不能替用户点编辑器开关。

## TLS 客户端指纹（取代旧 uTLS）

- 参数：`client-fingerprint`，作用于 TLS-over-TCP 代理：HTTPS、SOCKS5-TLS、HTTP/2、TrustTunnel、Trojan、AnyTLS，以及带 TLS 或 REALITY 的 VMess / VLESS。
- 取值：`apple-26`（Safari 与 iOS/macOS 26 应用）、`chromium-155`（Chrome）、`auto`（默认，当前等同 `apple-26`）、`none`（旧的裸 ClientHello）。
- 未写 `alpn` 时，这些连接默认同时提供 HTTP/2 与 HTTP/1.1，与浏览器一致。
- 分享链接里的 uTLS 指纹名会映射到这些值。写旧字段 `tls-fingerprint` 无效。
- 想复现「以前握手能过、现在不行」的老行为，用 `none`。

## ECH

- 参数：`ech-config`，值为服务端给的 ECHConfigList（Base64）。TLESS/QUIC 类代理都支持。
- 配置不可用时连接直接失败，不会退回明文 ClientHello —— 排查时不要以为是网络问题。
- 服务端拒绝 ECH 时，报错里带服务端 retry config，用它更新 `ech-config`。
- **不能与 REALITY 同时使用。**

## REALITY 的 ML-DSA-65 校验

- 参数：`reality-mldsa65-verify`，值为服务端 `mldsa65Seed` 对应的 ML-DSA-65 公钥。
- 设了它，服务端每次握手都必须签名，缺签名或不匹配即失败。
- 分享链接里对应 `pqv`；Mac/iOS 编辑器里叫「ML-DSA-65 Public Key」。
- 与 6.12 之前的写法兼容：不设该参数就仍只校验 `public-key` + `short-id`。
- **来源限制**：这条只出现在 6.13.0 发布说明里，公开手册（`policies/tls.md`、`policies/vless.md`）尚未收录该参数名；在线校验服务当前跑 core 6.12.0，也不认它。要落地到 profile 前先用本机 `profile section set` 写一节实测，不要凭发布说明直接改生产配置。

## Tailscale

- `listen-port`：固定直连 UDP 端口（编辑器中可选），便于没有 UPnP 的路由器做端口转发；端口占用时回退随机端口并告警。
- `magic-dns-short-name`：开启后可直接用裸节点名（如 `nas`）解析并走 tailnet；默认关闭，因为裸名可能抢占本地同名主机。
- DNS 不可达时会告警（`dns-server`、tailnet 分配的 resolver、Split DNS 的 nameserver），点名具体服务器；问题消失后自动清除。

## WireGuard

- `private-key-keystore-name`：从 Keystore 取私钥，profile 里不再出现 `private-key`，同步/分享/导出都不带私钥。
- 首次解锁前读不到 key 时会报 Keystore 条目名，策略在下次连接或测试时重试。
- Keystore 导出：Mac 用保存面板、iOS 用分享面板，PKCS#12 口令在导出时显示。

## MitM

- 新生成的 CA 改用 ECDSA P-256（名字形如 `Surge Generated CA <ID> (ECDSA P-256)`），主机证书跟随 CA 的密钥类型；已有 RSA CA 照旧工作。

## 其他影响配置的参数

- `ecn`：现在也作用于 macOS 15+ / iOS 18+ 的 TCP 代理（`true`/`false`/Auto）。
- Smart Group 3.0：无需改配置，但会考虑传输速度（首 MB 耗时）并在明显变慢时换策略；策略选择更稳定，不可用策略更早被绕开。
- SSH 策略优先 `mlkem768x25519-sha256`，不支持时回落 `curve25519-sha256`。

## 设备级诊断设置（不在 profile 内）

`log-level`、`log-file-size-limit`、`debug-cpu-usage`、`ponte-debug-notification` 是每台设备的设置：
`surge-cli diagnostic-setting list | get <name> | set <name> <value>`、`GET/POST /v1/diagnostic-settings`、MCP `get_diagnostic_settings` / `set_diagnostic_setting`，以及 Mac 的 Diagnostic Settings 标签页、iOS 的「更多 → 诊断」。
profile 里的同名旧 key（含 `debug-memory-usage`）从 6.13 起被忽略并在保存时移除。
