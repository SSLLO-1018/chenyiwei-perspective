# 陈版主答疑语料索引（可检索）

- 语料源目录：`E:\20260618\答疑文章\陈版主答疑汇总YYYY年.md`
- 规模：56998 条话题，2003—2026 共 24 个年度文件
- **line 字段 = 该标题行在对应单年文件内的 1-based 行号**，可直接用于 read 工具定位原文。

## 检索命令（PowerShell）

### 1. 按关键词找话题
```powershell
Select-String -Path "references\index\all-topics.tsv" -Pattern "同一控制" -Encoding utf8 |
  ForEach-Object { ($_.Line -split "`t")[0..3] -join " | " }
```

### 2. 按分类桶列标题
```powershell
Select-String -Path "references\index\all-topics.tsv" -Pattern "`tA_合并报表与长投`t" -Encoding utf8 |
  Select-Object -First 20 | ForEach-Object { ($_.Line -split "`t")[0..3] -join " | " }
```

### 3. 读原文（用 line 字段）
```powershell
# 示例：年份文件 + 行号
$l = Get-Content "<file>" -Encoding utf8
for ($i = <line>-1; $i -lt <line>+30; $i++) { Write-Output ("{0}: {1}" -f ($i+1), $l[$i]) }
```

## 分类桶

- A_合并报表与长投：7791 条
- B_企业合并与重组：4493 条
- C_收入确认：3965 条
- D_金融工具与套期：1852 条
- E_所得税与税务：2270 条
- F_资产与减值：2790 条
- G_职工薪酬与股份支付：1815 条
- H_列报与现金流：1832 条
- I_外币折算：596 条
- J_租赁：2131 条
- K_审计与评估：1902 条
- L_准则解读与差异比对：213 条
- M_特殊行业：2052 条
- Z_其他实务问答：23296 条
