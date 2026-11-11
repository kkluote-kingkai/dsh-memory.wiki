# 工具速查

默认 kernel 面只暴露 `cg` / `stg` 两个基元；`MDCG_MCP_SURFACE=full` 另有 31 个细粒度工具（`mdcg_*`）。`op` 一律必填。

## cg（认知图基元）

| op | 用途 | 关键参数 |
|---|---|---|
| `route` | 任务开始路由记忆（返回知识+建议能力，不执行） | `intent` |
| `read` | 召回/检索/按 id 取 | `query`/`node_id`/`k`/`layer`/`session`/`validity` |
| `write` | 写入（审核+冲突检测后落盘/入队/拒收） | `content`/`content_kind`/`node_id`/`layer`/`tags`/`importance`/`on_conflict` |
| `verify` | 裁决验证 | — |
| `review` | 审核队列：`action=list/rounds/records/stats`；`pid`+`decision`+`reason` 裁决（需 can_admin） | `action`/`pid`/`decision`/`reason`/`edits` |
| `forget` | 显式遗忘（仅显式发起，无静默淘汰） | `node_id`/`reason`/`override` |
| `recent` | 近期事件窗口 | — |
| `info` | 服务信息（whoami/写闸门状态/工具面） | — |
| `session` / `scrub` / `consolidate` / `maintain` / `sustain` | 会话、自净、合并、运维、巡检 | 见 op 全表 |
| `audit` / `ccg` / `edges` / `goal` | 审计留痕、CCG 编译、三元组反查、目标槽 | — |
| `metacognition` / `identity` / `evolution` | 元认知、身份、演化 | — |

## stg（语义时空图基元）

| op | 用途 |
|---|---|
| `timeline` | 近期事件时间线（`limit`/`session` 过滤） |
| `relation` | 关系链接 |

## mdcg_* 细粒度（full 面）

读：`mdcg_get`/`mdcg_search`/`mdcg_recall`/`mdcg_review_list`/`mdcg_review_records`
写：`mdcg_remember`（gated）/`mdcg_rejected`/`mdcg_unresolved`/`mdcg_propose`
生命周期：`mdcg_forget`/`mdcg_restore`/`mdcg_review_decide`（**风险工具，需 can_admin**）
认知：`mdcg_reflect`/`mdcg_verify`/`mdcg_flywheel`/`mdcg_metacognition`/`mdcg_self_state`/`mdcg_predict`/`mdcg_causal`/`mdcg_consistency`
身份：`mdcg_identity`（observe/anchor/trait/profile/positions/contract…）
运维：`mdcg_health`/`mdcg_whoami`/`mdcg_ingest`/`mdcg_watermarks`/`mdcg_service_info`/`mdcg_protect`/`mdcg_forgetting_history`

> 完整 op 映射：仓库 `docs/mdcg/功能调用映射表_v0.1.md` 与 `docs/mdcg/cogmap_ops.md`（自动生成，`cogmap_sync.py check` 守漂移）。

## 调用习惯（纪律摘要）

- 任务开始先 `cg(op=route, intent=…)`；命中记忆按其内容执行
- 写后读回一次确认可检索
- DEFER 不重试、REJECT 按缺失清单补齐重写
