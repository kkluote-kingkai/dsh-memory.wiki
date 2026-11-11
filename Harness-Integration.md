# 多 harness 接入

主推路径：**MCP 直挂**——各端共性都是挂载同一个 stdio MCP server（`python -m md_cg.mcp_server`），不依赖任何插件系统。差异只在**纪律注入方式**。

| 端 | 目录 | 纪律注入 | 自动记忆钩子 | 会话隔离 |
|---|---|---|---|---|
| DSH（全功能端） | `dsh/` | `cordis.patch.yml` `personaPrefix`（compact · 每轮） | ✅ session/event hook 自动转录 | ✅ session5_resolve（需 `zstandard`） |
| CodeBuddy | `codebuddy/` | 项目根 `CODEBUDDY.md`（full · 会话起始） | 靠归档纪律 | — |
| ZCode | `zcode/` | 项目根 `AGENTS.md`（full · 会话起始） | 靠归档纪律 | — |
| Codex CLI | `codex/` | 项目根 `AGENTS.md`（full · 会话起始） | 靠归档纪律 | — |
| Claude Code | `claude/` | 项目根 `CLAUDE.md`（full · 会话起始） | 靠归档纪律 | — |
| **Devin CLI** | `devin/`（本 fork） | `~/.config/devin/AGENTS.md` 全局规则 + hooks 兜底 | ⚠️ 规则纪律 + Stop 钩子提醒 | — |

五端纪律同源：`docs/工作纪律_认知图条目_v1.1.json` 经 `scripts/render_discipline.py` 渲染、`verify_discipline.py` 守漂移。完整 346 行渲染产物在各自目录（如 `codex/AGENTS.md`）。

## 接入通用公式

```bash
# 1. 记忆根
mkdir -p ~/.lingshu/cogmap
# 2. 宿主 MCP 配置：
#    command: python3  args: ["-m","md_cg.mcp_server"]
#    env: PYTHONPATH=<repo>, MDCG_ROOT=<记忆根>, MDCG_TOKEN=<令牌>
# 3. 纪律注入：把本端规则文件放到宿主读规则的位置
```

> ⚠ 工具名注意：0.9.9 起为 `cg`/`stg`/`mdcg_*`（无 `lingshu_` 前缀）；0.9.12+ 有兼容别名但计划移除。
