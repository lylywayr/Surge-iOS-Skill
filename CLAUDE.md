# CLAUDE.md

本仓库的 agent 约定见 [AGENTS.md](AGENTS.md)。开始修改前先读它；核心边界：

- 本仓库只放 **Surge agent skill**（`SKILL.md`、MCP/CLI 参考、诊断、同步与测试脚本、仓库文档）。
- Surge 模块 / 面板 / 规则集 / 订阅脚本放 `lylywayr/NetWork-Module`，不要混入本仓库。
- 官方 Mac 技能包版本、MCP 工具数、测试结果以 `AGENTS.md` 的流程重新核对，不凭记忆。
- 提交前跑 `python3 scripts/test_mcp_backend.py`；不提交密码、Profile dump 或抓包原文。
