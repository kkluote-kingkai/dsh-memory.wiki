# 设计取舍与已知限制

## 四个易误读的取舍（README 明示）

1. **`validity=true` 只排「已过期」，不排「未生效」**
   双时间轴四态（unknown/not_yet/active/expired），检索参数只过滤 expired。排除未来生效条目要用 `start_time`/`end_time`。

2. **`importance ≥ 0.7` 自动硬保护**
   自动打 `protected`，删除/降级需显式 `override=True`；`importance_source` 为 None/hint 同样触发。

3. **`calibration` 只建议不写回**
   `scrub.calibrate()` 默认 `apply=False`；无正例时 `verdict="insufficient_data"`、`suggested_offset=0.0`（拒绝改写事实层）。

4. **会话窗口的「重叠」是设计**
   `contextWindow` 注入最近 N 轮，轮间重叠是「完整近期上下文」的语义要求，非冗余。

## 其它已知限制

- **"无幻觉"的边界**：裁决环节零 LLM 成立，但**写入内容本身由 Agent 生成**——闸门保证格式与政策合规，不保证内容事实正确
- **性能数字口径**：写入 0.013–0.020s 是零 LLM 的落盘时间；对照系统 75–658s 含 LLM 调用，非同类对比
- **会话隔离仅 DSH**：`session5_resolve` 需 `zstandard` + DSH 会话文件；其它端「不崩≠能用」——进程照跑但会话标识缺失
- **单人维护 + 1.0 转向**：存量 issue 延后；已发生过一次工具名 BREAKING（0.9.9 去前缀）
- **写入成本**：`text` 必须 CCG 六要素——随意散文会被拒或入审核队列，归档有格式纪律成本

## 排障入口

- `python -m md_cg.mcp_server --show-config`：只读配置诊断（策略来源/可用性）
- `cg(op=info)`：whoami（角色/写闸门/can_write）+ 工具面
- stderr 启动日志：数据面迁移、root/aux 路径、策略来源逐行可审
- `docs/ops/环境与已知问题.md`：宿主告警、体积、落盘、五条「像 bug 实为契约」的取舍
