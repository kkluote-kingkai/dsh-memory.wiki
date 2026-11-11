# FAQ

**Q: `cg(op=write)` 返回 REJECT？**
A: 看 `verdict`——缺 CCG 六要素按 `detail.missing` 补齐重写为新条目；命中禁规则则内容不该入库。详见 [[Memory-Model]]。

**Q: 返回 `moved_to: "review_queue"` 是失败吗？**
A: 不是。DEFER = 校验器无法判，等裁决；**不要重试**。落盘须 `cg(op=review)`（can_admin）或人工裁决。

**Q: 记忆写进去找不到？**
A: 先确认 `committed: true`（DEFER/REJECT 都没入库）；再用 `stg(op=timeline)` 看最近条目、`cg(op=read)` 检索；self/anchor 层不参与自动召回。

**Q: 工具名 `lingshu_cg` unknown tool？**
A: 0.9.9 去掉前缀，用 `cg`/`stg`/`mdcg_*`（0.9.12+ 有兼容别名但会移除）。

**Q: 跨会话记忆是隔离的吗？**
A: 仅 DSH 端有 session5_resolve（需 `pip install zstandard` + DSH 会话文件）；其它宿主所有会话共享一张图——`summary`/`tags` 写好利于检索。

**Q: hooks/规则不生效（Devin）？**
A: hooks 在 `~/.config/devin/config.json` 的 `"hooks"` 键（不是 `.devin/hooks.v1.json`，那是项目级）；规则在 `~/.config/devin/AGENTS.md`。两者都要新开会话生效。

**Q: 服务起不来/行为怪？**
A: `python -m md_cg.mcp_server --show-config` 看策略诊断；读 stderr 启动日志；查 `docs/ops/环境与已知问题.md`。

**Q: 怎么删一条记忆？**
A: `cg(op=forget)` 需 admin 权限（recorder 无）；原文是真源，也可删 `<MDCG_ROOT>/<layer>/mem_*.md` 后 `maintain` 重建派生索引。
