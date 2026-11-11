# 架构

灵枢是**平台**而非单一检索组件——同一仓库内五件套构成带记忆的智能体运行时。各层独立可用、边界正交（大脑零依赖其余各层）；**只用记忆就只接大脑**。

## 五件套

| 层 | 位置 | 功能 | 定位 |
|---|---|---|---|
| 🧠 灵枢大脑 | `md_cg/` | 元认知 | 记忆本体：对话沉淀为 md 认知图，记/取/写全由确定性规则裁决 |
| ⚙️ Rust 检索引擎 | `rust/` | 检索内核 | 零第三方依赖三形态：库内嵌 / `--serve` 进程实例 / 评测器；与 Python 口径 rank 逐位对拍 |
| 🐝 蜂群运行时 | `swarm/` | 自维持 | 多进程蜂群执行层：.pbc 确定性实例 + Gossip 拓扑 / 水位信箱 / WAL-HMAC / 健康评分 |
| 📜 中文编译器 | `compiler/` | 验证·审计 | 词法→语法→名实校验→白名单代码生成→验证终裁，五环确定性编译链 |
| ⬢ 蜂巢并发引擎 | `hive/` | 自我改进 | worker 池原子领取 / 心跳 / 超时强杀 / 崩溃恢复，MCP 五工具接入 |

> 🧬 **身体面**（世界模型七层/3D 场景/白箱生成/蜂窝神经网络）已独立为 [FuRongJun-1999/lingshu](https://github.com/FuRongJun-1999/lingshu)，经 MCP 与大脑组合。

## 请求链路

```
Agent Loop ──┬── 工具面 ctx.tools（cg / stg / mdcg_*）
             └── session/event（自动记忆钩子 · 自动召回注入——DSH 专属）
                   │ stdio · 逐行 JSON-RPC 2.0 · UTF-8
┌──────────────────▼───────────────────┐
│ 灵枢大脑子进程（spawn · 唯一）          │
│ python -m md_cg.mcp_server           │
│ cg/stg 基元 + 31 细粒度 · md 认知图真源 │
└──────────────────────────────────────┘
```

- **唯一真源**：`MDCG_ROOT` 下的 md 认知图；检索索引只是派生物
- **进程模型**：宿主 spawn 子进程，stdio 行级 JSON-RPC；`--serve` 模式支持多智能体并发共享同一份大脑
- **辅助根**：身份/凭据在 `~/.mdcg`（`MDCG_AUX_ROOT` 可覆盖）

## 目录速览（认知图真源）

```
<MDCG_ROOT>/
  contextual/   mem_*.md   ← 上下文层卡片
  knowledge/               ← 知识层（需反思单元写）
  structural/              ← 结构层（需反思+验证）
  self/ anchor/            ← 身份层（需人工裁定）
  rejected/   rej_*.md     ← 负记忆（被 REJECT 的写入）
  _audit.jsonl             ← 审计流水
  _bucketindex_meta.json … ← 派生索引
```
