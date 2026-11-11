# 权限与令牌

三条裁定：**设计者只读 · 写需谨慎 · 裁决须反思与验证单元复核**。默认以只读 `guest` 运行——读得到、写不进。

## 三层面

| 面 | 给谁 | op 边界 |
|---|---|---|
| 只读面 | 界面面板 · 子智能体 · 巡检 | 17 个（不含 write/verify/forget/scrub/consolidate/index_*/export/maintain/link） |
| 写面 | 记录单元 | 只读面 + `write` |
| 裁决面 | 验证单元 | 写面 + `verify` |

## 令牌

```bash
# 签发（角色决定 op/layer 白名单）
python3 -m md_cg.tokens issue --role recorder --actor <名> --clearance internal

# 体检（含覆盖面缺口报告）
python3 -m md_cg.tokens verify --token-file-in <令牌文件>
```

令牌落 `~/.mdcg/_tokens.json`；server 读 env `MDCG_TOKEN`。

实测 `recorder` 角色：
- 层白名单：`knowledge` `contextual` `structural` `unresolved` `rejected` `goals`（**不含** self/anchor）
- op 白名单：`info route read write goal task recent session ingest maintain insight ccg status edges ref`（**不含** `forget`/`verify`/`review` 裁决/管理类）

## 写入门禁（MDCG_WRITE_GATE）

`off` / `warn` / `enforce` 三态。`warn` 档判定用 `cg(op=info).write_gate` 查（进程内计数）。建议先观察再切 `enforce`。

## 裁决原则

- **不得自证**：裁决需双单元复核（`MDCG_REVIEW_DUAL_CHECK=1`）
- DEFER 条目经 `cg(op=review, pid=…, decision=accept/reject/edit/merge/noop)` 落盘，`noop` = 已评估但不入库只留痕
- 例外三禁转人工：智能论类协议真源修改 / 对外发送信息数据 / 可能泄露·病毒·恶意操纵

> 完整规则：`docs/ops/权限与复核模型.md`；护栏宪章 `docs/mdcg/guardrail-charter.md`
