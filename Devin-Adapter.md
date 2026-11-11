# Devin CLI 接入（fork 新增）

Devin 端按仓库 per-harness 目录惯例组织于 `devin/`。核心思路：**规则做轻 + hooks 做硬**——全量 346 行纪律不适合常驻上下文，故蒸馏记忆闭环核心入全局规则，再用生命周期钩子做硬性触发。

## 组成

| 文件 | 装到哪 | 作用 |
|---|---|---|
| `devin/AGENTS.md` | `~/.config/devin/AGENTS.md` | 蒸馏规则：开场 route / 收尾 CCG 归档 / 判定语义 / 本端限制 |
| `devin/hooks/lingshu_hooks.py` | 任意位置 | 四钩子脚本（自动定位 repo 根，`LINGSHU_REPO` 可覆盖） |
| `devin/hooks.config.example.json` | `~/.config/devin/config.json` 的 `"hooks"` 键 | 钩子注册样例 |
| `devin/mcp_config.example.json` | `~/.config/devin/mcp_config.json` | MCP 注册样例 |

## 四个钩子的语义

| 事件 | 行为 |
|---|---|
| SessionStart | 一次性拉起 mdcg server 取 `stg(op=timeline)` 近期摘要，注入 `additionalContext` —— 真召回，不只是提醒 |
| PostToolUse | 按 `session_id` 记写操作数/归档数到 `~/.lingshu/state/*.jsonl` |
| Stop | 会话有实质改动（≥6 次 mutating 调用）但零 `cg` 写入 → `block` 一次，要求归档或声明无内容；`stop_hook_active` 防循环 |
| PostCompaction | 上下文压缩后提醒 `cg(op=route)` 重建记忆视野 |

钩子异常一律静默退出——不挂会话。

## 与 DSH 端的差异

- 无 session/event hook → 自动转录不可用，归档靠「规则纪律 + Stop 兜底」
- 无 `session5_resolve` → 跨会话隔离不可用，所有会话共享一张认知图
- 工具面完整（`cg`/`stg` kernel 面 + `MDCG_MCP_SURFACE=full` 细粒度面）

## 实测验证口径（2026-11-11）

- `initialize` → `mdcg-mcp 0.10.2`；`cg`/`stg` 暴露正常
- guest 无令牌 `write` → `AccessDenied`（闸门正常）
- recorder 令牌 `write`（CCG 六要素 text）→ `committed:true`，`read`/`mdcg_recall`/`stg timeline` 三口径召回一致
- 钩子四路单测全通；block 仅触发一次后放行
