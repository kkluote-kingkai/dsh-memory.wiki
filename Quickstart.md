# 快速上手

## 三条命令

```bash
git clone https://github.com/FuRongJun-1999/dsh-memory.git && cd dsh-memory
npx @furongjun1999/dsh-memory init     # 三问交互：接入端 / 记忆根 / 解释器；只生成配置
python -m md_cg.mcp_server             # 直连自检：收到 initialize 应答即通
```

> 三条命令**不需要模型凭据、不需要联网**；默认以只读 `guest` 运行（读得到、写不进）。

## 不用 npx init 的最小跑法（Devin/通用宿主）

init 只是给已知宿主生成配置。通用 MCP 宿主只需要两个环境变量：

```bash
mkdir -p ~/.lingshu/cogmap                      # 记忆根（真源目录）
MDCG_ROOT=~/.lingshu/cogmap \
PYTHONPATH=<repo 路径> \
python3 -m md_cg.mcp_server                   # stdio server
```

## 冒烟验证清单（实测通过口径）

| 验证 | 期望 |
|---|---|
| `initialize` | 返回 `{"name":"mdcg-mcp","version":"0.10.2"}` |
| `tools/list` | kernel 面暴露 `cg`、`stg` 两个基元 |
| `cg(op=info)` | `whoami.role = "guest"`, `can_write: false` |
| `cg(op=write)` 无令牌 | `AccessDenied` + 修复提示（闸门正常，非故障） |

## 签发写入令牌

```bash
python3 -m md_cg.tokens issue --role recorder --actor <名> --clearance internal
# 返回 token，存入 ~/.mdcg/_tokens.json；把 token 放进 server env MDCG_TOKEN 重启
```

签发后 `cg(op=write)` 才真正落盘。token 与角色语义见 [[Permissions]]。

## 写入第一条记忆（关键坑）

`content_kind: "text"` **不是自由文本**——必须 CCG 六要素格式（六行 `# 要素名:` 起首），缺行即 REJECT。格式与范例见 [[Memory-Model#ccg-六要素]]。
