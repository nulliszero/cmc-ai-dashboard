# 生物制药 CMC × AI 案例看板

当前版本：**v1.0.0**（2026-12-16）

静态站，部署于 GitHub Pages，外部浏览器可直接访问。收集生物制药 CMC 层面结合 AI 的案例与 paper，覆盖上游工艺、PAT 与数字孪生、下游纯化、制剂与稳定性、分析与质量、灌装与视觉检查、质量体系与偏差 CAPA、监管框架。每周更新一次，历史内容按周归档、全部保留。

## 文件结构

- `index.html` — 页面与交互（图表悬浮 tooltip、点击筛选、搜索、卡片展开、流程图、按周归档、版本历史），运行时 `fetch` 同目录 `data.json` 渲染。
- `data.json` — 全部数据：`version`、`version_history[]`、`updated`、`weeks[]`、`cases[]`。
- `.github/workflows/pages.yml` — GitHub Actions 部署 Pages，push 到 `main` 自动部署。

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

不要用 `file://` 直接打开，浏览器会拦截 `fetch('data.json')`。

## 每周更新流程

1. 检索新案例 / paper / 监管动态，逐条打开原文核实标题、年份、关键数字与链接；企业自报、会议资料、公开摘要、监管草案状态必须在 `verify` 字段标注。
2. 在 `data.json` 的 `weeks` 追加新一期 `{week, date, note}`，在 `cases` 追加新案例并标 `week` 为新期号；**不删除、不改写历史期次**（订正除外，见版本规则）。
3. 同步更新 `updated`（更新日期）、`version` 与 `version_history`（见下）。
4. 校验 JSON 合法后 commit 并 push 到 `main`，GitHub Actions 自动部署，Pages 链接不变。

每例必填字段：`id, title, category, year, type, method, core, result, msat, limit, url, verify, maturity, flow[4 个节点], week`。

## 版本迭代规则（语义化版本）

- **次版本（minor）**：每周新增案例升次版本，如 `v1.1.0`、`v1.2.0`……
- **修订号（patch）**：内容订正 / 小修升修订号，如 `v1.0.1`。
- **主版本（major）**：结构或分类框架大改升主版本，如 `v2.0.0`。

每次更新必须同步修改三处：`data.json` 顶层 `version`、`version_history` 追加一条 `{version, date, note}`、`updated` 改为更新日期。页面页眉与页脚醒目显示当前版本号与更新日期，页面内「版本历史」区块按版本倒序展示。

## 版本历史

- **v1.0.0**（2026-12-16）：首版上线，第 1 期收录 12 个已核实案例，含交互图表、流程图与按周归档。
