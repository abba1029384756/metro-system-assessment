---
name: metro-line-econ-assessment
description: 依据净经济效应符号模型，对地铁/轨交线网图做规划经济合理性评估并输出 Word 报告。当用户提供线网图（PDF 或图片）并要求评估规划合理性、测算盈亏平衡客流或人口密度、分析敷设方式经济性、生成评估报告（.docx）时使用。也适用于对已有报告做数据更新（人口、产业、票价、造价）与结论修订。
agent_created: true
---

# 地铁线网规划经济合理性评估

把一张线网图，变成一份可复核的 Word 评估报告。

流程分三段：**判读**（图上能看到什么）→ **建模**（用净经济效应模型算门槛）
→ **成文**（按固定章节结构排版为 docx）。三段之间有硬门禁，不可跳步。

## 何时使用

- 用户给出线网图（PDF / PNG / JPG）并要求「评估规划合理性」「算一下划不划算」
- 要求基于既有模型文件出具评估报告
- 要求对已有评估报告更新人口、产业、票价、造价数据并修订结论

不适用：单条线路的客流预测、施工图层面的造价编制、纯运营排班问题。

## 输入

**必需**

| 输入 | 说明 |
|---|---|
| 线网图文件 | PDF 或位图。PDF 优先——线路常为矢量，可无损放大 |
| 模型文件 | 符号模型 .md。未提供时使用 `references/model-framework.md` |

**可选**

| 输入 | 缺省行为 |
|---|---|
| 城市档案 | 缺省用 `references/city-beijing.md`；其他城市按其结构新建 |
| 数据文件 | 用户随附的 CSV/表格/文档。**检测到就优先采用并跳过对应检索** |
| 敷设规则 | 缺省按城市档案中的规则（北京为四环内地下、四环外高架） |
| 线路分期 / 色—年代对应 | 缺省按图例判读；无图例时按颜色分组并在报告中声明 |

**开工前必须确认的三件事**（缺任一项就问，不要假设）：
1. 评估对象是整网还是其中某条线
2. 敷设规则（若城市档案未覆盖）
3. 输出路径与篇幅量级

## 输出

```
<outdir>/
├── sources/            原图、高清插图、manifest.json
├── stage1/draft.md     定稿 Markdown
├── stage2/report.html  排版 HTML
└── stage3/<名称>.docx  交付件
```

报告固定 11 章 + 附录，章节职责见 `references/report-structure.md`。

下文所有命令以技能根目录为基准。开工前先设定一次，避免依赖当前工作目录：

```bash
SKILL="<技能根目录>"          # 加载技能时给出的 Base directory
ls "$SKILL/scripts" "$SKILL/references" "$SKILL/assets"
```

---

## 工作流

### 阶段 1　图像准备

```bash
python "$SKILL/scripts/prepare_figures.py" --input <图或PDF> --outdir <outdir>/sources
```

脚本自动判断走矢量渲染还是提取内嵌位图，输出 `fig1`（全图）与 `fig2`（中心区）
以及 `manifest.json`。

**必须目视核验 `fig2`**：自动定位按线网密度取景，可能切掉环线或换乘枢纽。
偏离时用 `--crop-center cx,cy` 微调（坐标见 manifest），必要时调 `--crop-ratio`。

> 关键判断：**PDF 的线路往往不是位图**。直接 extract_image 只能拿到底图，
> 彩色线路会全部丢失。脚本用矢量对象数判定，但拿到图后仍要肉眼确认线路在不在。

### 阶段 2　几何判读

只写**图上可核对的事实**，逐条编号。典型 5 条：线路与站点标记形式、中心区网格
密度、闭合回路、放射方向、站间距梯度。

同时列一份**不可确认清单**：站名、图例、比例尺、敷设方式、客流、造价、时间价值。
在报告里明确写「这些缺口不是精度不够，而是维度缺失」。

做一次站间距自洽性校验：密度降 `k` 倍，站距应放大 `√k` 倍。吻合说明站点布局
自洽，**把「站点密不密」与「每公里划不划算」两个问题分开**——这是后续论证的支点。

### 阶段 3　数据取集（双模式）

先扫用户随附的数据文件：有就用，缺什么补什么；没有则联网检索。

检索顺序：统计公报 → 政府门户分区页 → 发改批复 → 行业年报 → 权威媒体转引。
逐项记录**来源、年份、口径**。检索不到就写缺口，**不估算、不编造**。

口径陷阱要在报告里点名，例如：
- 某区 GDP 不含单列的开发区，而人口含，则该区人均产出被系统性低估
- 缺失年份的区不列入表格，不要用相邻年份顶替

### 阶段 4　建模计算

按 `references/model-framework.md` 走：

1. 区段分解，算交叉补贴率 `χ`
2. 由造价参照算 `κ_L`（年金化）
3. 代入 `b_s`、`w`、`e`、`s` 算 `D*`
4. 与各区实际 `D` 比对，得 `D/D*`
5. 成本估算，**区分沉没成本与增量 `K`**

`w` 必须分层：中心城区 2 km（步行），远郊 5–8 km（接驳/P+R）。统一取 2 km
会系统性低估外围客流，把「临界」误判为「必然不过线」。

### 阶段 5　成文

按 `references/report-structure.md` 逐章写。写作纪律：

- 每章只回答它该回答的问题，不复述前章
- 结论一律条件式：给出使结论翻转的参数区间
- 所有分析假设（`b_s`、`w`、`e`、`s`、`λ`、价格指数）逐个标注
- 不写「修订说明」「本次修改了什么」，成品里不留编辑痕迹

### 阶段 6　排版

以 `$SKILL/assets/report-skeleton.html` 为骨架（CSS 已过门禁），只替换内容。

```bash
python "$SKILL/scripts/lint_report.py" --html report.html --stale "<本次作废的旧值>" --strict
```

门禁（插件路径需运行时解析，写法见 `references/docx-pipeline.md`）：

```bash
P=$(ls -d ~/.workbuddy-ai/plugins/cache/workbuddy-builtin/workbuddy-docx/*/ | sort -V | tail -1)
python "$P/skills/html-review/scripts/review_html.py" \
  --html report.html --genre general --require-page-furniture
```

`passed` 必须为 true。图片、表格、目录的坑见 `references/docx-pipeline.md`。

### 阶段 7　转换与体检

```bash
python "$P/skills/html-to-doc/scripts/convert_doc.py" \
  --html report.html --output report.docx --require-page-furniture --no-verify

python "$SKILL/scripts/export_pdf_check.py" --docx report.docx
```

分页体检不通过时，优先**补写有实质内容的段落**填实页面，而不是调行距硬凑。

### 阶段 8　交付

```bash
python "$SKILL/scripts/html_to_md.py" --html report.html --out stage1/draft.md
```

回写 Markdown 保证中间稿与成品一致。最后用 `present_files` 交付 docx，
正文里给出核心判断与关键数字，不要只报路径。

---

## 关键判断（不可省略）

1. **判读与假设必须分离**。图上能看到的说「可确认」，其余标「推断」或「假设」。
2. **不得重复计算**：土地增值与时间节省不能相加（恒等式层面的重复）；
   票款是转移支付；诱导客流票价要回加；拥堵缓解不得与 `Δτ` 重复。
3. **`K` 只取增量**。已建成段是沉没成本，误用总额会把 PVC 放大一个量级。
4. **`b_s` 与 `w` 决定结论符号**，必须给出取值并说明来源，否则结论不可复核。
5. **结论必须条件式**。单一「合理 / 不合理」在本方法下不成立。
6. **数据可信度分级**：公开统计 > 图像判读 > 分析假设。写进报告的可靠性边界一节。

## 异常处理

| 情形 | 处理 |
|---|---|
| PDF 是纯位图且分辨率低 | 用内嵌图，图注标明像素上限，报告中声明判读置信度下降 |
| 图上无比例尺 | 按走廊地理距离估长，标 ±20%，并在不确定性一节列为第一项 |
| 数据检索不到 | 列入附录缺口表，正文用区间或定性表述，绝不填造数值 |
| 表题与表体分离 | 表前补 2–3 行正文，把 caption 顶到次页 |
| 表格跨页只剩一行 | 合并列减少行高；附录独立成节强制另起页 |
| 图片被拉满版心 | 只能靠裁剪长宽比控制高度（高度 = 15.6 / 宽高比） |
| 目录溢出成两页 | 15 页以内不放目录；必须放则只放章级 |
| Word 不可用 | 跳过 PDF 体检，改用 docx 结构校验（节数、表格数、图片数、页脚域） |
| 城市档案缺失 | 复制 `references/city-beijing.md` 结构新建，先补齐六类数据再开工 |

## 资源

| 文件 | 用途 |
|---|---|
| `references/model-framework.md` | 公式、判据、符号规则、重复计算纪律 |
| `references/report-structure.md` | 11 章骨架，每章该回答什么、配哪些表 |
| `references/docx-pipeline.md` | HTML→DOCX 的六条硬约束与踩坑清单 |
| `references/city-beijing.md` | 北京城市档案（可复制为其他城市） |
| `references/example-walkthrough.md` | 典型场景与预期结果 |
| `assets/report-skeleton.html` | 通过门禁的 HTML 骨架 |
| `scripts/prepare_figures.py` | PDF/图片 → 高清插图 + 中心区裁剪 |
| `scripts/lint_report.py` | 编号、引用、旧值残留自检 |
| `scripts/export_pdf_check.py` | Word 导出 PDF + 分页填充度体检 |
| `scripts/html_to_md.py` | 定稿 HTML 反解 Markdown |
