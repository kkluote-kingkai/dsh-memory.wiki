# 灵枢 LINGSHU — Wiki

> 给 AI Agent 挂一颗**可审计的外置大脑**：对话沉淀为纯 md 认知图，记什么、取什么、能不能写入全部由确定性规则裁决，全程可审计、结果可复现。

**仓库**：[FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) · **版本**：v0.10.2 · **许可**：MIT · **协议**：stdio MCP

## 导航

| 页面 | 内容 |
|---|---|
| [[Overview]] | 是什么 / 不是什么 / 核心亮点 |
| [[Quickstart]] | 三条命令上手 + 冒烟验证清单 |
| [[Architecture]] | 平台五件套与请求链路 |
| [[Memory-Model]] | 记忆分层 · CCG 六要素 · 写入闸门 · 判定语义 |
| [[Tools-Reference]] | cg / stg / mdcg_* 工具速查 |
| [[Permissions]] | guest / recorder / verifier 三层权限与令牌 |
| [[Harness-Integration]] | 六端接入对比（DSH / CodeBuddy / ZCode / Codex / Claude / Devin） |
| [[Devin-Adapter]] | Devin CLI 接入：规则 + 四钩子（本 fork 新增） |
| [[Design-Tradeoffs]] | 四个易误读的设计取舍 + 已知限制 |
| [[Evaluation]] | 公开基准与第三方验证 |
| [[FAQ]] | 高频问题与排障 |

## 一句话路线选择

- 只想试试 → [[Quickstart]]（只读 guest，三行可起）
- 要接进自己的 Agent → [[Harness-Integration]] 找你的端
- 要写记忆 → 先看 [[Memory-Model]] 的 CCG 六要素，否则会被 REJECT
- 要评可信度 → [[Evaluation]] + [[Design-Tradeoffs]]
