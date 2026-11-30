# metro-system-assessment
<div align="center">

# 地铁线网规划经济合理性评估

**把一张线网图，变成一份可复核的 Word 评估报告**

![Type](https://img.shields.io/badge/type-skill-1B3A5C?style=flat-square)
![Output](https://img.shields.io/badge/output-.docx-2b579a?style=flat-square)
![Python](https://img.shields.io/badge/python-3.10%2B-3776ab?style=flat-square)
![Gate](https://img.shields.io/badge/html%20gate-100%2F100-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/license-internal-6e7781?style=flat-square)

</div>

给定一张地铁/轨交线网图（PDF 或截图）和一套净经济效应模型，这个技能会完成三件事：**判读**图上能看到什么、**建模**算出盈亏平衡门槛、**成文**按固定章节排版为 `.docx`。三段之间有硬门禁，不可跳步。

它不是"看图说话"式的定性评论——每个结论都落在一个可复算的不等式上，并且必须给出使结论翻转的参数区间。

---

## 目录

- [为什么需要它](#为什么需要它)
- [工作流](#工作流)
- [安装](#安装)
- [快速开始](#快速开始)
- [目录结构](#目录结构)
- [四个关键设计](#四个关键设计)
- [两个实测案例](#两个实测案例)
- [脚本速查](#脚本速查)
- [已知限制](#已知限制)
- [换城市要改什么](#换城市要改什么)
- [维护](#维护)

---

## 为什么需要它

规划评估常见的失败不是算错，而是三类结构性问题：

| 失败模式 | 表现 | 后果 |
| :--- | :--- | :--- |
| **把未知当已知** | 线网图只给走向与站间距，却按"已知造价、已知时间价值"写报告 | 报告沦为数字游戏 |
| **重复计算** | 土地增值与时间节省相加；票款当独立收益 | 收益被放大一倍 |
| **口径混用** | 全网投资总额当增量资本 K；区级均值当建成区密度 | PVC 放大一个量级，或核心区被低估 |

三条的机理各不相同：

> [!IMPORTANT]
> **土地增值不是增量。**&#8203; 空间均衡中租金是剩余索取者，`∂r/∂g = −(∂u/∂g)/(∂u/∂r)`，租金涨幅恰好等于通勤成本下降的补偿变差。两者相加不是"程度上的重复"，而是恒等式层面的重复。

> [!WARNING]
> **K 只取增量。**&#8203; 已建成段是沉没成本。误用全网投资总额，任何项目都会被判为不可行——这是最致命也最常见的一处。

> [!NOTE]
> **票款是转移支付。**&#8203; 它进入式（1）只为与使用者收益中的自付费用项对冲。但**诱导客流支付的票价必须回加**，漏掉会系统性低估其贡献。

这个技能把这些判断写成流程的一部分，并在报告里显式标注哪些是图像直读、哪些是推断、哪些是分析假设。

---

## 工作流

```mermaid
flowchart LR
    A["线网图<br/>PDF / 图片"] --> B["判读<br/>几何事实"]
    M["符号模型<br/>.md"] --> C["建模<br/>D* · χ · K"]
    B --> C
    C --> D["成文<br/>HTML 排版"]
    D --> E{"门禁<br/>lint + review"}
    E -- 不通过 --> D
    E -- 通过 --> F["交付<br/>.docx"]
    F --> G["分页体检<br/>PDF 回读"]
    G -- 孤行页 --> D
```

八个阶段、三道门禁：

| 阶段 | 动作 | 门禁 |
| :---: | :--- | :--- |
| 1 | 图像准备（矢量判定 → 高清渲染 → 中心区裁剪） | 目视核验裁剪位置 |
| 2 | 几何判读（只写图上可核对的事实） | 与不可确认清单分离 |
| 3 | 数据取集（用户数据优先，否则检索） | 逐项标注来源、年份、口径 |
| 4 | 建模计算（`D*`、`χ`、成本分项） | `K` 取增量 |
| 5 | 成文（11 章 + 附录） | 结论必须条件式 |
| 6 | 排版（骨架 + 设计令牌） | `review_html.py` 100 分 |
| 7 | 转换与体检 | 填充比 ≥ 0.55 |
| 8 | 交付 | 回写 Markdown 中间稿 |

---

## 安装（以WorkBuddy为例）

技能放在用户级目录，跨项目可用：

```text
~/.workbuddy-ai/skills/metro-line-econ-assessment/
```

已安装则无需操作。分发用打包件：

```bash
python <skill-creator>/scripts/package_skill.py \
  ~/.workbuddy-ai/skills/metro-line-econ-assessment
```

> [!TIP]
> 新装或修改后需**重启会话**，技能才会出现在可用列表里。

**依赖**

| 包 | 用途 | 缺失时 |
| :--- | :--- | :--- |
| `pillow` | 图像裁剪与缩放 | 无法生成插图 |
| `numpy` | 线网掩膜与密度搜索 | 无法自动定位中心区 |
| `pymupdf` | PDF 渲染与分页分析 | PDF 输入不可用，分页体检跳过 |
| Word（Windows） | 导出 PDF 做分页体检 | 自动跳过，退化为 docx 结构校验 |

---

## 快速开始

对话里直接说：

> 用这张线网图评估规划经济合理性，生成报告

附上图片或 PDF 即可。技能会先确认三件事——这三项直接决定结论符号，不适合默认：

- [ ] 评估对象：整网，还是其中某条线
- [ ] 敷设规则：若城市档案未覆盖
- [ ] 篇幅量级与输出路径

也可以手动跑：

```bash
SKILL=~/.workbuddy-ai/skills/metro-line-econ-assessment

# 1. 图像准备
python "$SKILL/scripts/prepare_figures.py" --input plan.pdf --outdir out/sources

# 2. 排版自检（写完 HTML 后）
python "$SKILL/scripts/lint_report.py" --html out/report.html --stale "旧值1,旧值2"

# 3. 转 docx 后体检分页
python "$SKILL/scripts/export_pdf_check.py" --docx out/report.docx

# 4. 回写 Markdown 中间稿
python "$SKILL/scripts/html_to_md.py" --html out/report.html --out out/draft.md
```

---

## 目录结构

```text
metro-line-econ-assessment/
├── SKILL.md                        主流程：8 阶段 + 6 条关键判断 + 9 类异常
├── README.md                       本文件（给人看的）
├── references/
│   ├── model-framework.md          公式、判据、符号规则、三条重复计算纪律
│   ├── report-structure.md         11 章骨架，每章该回答什么、配哪些表
│   ├── docx-pipeline.md            HTML→DOCX 的六条硬约束与踩坑清单
│   ├── city-beijing.md             北京城市档案（可复制为其他城市）
│   └── example-walkthrough.md      典型场景与预期结果
├── scripts/
│   ├── prepare_figures.py          PDF/图片 → 高清插图 + 中心区裁剪
│   ├── lint_report.py              编号、引用、旧值残留自检
│   ├── export_pdf_check.py         Word 导出 PDF + 分页填充度体检
│   └── html_to_md.py               定稿 HTML 反解 Markdown
└── assets/
    └── report-skeleton.html        通过门禁的样式骨架（100 分）
```

`SKILL.md` 给智能体读，`README.md` 给人读。两者不重复：流程细节在 [`SKILL.md`](./SKILL.md)，设计理由和边界在这里。

---

## 四个关键设计

### 1. PDF 里的线路往往不是位图

线网类 PDF 常是「位图底图 + 矢量线路」的混合体。直接 `extract_image` 只能拿到底图，彩色线路会全部丢失——后续判读全错，而且错得很隐蔽。

`prepare_figures.py` 用矢量绘图对象数与文字层判定，走 1200 dpi 整页渲染：

| 项 | 实测值 |
| :--- | :--- |
| 内嵌位图 | 2388 × 1668，**不含任何线路** |
| 矢量绘图对象 | 1,219 个 |
| 整页渲染（1200 dpi） | 7582 × 5296，线路完整 |

### 2. 中心区自动定位要排除大色块

按"高饱和像素密度"找核心，会被水库、绿地这类大色块带偏。脚本先做形态学开运算剔除粗大区域、只留细线条，再用积分图滑窗搜索。

```python
mask = _line_mask(small, terrain_hue, sat_min, val_min)
mask = thin_structures_only(mask, kernel=7)   # 剔除大色块
x, y, w, h = find_best_window(mask, cw, ch, grid=24)  # 积分图滑窗
```

实测与人工取景一致到 `(0.409, 0.481)`。

> [!CAUTION]
> 自动定位只是起点，**必须目视核验**——它按密度取景，可能切掉环线或换乘枢纽。

### 3. 走廊带宽 w 不是常数

```text
D* = (κ_L + c_L) / (b_s · w · e · s · 365)
```

中心城区以步行为主，`w` 取 2 公里；远郊依赖公交接驳与停车换乘，实际吸引范围可达 5–8 公里。统一取 2 公里会系统性低估外围客流，把"临界"误判为"必然不过线"。

杭州案例中，这一项使近郊三区的 `D/D*` 从 **0.21 升到 0.64**。

### 4. K 只取增量

已建成段是沉没成本。报告里这一区分单独成节，不与其他成本项混排。

| 口径 | 杭州案例 |
| :--- | :--- |
| 全网 516 km | 4,684 亿元 |
| 已建成 363 km（沉没） | 3,296 亿元 |
| 四期 152.9 km（**增量 K**） | 1,388 亿元 |

---

## 两个实测案例

| | 北京（架空线网） | 杭州（真实线网） |
| :--- | :--- | :--- |
| 输入 | 矢量 PDF，1 页 | 位图截图 1920×1341 |
| 规模 | 约 500 km | 516 km / 12 线 / 262 站 |
| 核心区密度 | 19,332 人/km² | 10,801 人/km² |
| 核心区 `D/D*` | **1.34**（过线） | **0.77**（不过线） |
| 关键结构 | 正交网格 + 环线 | 不规则网格，无环线 |
| 主要约束 | 放射段成本 | 核心区密度本身 |
| 交付 | 34 页 / 16 表 | 29 页 / 13 表 |

两个案例的结论方向相反，原因不在方法而在参数：杭州核心区密度只有北京的 56%，摊薄不了同等的地下造价。这正是"条件式结论"的意义——同一个模型，换一组数据就该给出不同答案。

> [!NOTE]
> 杭州那次暴露了一个真实 bug：分页体检把页脚页码算作内容，导致每页填充比都是 1.0，孤行页全部漏报。已修复（跳过落在下边距之外的文本块）。

---

## 脚本速查

<details>
<summary><b>prepare_figures.py</b> — PDF/图片 → 高清插图</summary>

| 参数 | 默认 | 说明 |
| :--- | :--- | :--- |
| `--input` | 必填 | PDF 或常见位图 |
| `--outdir` | 必填 | 输出目录 |
| `--width` | 2600 | 图 1 输出宽度。满版 15.6cm 时 DPI ≈ 宽度/6.14 |
| `--dpi` | 1200 | PDF 渲染 DPI |
| `--crop-ratio` | 0.16 | 图 2 裁剪占全宽比例，倒数为放大倍数 |
| `--crop-center` | 自动 | 归一化坐标 `cx,cy` |
| `--aspect` | 1.6 | 图 2 宽高比。转换器会拉满版心，宽高比决定显示高度 |
| `--no-crop` | 关 | 只输出全图 |

输出 `fig1`、`fig2` 与 `manifest.json`。低于 150 DPI 会告警。

</details>

<details>
<summary><b>lint_report.py</b> — 编号与引用自检</summary>

检查表号/图号是否按文档顺序连续、交叉引用是否指向存在的章、括号是否配平、`--stale` 指定的旧值是否残留、段落是否超长。

`--strict` 时有 error 即退出码 1。

</details>

<details>
<summary><b>export_pdf_check.py</b> — 分页填充度体检</summary>

调 Word 导出 PDF，按**内容实际占用的纵向高度**判定填充比（文字块与图片 bbox 一并计入，页脚排除）。低于 0.55 视为需要处理。

</details>

<details>
<summary><b>html_to_md.py</b> — 定稿 HTML 反解 Markdown</summary>

修订多轮后，stage1 的稿子很容易落后于成品；与其逐条字符串替换，不如重建一份。

</details>

---

## 已知限制

| 限制 | 影响 | 应对 |
| :--- | :--- | :--- |
| 低分辨率位图线路仅 1–2 px | 逐线归属与颜色分组不可靠 | 只做到拓扑层面，报告中声明 |
| 造价倍率 `ρ` 缺本地实测 | 高架/地下成本区间偏宽 | 取行业区间 2–3，软土取下限 |
| `b_s` 与 `w` 需实测 | 直接决定结论符号 | 列为可研阶段首要补充项 |
| 表格分页无样式控制 | 表题可能与表体分离 | 表前补 3 行正文顶下去 |
| Word TOC 行距不可压 | 目录易溢出成两页 | 15 页以内不放目录 |

> [!TIP]
> 表题孤行时，补的字数必须够——caption 距版心底 29 pt 时补 2 行不够，需约 45 pt（3 行）。

---

## 换城市要改什么

| 项 | 改动位置 |
| :--- | :--- |
| 环线规则、票价、数据源 | 新建 `references/city-<city>.md` |
| 造价参照 | 城市档案第 6 节 |
| 规划新建区 | 城市档案第 7 节，无则删除该小节 |
| 章节结构、模板、脚本 | **不改** |

城市档案的六类数据：

1. 基本信息（行政区、统计口径、数据主源）
2. 敷设规则（环线定义、例外）
3. 人口（分区人口、面积、密度）
4. 产业（分区 GDP、地均产出、职住分离）
5. 票价（依据文件、档位、折扣、例外）
6. 造价参照（同城、同制式、有拆分）

缺任何一类都会让某个章节无法落地。

---

## 维护

技能由 `agent_created: true` 标记，可用 `skill_manage` 修改或删除。

修改脚本后建议回归一次：拿 [`references/example-walkthrough.md`](./references/example-walkthrough.md) 里的北京案例重跑，对比三组数是否仍然一致：

| 校验项 | 期望值 |
| :--- | :--- |
| 核心区密度 | 19,332 人/km² |
| 核心区 `D/D*` | 1.34 |
| 全网成本 | 4,035–5,239 亿元（2025 年不变价） |

---

<div align="center">
<sub>本 README 使用 GitHub Flavored Markdown 编写，含 mermaid 流程图与折叠块。</sub>
</div>
