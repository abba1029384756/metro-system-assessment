# metro-system-assessment
这是一个由Deepseek-V4.1-Flash生成的用于评估地铁系统经济合理性的WorkBuddy Skill项目。/This is a WorkBuddy skill project for metro system assessment built by Deepseek-V4.1-Flash.
为什么需要它
规划评估常见的失败不是算错，而是三类结构性问题：
一、把图上没有的东西当成已知。 线网图能告诉你走向和站间距，不能告诉你每公里造价、敷设方式、时间价值。把后者当已知，报告就成了数字游戏。
二、重复计算。 土地增值与时间节省在空间均衡里是同一笔钱（租金是剩余索取者，涨幅恰好等于通勤成本下降的补偿变差），相加等于把收益放大一倍。票款在社会口径下是转移支付，不是收益。诱导客流的票价却必须回加。这几条极易漏。
三、口径混用。 拿全网投资总额当增量资本 K，PVC 会被放大一个量级，任何项目都会被判死。用区级平均密度代替建成区密度，会系统性低估核心区。
这个技能把这些判断写成流程的一部分，并在报告里显式标注哪些是图像直读、哪些是推断、哪些是分析假设。
安装
技能放在用户级目录，跨项目可用：
~/.workbuddy-ai/skills/metro-line-econ-assessment/
已安装则无需操作。分发用打包件：
python <skill-creator>/scripts/package_skill.py \
  ~/.workbuddy-ai/skills/metro-line-econ-assessment
新装或修改后需重启会话，技能才会出现在可用列表里。
依赖：pillow、numpy、pymupdf；分页体检另需 Windows + Word（缺失时自动跳过，不中断流程）。
快速开始
对话里直接说：
用这张线网图评估规划经济合理性，生成报告
附上图片或 PDF 即可。技能会先确认三件事：评估对象（整网还是单线）、敷设规则、篇幅量级——这三项直接决定结论符号，不适合默认。
也可以手动跑：
SKILL=~/.workbuddy-ai/skills/metro-line-econ-assessment

# 1. 图像准备
python "$SKILL/scripts/prepare_figures.py" --input plan.pdf --outdir out/sources

# 2. 排版自检（写完 HTML 后）
python "$SKILL/scripts/lint_report.py" --html out/report.html --stale "旧值1,旧值2"

# 3. 转 docx 后体检分页
python "$SKILL/scripts/export_pdf_check.py" --docx out/report.docx

# 4. 回写 Markdown 中间稿
python "$SKILL/scripts/html_to_md.py" --html out/report.html --out out/draft.md
目录结构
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
SKILL.md 给智能体读，README.md 给人读。两者不重复：流程细节在 SKILL.md，设计理由和边界在这里。
