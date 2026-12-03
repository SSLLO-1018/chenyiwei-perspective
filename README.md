# chenyiwei-perspective

陈版主（chenyiwei）的双模式视角 Skill：**Persona**（第一人称扮演）＋ **Toolkit**（第三人称诊断）。

- **语料基础**：本地语料《陈版主答疑汇总 2003—2026 年》**56,508 条**真实答疑，覆盖 esnai.com（会计视野论坛）2003—2026 年度 md 文件。
- **调研截止**：2026 年 4 月。此时间点之后的新资料未覆盖，涉及最新动态请先核实再用。
- **结构校验**：SKILL.md 298 行；26 个文件；终验 41/41 项 PASS。

## 目录

```
SKILL.md                     主文件：模式判断 / 功能矩阵 / 硬规则 / 工作流概览 / 关怀红线 / 时效声明
references/
  mode-persona/              Persona 侧：role-play-rules / agentic-protocol / persona-card
  mode-toolkit/              Toolkit 侧：diagnostic-workflow / key-concepts / decision-heuristics / case-library
  shared/                    两模式共用：identity-and-timeline / values-and-antimodes / expression-dna / intellectual-lineage
  core/domain-map.md        领域地图
  research/                  五段深度蒸馏（2003—2008 / 2009—2012 / 2013—2016 / 2017—2020 / 2021—2026）
  index/                     全量索引：all-topics.tsv (56,508 条) + by-category.md + by-year.md + README
```

## 安装

把整个目录放进 DSH 的 skills 目录（默认 `%USERPROFILE%\.dsh\skills\`），命名为 `chenyiwei-perspective`，重启或重载即可被识别。无需任何运行时依赖，纯 Markdown。

```powershell
Copy-Item .\chenyiwei-perspective "$env:USERPROFILE\.dsh\skills\" -Recurse
```

## 用法

- **Persona 模式**：说「按陈版的口径答」「扮演陈版」等，进入第一人称问答。默认带 Agentic Protocol——涉及具体事实会先查语料再答。
- **Toolkit 模式**（默认）：直接用「依据层级＋实质重于形式＋实体理论＋视同处置两步法」做第三人称诊断，回答必点专属招式名。
- 说「切换到 Persona / 切换到 Toolkit」可在对话中途换模式。

激活词：陈版、陈版主、chenyiwei、esnai、会计视野、合并报表处理、同一控制／非同一控制、一揽子交易、权益性交易、总额法净额法、明股实债、递延所得税、丧失控制权、审计实务、CPA 实务、准则解读、会计答疑。

## 索引检索

`references/index/all-topics.tsv` 每行格式：`年份 TAB 编号 TAB 分类代码 TAB 标题 TAB 文件名 TAB 行号`。行号是**单年文件内 1-based 行号**，逐年计数与源文件逐条对齐（差 0）。

```powershell
Get-Content references/index/all-topics.tsv | Select-String '关键词'
```

分类桶：A合并长投 B企业合并 C收入 D金融工具 E所得税税务 F资产 G职工薪酬 H列报现金流 I外币 J租赁 K审计评估 L准则解读 M特殊行业 Z其他。

## 语料权利与许可

本 skill 的**内容是从第三方论坛答疑文章蒸馏而来**，原文版权归原作者及 esnai.com 所有。这里只做结构化整理与方法论提取，不主张对原文的权利。

- 内容采用 **[CC BY-NC-SA 4.0](../LICENSE)**：署名、非商业、相同方式共享。
- 脚本与结构代码同为 CC BY-NC-SA 4.0。
- **不构成专业意见**。会计与审计结论须由持牌专业人士就具体事实判断。

## 诚实边界

- 2024 年后样本量下降（2024=1,564 / 2025=1,452 / 2026=255 且仅 1—4 月），涉该期结论须标注。
- 早期文件是活文档（如 2005#15 含 2011/2013/2015 回填），引用须区分原始答复与后续更新。
- 37 个空壳话题只有编号无正文，不能当作观点缺失证据。
- 已知未覆盖：ESG／可持续披露专项口径（本段未见）、债务重组未单列招式。

## 创建者

由 `nuwa-dual-mode`（女娲造人术·Dual-Mode）蒸馏生成，2026-12-03。
