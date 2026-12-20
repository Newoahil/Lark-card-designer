# 架构决策记录（ADR）

本目录是 Lark-card-designer 的 ADR 索引与治理入口。仓库自 2026-09-28 起停更；本轮只补齐文档入口，不新增、不改写历史决策，也不改动 Skill 内容。

## 现状盘点（2026-12-20）

| 项目 | 现状 | 依据 | 最小补齐 |
| --- | --- | --- | --- |
| `docs/adr/` | 本轮前不存在 | `git log --all -- docs/adr` 无记录 | 新增本索引；暂不创建 ADR 正文 |
| `openwiki/` | 本轮前不存在；OpenWiki 检索无已生成页面 | 仓库无 `openwiki/`、`.openwikiignore`；`openwiki_search` 无结果 | 新增 `openwiki/index.md` 最小首页 |
| 顶层入口 | `README.md` 内容完整，但未链接 ADR、OpenWiki 和文档索引 | `README.md` | 增加“文档与治理”入口段 |
| `AGENTS.md` | 仓库内不存在 | `find . -iname AGENTS.md` 无结果；沿用工作区级约定 | 本轮不补；恢复开发前再建项目级约定 |
| CI | 无 `.github/workflows` 或其它 CI 配置 | 仓库无 `.github/` | 不新建 CI；给出本地手动验证方式 |
| Skill 内容 | `lark-card-designer/` 下的 Markdown、YAML 和 PowerShell 脚本 | 目录清单 | 本轮不改 |

现有设计取舍散落在 `lark-card-designer/docs/requirements-analysis.md`、`lark-card-designer/docs/github-research.md`、`README.md` 和 `lark-card-designer/references/`。本轮不把它们追认成 ADR，避免改写历史；今后出现影响架构、对外契约、数据/权限边界或不可逆取舍的决定时，再按下面的约定新增。

## 最小补齐项

1. 本索引：记录现状、ADR 约定和验证方式。
2. `openwiki/index.md`：最小 OpenWiki 导航首页。
3. 根 `README.md`：增加文档与治理入口。
4. 本轮不改 `lark-card-designer/SKILL.md`、`references/`、`scripts/` 或任何业务逻辑。

## ADR 索引

| ADR | 标题 | 状态 | 日期 |
| --- | --- | --- | --- |
| — | 暂无 ADR | — | — |

## 约定

- 采用 MADR 4 的轻量结构；文件名 `NNNN-short-title.md`，四位编号递增。
- 状态从 `proposed` 开始；由仓库所有者确认后改为 `accepted`。agent 只起草，不替人拍板。
- 接受后的正文不改；改变决定时新增 ADR，并把旧 ADR 标为 `superseded` 并回链。
- 只记录影响架构、对外契约、数据/权限边界或不可逆取舍的决定；执行细节留在 README、`SKILL.md` 或 `references/`。
- 本仓为个人仓，项目记忆随仓库提交，不适用组织仓的忽略规则。

## 最小模板

```markdown
---
adr: "0001"
status: proposed
date: YYYY-MM-DD
deciders: []
---

# 标题

## 背景

## 决策

## 为什么

## 放弃过

## 改它要连带改
```

## 验证方式

仓库没有 CI，文档改动按以下手动检查验收：

1. 运行 `.\scripts\check_skill_json2_compatibility.ps1`，确认 Skill 运行时文件仍通过 JSON 2.0 兼容性静态检查。
2. 检查 Markdown 相对链接：`README.md`、`docs/adr/README.md` 和 `openwiki/index.md` 中新增的链接目标存在。
3. 运行 `git diff --stat`，确认只改文档与索引，未触碰 `lark-card-designer/SKILL.md`、`references/` 或业务脚本。

本轮实际执行结果见交付回执；PR 描述中同步记录。
