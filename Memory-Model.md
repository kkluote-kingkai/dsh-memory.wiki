# 记忆模型

## 分层与写入门槛

| 层 | 语义 | 写入门槛 |
|---|---|---|
| `contextual` | 上下文/近期事件 | 可直写（recorder 令牌即可） |
| `knowledge` | 跨会话知识 | 需反思单元 |
| `structural` | 结构事实 | 需反思 + 验证单元 |
| `self` / `anchor` | 身份锚点 | 需人工裁定 |
| `rejected` / `unresolved` / `goals` | 负记忆 / 未决 / 目标槽 | recorder 可写 |

`self`/`anchor` 层默认**不参与自动召回**——永久层按需用 `mdcg_recall`/`stg` 显式取（issue #635）。

## CCG 六要素

`content_kind: "text"` 的写入必须含全部六个要素行（每行 `# 要素名：` 起首，缺一不可）：

```
# 功能名：<名称>
# 生效条件：<何时适用>
# 子功能：<做什么>
# 执行：<怎么做>
# 验证方式：<如何验证>
# 不适用条件：<何时不适用>
```

缺要素 → `REJECT` 并入负记忆（`rejected/` 层留痕），返回体带 `verdict.detail.missing` 完整缺失清单——补齐后**重写为新条目**即可。

## 判定语义（写闸门）

| 返回 | 含义 | 处置 |
|---|---|---|
| `committed: true` | ACCEPT，已落盘 | 成功——**只有它算数** |
| `moved_to: "review_queue"` / `DEFER` | 校验器无法判，入审核队列 | **不要重试**；落盘须 `cg(op=review)` 裁决（需 can_admin） |
| `REJECT`（缺要素） | 格式可修正 | 按 missing 清单补齐重写 |
| `REJECT`（禁规则） | 内容政策违规 | 不该入库，重试同样结果 |

> 实测细节：`code` 类型走 AST 解析，通过即 ACCEPT 直接落盘；`text` 过 13 条禁止 + 6 条必需规则。

## 检索口径

- `cg(op=read)`：BM25 等多路召回 + RRF 融合；返回 `meta.provenance` 标注每条来自哪条检索路径
- `stg(op=timeline)`：时间线；`cg(op=recent)`：近期窗口；`mdcg_recall`：装包召回（带 frontmatter）
- **`validity=true` 只排「已过期」，不排「未生效」**——要排除未来生效条目用 `start_time`/`end_time` 算子（见 [[Design-Tradeoffs]]）

## 自动保护

`importance ≥ 0.70` 的节点写入时自动打 `protected` 标记（`AUTO_PROTECT_IMPORTANCE`），此后删除/降级需显式 `override=True` 并走保护快照审计。`importance_source` 为 `None`/`"hint"` 同样触发——「是我估的高」不算豁免。
