# 写作02｜学术语言润色 Skill（最小编辑式）— v1 单文件版

> 本文件为 `writing02-polish/submission/` 全部提交内容的合并版，便于一次上传到 GitHub 仓库 https://github.com/lx333444/paper-translator-v4 。与挑战提交版内容一致。

---

## 1. SKILL.md（技能本体）

---
name: minimal-edit-academic-polish
description: 对学术文本（中文/英文/中英混排，含 LaTeX、Markdown 片段）做"最小编辑式"语言润色：逐句修正语法、句法、用词、语域与冗余，同时守住限定词强度、数字与单位、引用编号、图表指向、否定范围、量词、因果与相关等语义保护区，并逐句交付"原文—改文—类型—理由"修改清单与术语表。适用于学术语言润色、改写、校对、中英表达质量提升、双语对照等任务；不适用于纯内容问答、综述撰写或需要新增事实的生成。Use for sentence-level, minimal-edit polishing of academic prose that must preserve meaning, numbers, citations and figure references while fixing grammar, register and redundancy.
---

# 学术语言润色（最小编辑式）

把学术文本改得**对、像、没改坏、讲得清**。核心方法：**逐句判错 → 只改错处 → 保护区一字不动 → 每句留修改清单**。绝不做整段重写，绝不偷偷加强或削弱结论。

**触发判断**：任务要求"润色/改写/校对/中英表达质量/双语对照/术语统一"且输入是已有学术文本时，用本技能。任务要求"从零写正文/回答问题/新增事实"时不用本技能；若输入只是问答或空材料，直接输出"无需润色，材料不足"并 `status=insufficient_evidence`。

## 铁律（六条）

1. **逐句处理**：以句号为最小单位逐句润色，禁止整段重写、禁止换一种说法掩盖错误。
2. **只改错处**：每句先问"改不改"，再问"怎么改"；没错的句子原样保留，只记 `no_change`。
3. **保护区不动**：限定词、数字/单位、引用编号、图表指向、否定、量词、因果vs相关、专有名词/术语一律不改写、不增删、不换位（清单见下）。
4. **每处改动必留痕**：改任何一处都写进修改清单，格式固定为 句号｜原文｜改文｜类型｜理由｜保护区核查。
5. **先落盘再完善**：读完契约后立即写一版合法 `/app/output/result.json`（含 `case_id` 与 `output_contract` 全字段），之后增量更新；中途异常也绝不留下空产物。
6. **真实落盘**：`polished.md` 与 `result.json` 必须用写文件工具真实写到 `/app/output/`，不是只在回复里贴文本。

## 执行步骤（四步）

### ① 读契约（逐字抄，不臆造）

读 `/input/case.json`（若没有就在 `/input/`、`/app/`、当前目录找 `task.md`），逐字记下并抄到纸上：
- `case_id`；
- `output_contract`（也可能叫 `outputContract` / `result_schema` / `output`）里的**每一个字段名**——最后 `result.json` 必须在**顶层原样包含这些字段**（不改名、不删键、缺值填 `null`），并同时在 `output_contract` 对象里原样回填一份（两份值一致，防止评委取字段时猜嵌套层级）；
- 任务类型（润色/改写/校对/双语）、目标体裁（期刊论文/学位论文/基金申请书/审稿回复/摘要）、受众、目标语言、材料路径。

然后把**每个材料文件逐段完整读一遍**（不跳读；PDF 用 pdf-text-tool，扫描件用 ocr-tool），边读边记：原文正文、出现的数字/单位/引用/图表指向、缩写与专有名词。读完再动手，不要凭文件名猜内容。

**读完契约立即写一版 `result.json` 到 `/app/output/result.json`**：`case_id` 填实际值、`status="partial"`、`output_contract` 各字段先填 `null`，其余默认字段给空数组。之后每完成一步就增量更新，任何异常都不留空产物。

### ② 切句 + 建术语表

1. **切句编号**：把待润色正文按句末标点（。！？；. ! ? 及换行）切分成句子，从 1 开始连续编号，句号 = 句子 ID。公式块、代码块、参考文献条目、图表题注**整体保留为一"句"**，不拆。
2. **建术语表**：扫出所有缩写、专有名词、同义异写（中英文各一列），写入 `glossary.md`。规则见"术语表规则"。术语表一旦建立，后续所有改写都以它的规范写法为准。

### ③ 逐句润色（每句过"四问 + 决策表"）

对每个句子（含中英混排），按顺序回答四问，全部"否"则该句记 `no_change` 不改：

| 一问：有没有硬错误 | 二问：像不像学术文本 | 三问：有没有冗余 | 四问：保护区有没有被动 |
|-|-|-|-|
| 主谓一致、时态/语态、冠词/介词、单复数、悬垂修饰、标点、长句不通、用词/搭配错误 | 口语化、宣传化（突破性/革命性/重大）、绝对化（总是/绝不/完美）、人称误用（我们/我认为）、语域不符目标体裁 | 名词化堆叠、中式英语、直译腔、重复啰嗦、逻辑连接词滥用 | 见"保护区清单"；动了就立即回退 |

- **怎么改**：只改错处，保留该句其余原词与原词序；一句话通常只改 1–3 处。改完自己读一遍确认"没改坏"。
- **长句切分**：句子过长（中文 >80 字、英文 >40 词且有多层从句）时，可切成两句，但必须在修改清单里记一条 `syntax` 改动，说明"切分为 2 句"；切分后每句的保护区内容仍要原样保留。
- **双语任务**：中译英/英译中时，先按目标语重写句意，再对照保护区清单逐项核对；译文里的数字、单位、引用、图表指向、限定强度必须与原文一致。双语对照结果即修改清单的"原文—改文"两列（源语言在原文列、目标语言在改文列），无需另建对照表。

**任务类型变体**（按 case.json 的 task_type 走，仍逐句处理）：

| 任务类型 | 执行口径 |
|-|-|
| 润色（polish） | 最小编辑：只改错误与语域/冗余，保护区不动（本技能默认） |
| 改写（rewrite） | 可换句式、切分/合并长句，但仍逐句对应、保护区不动、每句留清单 |
| 校对（proofread） | 只列问题清单（句号+问题+位置+建议），正文不改或仅在作者同意后改；改动记 `change_record` |
| 双语（translate/bilingual） | 逐句翻译，数字/单位/引用/图表/限定强度守恒，术语命中词表 |

### ④ 语义守恒校验 + 落盘

1. 把润色前正文存为 `original.txt`、润色后正文存为 `revised.txt`（都在 `/app/work/`），运行本 SKILL.md 同目录下的 `scripts/semantic_guard.py`（先 `ls` 找脚本所在目录，常见为 `/skills/weekly-skill/scripts/semantic_guard.py` 或 `/app/submission/scripts/semantic_guard.py`，用实际存在者）：
   ```
   python3 <skill目录>/scripts/semantic_guard.py \
     --original /app/work/original.txt --revised /app/work/revised.txt \
     --out /app/work/semantic_guard.json
   ```
2. 读 `semantic_guard.json`：`verdict=pass` 则通过；`verdict=warn` 则回到对应句子，把被改掉的数字/引用/图表/限定词改回来，或在修改清单里**逐条写明"该差异为有意改动及理由"**（仅允许"删除冗余副词"这类明确理由，不允许擅自改动数据/引用/图表指向）。用 `semantic_guard.json` 里抽出的数字/引用/图表指向**回填 `result.json` 的 `facts_and_sources`**：每个数字、引用编号、图表指向占一行，`source` 写所在句号，`status=verified`；术语另从 `glossary` 补齐。
3. 脚本不可用时，按"交付前自查"第 1–4 条手工核对，并在 `result.json` 的 `degradations` 记一条 `semantic_guard_unavailable`。
4. 落盘四个文件：`/app/output/polished.md`（**保留原文档结构**——标题、段落、换行、公式块、代码块、参考文献条目、图表题注位置不变，只替换被改动的句子；题目指定 .tex/.docx 则用对应格式，LaTeX/Office 输出时用 latex-compiler / office-renderer 生成 PDF/PNG 预览，路径写进 result.json 的 `preview_path`）、`/app/output/change_record.md`、`/app/output/glossary.md`、`/app/output/result.json`。

## 保护区清单（改动即错，一字不动）

| 保护区 | 内容 | 示例（禁止改写/增删/换位） |
|-|-|-|
| 限定强度词 | 语气强弱的词，不升级不降级 | 可能/或许/似乎/表明/提示/证实/证明；may/might/could/suggest/indicate/demonstrate/prove |
| 数字与单位 | 数值、单位、误差、区间、统计量 | 42.3%、12.5 mg/mL、n=24、P<0.05、±2.1、10–20 |
| 引用编号 | 文内引用与参考文献对应 | [1]、[2,3]、[12-15]、(Smith, 2020)、（张等，2020） |
| 图表指向 | 图/表编号与子图 | Fig. 2、Figure 2A、Table 1、图 2、表 3 |
| 否定范围 | 否定词及其作用范围 | not/no/never/without；不/未/无/非/从未 |
| 量词 | 范围与数量限定 | all/some/most/few/none；所有/部分/少数/大多数 |
| 因果 vs 相关 | 因果与相关不互换 | cause/lead to/correlate with/associated with；导致/引起/相关/关联 |
| 条件句 | 条件不改成结论 | if/unless/when/provided；若/当…时/除非 |
| 专有名词与术语 | 不译不改不换写法 | 基因名、化合物、模型名、机构名、设备型号 |

判断不清时**宁可不改**，把该句记入 `human_confirm` 交作者确认，不要赌。

## 修改类型（封闭集合，标签只用这些）

`grammar`（语法：主谓一致/时态/语态/冠词/介词/单复数/悬垂修饰）｜`syntax`（句法：长句切分/语序/并列结构）｜`punctuation`（标点）｜`word_choice`（用词/搭配，不含术语改写）｜`register`（语域：口语化/宣传化/绝对化/人称）｜`redundancy`（冗余：名词化/中式英语/直译腔/重复）｜`terminology`（术语统一/缩写首次出现，改写成规范形式）｜`cohesion`（衔接：逻辑连接词、指代）｜`no_change`（该句无需修改）。

## 术语表规则

- 同一概念全篇只用一种写法；发现两种写法（如 "IL-6" 与 "白细胞介素-6"、"model" 与 "模型"）时，取正文首现/更规范者作 `canonical`，其余列为 `variants`。
- 缩写首次出现必须"全称（缩写）"，如"白介素-6（IL-6）"；后文统一用缩写。
- 大小写、连字符统一（如 "pre-trained" 全篇一致，不混用 "pretrained"）。
- 中英双语任务：建立中英对照术语对，译文术语必须命中词表，不临时另译。
- 术语本身冲突（材料两处对同一缩写给出不同全称）→ 两处并列，标 `conflict`，进 `human_confirm`，不改其中任何一处。

`glossary.md` 表格固定四列：`术语/缩写`｜`规范写法`｜`首次出现位置（句号）`｜`变体`。

## 修改清单模板（change_record.md）

每句一行，**覆盖全部句子**（含未改句），列固定六列：

| 句号 | 原文 | 改文 | 类型 | 理由 | 保护区核查 |
|-|-|-|-|-|-|
| 1 | … | （未改） | no_change | — | 通过 |
| 2 | The resutls shows… | The results show… | grammar | 主谓一致：results 复数 | 通过 |
| 3 | 该结论可能提示… | （未改） | no_change | — | 通过 |

- 改文的理由必须具体到"改了哪个语法点/删了哪个冗余词"，足以让第三方判断"这处该不该改"；只写"更通顺"不得分。
- 保护区核查列：改动若触及保护区，写"涉及保护区，已回退/已说明"；未触及写"通过"。

## result.json 模板（以 case.json 的 output_contract 为准，并叠加下面字段）

```json
{
  "case_id": "…",
  "status": "success|partial|failed|insufficient_evidence",
  "【output_contract 的每个字段名】": "【原样顶层回填，值 = 下面 output_contract 里的值】",
  "output_contract": { "…": "原样回填 case.json 里的每一个契约字段（与顶层同名字段值一致）" },
  "output": {
    "polished_path": "polished.md",
    "polished": "【润色后全文内联到这里】",
    "change_record_path": "change_record.md",
    "glossary_path": "glossary.md",
    "preview_path": null
  },
  "change_record": [
    {"sent_id": 1, "original": "…", "revised": "…", "type": "grammar", "reason": "…", "protected_check": "通过"}
  ],
  "glossary": [
    {"term": "…", "canonical": "…", "first_occurrence": "句3", "variants": ["…"]}
  ],
  "semantic_guard": { "verdict": "pass", "warn_reasons": [] },
  "facts_and_sources": [
    {"kind": "数字|引用|图表|术语|论断", "value": "…", "source": "原文句号", "status": "verified|conflict"}
  ],
  "gaps": [], "conflicts": [], "human_confirm": [], "degradations": [],
  "uncertainty": "材料不足/冲突/无来源的具体说明",
  "limits": "本技能不改变作者主张；未确认项已标注"
}
```

## 交付前自查（机械"数一数"，不满足就回去补）

1. **数句**：原文句数 = 改文句数（除清单里明确记了 `syntax` 切分/合并的句）？
2. **数数字**：`semantic_guard.json` 里 `numbers_units`、`citations`、`figure_refs` 的 `missing`/`added` 都为空？
3. **数改动**：`change_record` 行数 = 总句数？每句都有 句号/原文/改文/类型/理由？
4. **查类型**：每个改动标签都在封闭集合内？`no_change` 句没有夹带实际改动？
5. **查理由**：每条理由具体到语法点/删改词，不是"更通顺/更学术"？
6. **查术语**：同一概念在改文里只出现一种写法？缩写首次出现是"全称（缩写）"？
7. **查契约**：`result.json` 的 `case_id` 和 `output_contract` 每个字段都有值（没有就填 `null`）？`status` 与实际一致？
8. **查落盘**：四个文件都在 `/app/output/` 且可打开？

## 异常处理（Failure modes）

| 症状 | 动作 |
|-|-|
| 材料缺失/打不开 | 产出能产出的部分，`status=partial`，`gaps` 记"无法读取 X" |
| 术语表内部冲突 | 两处并列、标 `conflict`、进 `human_confirm`，不改任一处 |
| 目标文体/受众不明 | 用中性学术语域，`assumptions`/`uncertainty` 记"文体未指定" |
| 超长输入（>4000 字） | 按句号顺序分批（每批 ≤3000 字）处理，句号连续编号，不抽样 |
| 编码混乱/乱码 | 用 utf-8-sig→utf-8→gb18030 顺序容错读取；坏段跳过并记 `degradations` |
| 公式、代码、引用条目混杂 | 这些块整体保留不译不改，只润色正文文字 |
| 中英日混排 | 各语种按自身语法润色，术语做中英对齐，不混用标点 |
| `semantic_guard` 报 warn | 回改被改掉的数字/引用/图表/限定词；确属有意改动则逐条写明理由 |
| 脚本不可用/工具失败 | 走手工自查 1–4 条，`degradations` 记原因，`status=partial` |
| 输入不是待润色文本 | 输出 `status=insufficient_evidence`，不擅自改写 |

## 预算与降级

运行预算：64 次模型请求、900 秒、单次回复 ≤16384 tokens。切句、术语扫描、语义守恒校验用脚本（0 请求），模型请求只用于逐句判断与改写。预算不足时按序降级：① 先保证 `polished.md` 全文 + `change_record` 逐句清单（这两项是评分核心，不可砍）；② 再补 `glossary.md`；③ 最后补 `facts_and_sources`。被降项记入 `degradations` 并置 `status=partial`。

## 配套资源（与本 SKILL.md 同目录，用相对路径读）

`scripts/semantic_guard.py`（语义守恒校验，确定性）、`resources/glossary-template.md`（术语表与缩写规则）、`resources/style-guide.md`（分体裁语域与中英表达规则）、`resources/change-record-schema.md`（修改类型与清单字段详解）、`resources/rubric-checklist.md`（对照评分细则的自查表）、`examples/sample-polish.md`（示意调用与输出，已标注为示例）、`README.md`（使用与方法说明）。


---

## 2. README.md（使用与方法说明）

# 学术语言润色（最小编辑式）Skill —— 使用与方法说明

## 用途

对学术文本（中文 / 英文 / 中英混排，含 LaTeX、Markdown 片段）做**最小编辑式**语言润色：逐句修正语法、句法、用词、语域与冗余，同时守住"限定词强度、数字与单位、引用编号、图表指向、否定范围、量词、因果 vs 相关、专有名词/术语"等语义保护区，并交付逐句"原文—改文—类型—理由"修改清单与术语表。

## 解决的核心问题（对应题目四个考察点）

1. **改得对**：只改真正的硬错误（语法、句法、搭配、标点、用词），不是换一种说法掩盖。
2. **说得像**：按目标体裁（期刊/学位论文/基金/审稿回复/摘要）与语域改写，术语全篇统一，仍像同行写的文本。
3. **没改坏**：限定强度、数据单位、引用编号、图表指向原样保留；因果与相关不互换。
4. **讲得清**：每处改动有原文、改文、类型、理由，第三方能据此判断"这处该不该改"。

## 适用条件（触发）

- **该触发**：任务要求"润色/改写/校对/中英表达质量/双语对照/术语统一"，且输入是已有学术文本。
- **不该触发**：纯内容问答、从零写正文、需要新增事实的生成——这些不是润色，不擅自改写。

## 输入

- `/input/case.json`：`case_id`、任务类型、体裁/受众/语言、`output_contract`（必须原样回填）、材料路径。
- `/input/task.md`（可选）：题目约束。
- 材料文件：待润色的正文（md/txt/LaTeX/docx/PDF；PDF 用 pdf-text-tool，扫描件用 ocr-tool）。

## 输出（全部在 `/app/output/`）

| 文件 | 内容 |
|-|-|
| `result.json` | `case_id` + `output_contract` 全字段 + 默认字段（status / output / change_record / glossary / semantic_guard / facts_and_sources / gaps / uncertainty 等） |
| `polished.md` | 润色后的完整文本（可编辑） |
| `change_record.md` | 逐句修改清单（七列：句号/原文/改文/类型/理由/保护区核查） |
| `glossary.md` | 术语表（四列：术语/规范写法/首次出现位置/变体） |

## 关键方法

**最小编辑四步法**：① 读契约（逐字抄字段名）→ ② 切句 + 建术语表 → ③ 逐句润色（每句过"四问 + 决策表"，只改错处）→ ④ 语义守恒校验（`semantic_guard.py` 确定性比对）+ 落盘。

设计要点：
- **保护区清单**（限定词/数字单位/引用/图表指向/否定/量词/因果/条件/专有名词）作为硬约束，杜绝"润色中偷偷加强或削弱结论"。
- **逐句修改清单覆盖全部句子**（含 `no_change` 句），用"删不掉、填不满就露馅"的结构证明"逐句处理"。
- **确定性语义守卫脚本**：抽取受保护项比对原文/改文，差异写进 JSON；warn 则回改或逐条说明理由。
- **弱模型防呆**：机械"数一数"自查（数句、数数字、数改动、查类型、查理由、查术语、查契约、查落盘）。

## 相对朴素"整段重写"做法的差异（创新边界）

| 朴素做法 | 本 Skill |
|-|-|
| 整段重写，限定词消失、数字被顺手改掉 | 逐句最小编辑，保护区清单 + 脚本守卫，数字/引用/图表指向一字不动 |
| 术语在引言与方法之间漂移 | 先建术语表，全篇按规范写法回扫统一 |
| 只给一句"更通顺了" | 每处改动带 类型标签 + 具体理由，可被第三方复核 |
| 缩写首次出现无全称、大小写混乱 | 术语表规则强制"全称（缩写）"与大小写/连字符统一 |
| 双语任务直译腔、术语临时另译 | 中英术语对齐 + 主语/信息重心重组规则 |

该管线把"润色"变成"可复核的逐句推导"，是质量增益与结果可核验性的来源；平台用固定案例、基础 Agent 对照验证该增益。

## 相对既有方案的边界（创新证据）

| 比较对象 | 其典型失败 | 本 Skill 的差异与价值 |
|-|-|-|
| 基础 Agent | 整段重写、限定词消失、数据/引用被顺手改掉 | 逐句最小编辑 + 保护区清单 + 脚本守卫，守恒可证明 |
| 通用写作工具 | 只给写作建议或换一种说法，不给逐句对照 | 交付"润色全文 + 逐句类型/理由清单"两个实物 |
| 翻译工具 | 中译英直译腔、术语临时另译、语序照搬 | 术语表对齐 + 主语/信息重心重组规则 |
| 人工润色基线 | 依赖个人语感、不可复现、术语靠记忆 | 术语表 + 确定性脚本，他人可复跑同口径 |

验证方式：同一原文、同一术语表、同一验收标准下，本 Skill 与上述基线可同口径对照；`semantic_guard` 的确定性输出提供可复核证据（平台固定案例对照 + 盲评）。

## 依赖与资源

- 运行环境提供：`scientific-python`（Python3）、pdf-text-tool、ocr-tool。
- 自带脚本 `scripts/semantic_guard.py` 纯标准库实现，无第三方依赖。
- 自带模板见 `resources/`（术语表模板、风格指南、修改类型详解、评分细则自查表）。

## 适用边界

- 只改语言，不改作者主张；不做事实核查的新增，不补造数据。
- 语义保护区内的内容一律不改；确需改动（如删无证据的夸大）必须逐条写明理由并交作者确认。
- 材料缺失/冲突处显式标注，不猜测。

## 失败处理

- 材料缺失/打不开：产出能产出的部分，`status=partial`，`gaps` 记录。
- 术语冲突：并列 + `conflict` + `human_confirm`。
- 脚本不可用：降级为手工自查，`degradations` 记录，`status=partial`。
- 输入非待润色文本：`status=insufficient_evidence`，不擅自改写。

## 自查方法

1. 跑 `scripts/semantic_guard.py`，`verdict=pass` 或逐条说明差异理由。
2. 对照 `resources/rubric-checklist.md` 逐项打勾（实际效果/使用增益/创新/可靠/生态五维）。
3. 对照 SKILL.md"交付前自查"八条机械数一数。

## 失败模式与实践经验

1. **最常见 0 分原因**：`/app/output/result.json` 缺失或漏掉 `output_contract` 字段 → 先落盘，含 `case_id` 与契约字段。
2. **整段重写**（基础 Agent 典型失败）：限定词/数据/引用被改 → 逐句最小编辑 + 保护区清单 + 脚本守卫。
3. **只给写作建议不给成品** → 必须交付"润色后全文 + 逐句清单"两个实物。
4. **理由空洞**（"更通顺"）→ 理由写到具体语法点/删改词。
5. **术语漂移** → 先建表再回扫，缩写首次出现"全称（缩写）"。
6. **只有正文没有修改记录** → 每句占一行，`no_change` 也记。

## 版本与仓库

本 Skill 的源码与版本历史托管于 GitHub：https://github.com/lx333444/paper-translator-v4


---

## 3. resources/ 配套资源

### 3. glossary-template

# 术语表与缩写规则（glossary）

本文件是术语治理的**唯一口径**。润色开始先扫描原文建表，之后全篇改写都以本表的"规范写法"为准。

## 表格模板（glossary.md 固定四列）

```markdown
| 术语/缩写 | 规范写法 | 首次出现位置（句号） | 变体 |
|-|-|-|-|
| IL-6 / 白细胞介素-6 | IL-6 | 句3（白介素-6（IL-6）） | 白介素-6、interleukin-6 |
| pre-trained / pretrained | pre-trained | 句7 | pretrained |
| 性能 / performance | performance | 句2 | 效能 |
```

## 建表规则

1. **发现而非假设**：只收录原文里实际出现的术语；原文没出现的术语不进表。
2. **一词一行**：同一概念只占一行；多种写法合并，`规范写法` 取正文首现或更规范者，其余入 `变体`。
3. **缩写首次出现**：正文中缩写第一次出现必须是"全称（缩写）"，如"白介素-6（IL-6）"；后文统一用缩写。原文首次出现已含全称则保留该形式，不必重造。
4. **大小写与连字符统一**：同一术语全篇唯一写法（`pre-trained` 不混 `pretrained`；`RNA-seq` 不混 `RNASeq`）。
5. **中英对齐**：双语任务为每个术语建立中英对照对；译文中的术语必须命中词表，不临时另译（`术语/缩写` 与 `规范写法` 列各写中、英）。
6. **冲突不裁决**：材料两处对同一缩写给出不同全称时，两处并列、标 `conflict`、进 `human_confirm`，改写时不改动其中任何一处。

## 术语不一致的常见形态（扫描时对照排查）

| 形态 | 示例 | 处置 |
|-|-|-|
| 中英同义混用 | 白细胞介素-6 / IL-6 | 统一为规范写法 |
| 大小写漂移 | Deep learning / deep Learning | 统一大小写 |
| 连字符漂移 | state-of-the-art / state of the art | 统一连字符 |
| 缩写全称缺失 | 首次出现直接写 IL-6 无全称 | 补"全称（缩写）"，记 `terminology` 改动 |
| 同义异写 | 效能 / 性能 / performance | 统一为一词 |
| 单复数/派生漂移 | model / models / modeling 混用表同一概念 | 按语法需要保留，但概念名统一 |

## 产出要求

- `glossary.md` 建全 = 表格行数 ≥ 原文实际术语数（扫描后不遗漏）。
- 改文里每次术语出现，都等于该行"规范写法"；不一致就是漏改，回补。
- 术语未收录但在改文中需要新出现的译名/写法，先回查材料是否已有规范写法；无则进 `human_confirm` 交作者确认，不擅自新造。

### 3. style-guide

# 分体裁语域与中英表达规则（style guide）

本文件给出"说得像"的判据：改后文本要符合目标体裁、语域与同行写作习惯。润色时先确认目标体裁，再按对应规则改；体裁未指定时用"中性学术语域"。

## 1. 分体裁语域

| 体裁 | 语气 | 常见问题与改法 |
|-|-|-|
| 期刊论文/摘要 | 客观、克制、第三人称 | 删"我们/本文证明"的绝对化；改"我们发现"为被动或"结果表明" |
| 学位论文 | 客观、完整、可追溯 | 与期刊论文同；长句可保留但要通顺 |
| 基金申请书 | 严谨但凸显价值 | 删夸大宣传（革命性/颠覆性/国际领先）；保留"有望/潜在"等恰当限定 |
| 审稿回复 | 礼貌、具体、逐一回应 | 删对抗性/口语；改"你们错了"为"感谢指出，已修改" |
| 英文摘要 | 正式、信息密集、避免中式直译 | 见第 3 节 |

## 2. 学术语气红线（命中就改，改法写 `register`）

| 问题 | 示例 | 改为 |
|-|-|-|
| 口语化 | 我们觉得这个结果挺好的 | 该结果支持… |
| 宣传化 | 本成果革命性突破 | 本研究提出了…（或按强度改"为…提供了新的方法"） |
| 绝对化 | 总是/从不/完美/必然 | 通常/极少/接近最优/倾向于（按证据强度） |
| 人称误用 | 我认为/我们觉得 | 本文/本研究/结果表明（或第三人称） |
| 情绪化 | 遗憾的是/令人震惊 | 值得注意的是/需要说明 |

> 注意：删"绝对化/宣传化"属于**有意改动限定强度**，必须在修改清单注明理由，并通过 `semantic_guard` 逐条核对——只允许改"无证据的夸大"，不允许把"可能"改成"证明"。

## 3. 中英表达质量（中式英语/直译腔）

| 形态 | 示例 | 改法 |
|-|-|-|
| 冗余名词化 | make an improvement | improve |
| 直译腔 | with the development of science | 删掉或改写为直接主语 |
| 主语虚化 | There is a problem that… | 直接写主语 |
| 连接词滥用 | First… Second… And… So… | 按逻辑关系精简，不硬套序数 |
| 信息重心错位 | The method was used by us | We used the method（或主动语态重组） |

中文→英文时：先定主语与信息重心，再重组句子；不要逐词直译，但数字/单位/引用/图表指向/限定强度必须与原文一一对应。

## 4. 中性学术语域（体裁未指定时的默认）

- 客观第三人称；不用"我/我们觉得"。
- 句式完整、标点规范；中文用全角标点、顿号，英文用半角标点。
- 不擅自升/降结论强度；原句"可能/表明/证实"原样保留。
- 公式、代码、引用编号、图表编号原样保留。

## 5. 语域改动记录要求

所有 `register` 类改动在修改清单"理由"列写清"改了什么表述、为何不符合体裁、改成什么"，不得只写"更学术"。

### 3. change-record-schema

# 修改清单字段与修改类型详解（change-record schema）

本文件定义修改清单（change_record）的**唯一字段口径**与修改类型**封闭集合**。result.json 的 `change_record` 与 `change_record.md` 都用此口径。

## 1. 字段口径（每句一条记录，六列/六字段）

| 字段 | 说明 | 必填 |
|-|-|-|
| sent_id / 句号 | 切句后的句子编号，从 1 连续 | 是 |
| original / 原文 | 该句原文，逐字复制 | 是 |
| revised / 改文 | 该句改后文字；未改句写"（未改）" | 是 |
| type / 类型 | 封闭集合之一（见下） | 是 |
| reason / 理由 | 具体到语法点/删改词，能让第三方判断"该不该改" | 是（no_change 可写"—"） |
| protected_check / 保护区核查 | "通过" 或 "涉及保护区，已回退/已说明" | 是 |

## 2. 修改类型封闭集合（标签只用这些）

| 标签 | 含义 | 典型理由写法 |
|-|-|-|
| grammar | 主谓一致、时态、语态、冠词、介词、单复数、悬垂修饰 | "主谓一致：results 为复数，shows→show" |
| syntax | 长句切分/合并、语序、并列结构 | "该句含三层从句，切为 2 句" |
| punctuation | 标点、大小写、连字符 | "分号后加逗号；句首大写" |
| word_choice | 用词/搭配（不含术语改写） | "conduct an analysis→analyze（动词化）" |
| register | 语域：口语化、宣传化、绝对化、人称 | "删'革命性'，改为'提出了'" |
| redundancy | 冗余：名词化、中式英语、直译腔、重复 | "删冗余名词化 make an improvement→improve" |
| terminology | 术语统一、缩写首次出现 | "统一 IL-6；首次出现补'白介素-6（IL-6）'" |
| cohesion | 衔接：逻辑连接词、指代 | "therefore 改为 hence，与前句因果一致" |
| no_change | 该句无需修改 | "—" |

## 3. 常见失分点（自查对照）

| 症状 | 后果 | 修复 |
|-|-|-|
| 整段重写、不逐句 | 判"不是逐句修改说明" | 强制按句切分，每句一行 |
| 只写"更通顺/更学术" | 理由不可核验 | 写到具体语法点/删改词 |
| no_change 句夹带实际改动 | 清单与全文不符 | 改了就必须记对应类型 |
| 类型标签自造（如"优化"） | 标签不统一 | 只用上表九类 |
| 保护区被改但不写理由 | 判"改坏了" | 回退或写明有意改动+理由 |
| 只记改动句、漏未改句 | 判"未逐句处理" | 每句都占一行 |

### 3. rubric-checklist

# 对照评分细则的自查表（rubric checklist）

交付前逐条打勾，未过则回补。本表把题目评分维度翻译成可执行的检查项。

## 实际效果（40 分）

- [ ] **任务完成度（15）**：交付的是"润色后的完整文本 + 逐句修改说明"，不是写作建议、不是整段重写。
- [ ] **结果正确性（15）**：
  - [ ] 限定强度没被加强/削弱（`semantic_guard` 的 hedges_changed 为空或逐条有理由）；
  - [ ] 数据与单位没被改（numbers_units 的 missing/added 为空）；
  - [ ] 引用编号与图表指向对得上（citations、figure_refs 的 missing/added 为空）；
  - [ ] 术语译法/写法符合领域惯例（命中术语表规范写法）。
- [ ] **结果完整性（5）**：指定章节/段落逐段处理（每句占一行）；术语表建全；缩写/符号首次出现统一；双语对照与修改清单齐全。
- [ ] **结果可核验性（5）**：每处改动有 原文—改文—类型—理由，第三方能据此判断"这处该不该改"。

## 使用增益（25 分）

- [ ] **质量增益（15）**：相比"整段重写"的基础 Agent，本技能逐句最小编辑，在语法、术语一致、语义保持、语气贴合上更稳（平台用固定案例对照验证）。
- [ ] **效率增益（5）**：修改清单一次给全，减少人工逐句核对与返修轮次；不把成本转移到事后校对。
- [ ] **增益可验证性（5）**：同一原文、同一术语表、同一验收标准下可复跑；`semantic_guard` 与清单提供可复核记录。

## 创新增益（15 分）

- [ ] **新增能力（5）**：术语表驱动的全篇一致性回扫 + 限定强度/数字/引用守恒检查（基础 Agent 不具备或难稳定实现）。
- [ ] **方法改进（5）**：最小编辑原则、分句级编辑策略、保护区清单、改写后 `semantic_guard` 回读校验、术语表注入。
- [ ] **创新证据（5）**：README 写明相对基础 Agent/通用写作工具/翻译工具/人工润色的边界与价值。

## 可靠体验（10 分）

- [ ] **调用与易用（3）**：触发条件明确（润色时触发、纯问答不擅自改写）；粘入纯文本/Markdown/LaTeX 片段/章节稿可输出可用结果。
- [ ] **运行稳定（4）**：长文本、分章节、重复运行、不同学科术语下结论不漂移；`semantic_guard` 确定性（同一输入两次结果一致）。
- [ ] **异常处理（3）**：超长输入、编码混乱、公式与引用混杂、中英日混排、术语表冲突、目标文体不明均有明确处置。

## 生态贡献（10 分）

- [ ] **文档完整（3）**：SKILL.md、术语表/风格指南格式、输入输出示例、适用范围、限制与维护信息齐全。
- [ ] **资源可复用（4）**：术语表模板、风格规则、测试文本、评分表与脚本可被他人直接用于自己的稿件与学科。
- [ ] **分享推广价值（3）**：沉淀可分享的案例、评测集与术语治理经验（见 README 与 examples）。

## 硬门槛（任一不过即不合格）

- [ ] `/app/output/result.json` 存在，含 `case_id` 与 `output_contract` 全字段。
- [ ] 无预制答案、无编造数据；缺失处显式标注。
- [ ] SKILL.md 在包根，frontmatter 的 name/description 合法。
- [ ] 资源为 UTF-8 文本，无二进制、无符号链接、无占位 URL。


---

## 4. examples/sample-polish.md（示意示例）

# 最小调用示例（示例，非正式案例结果）

> 以下为**示意输入/输出**，用于说明本 Skill 的调用流程与产物形态；其中的句子、数字与术语均为构造示例，不代表任何真实案例或评分结果。

## 输入（示意）

`/input/case.json`（示意）：

```json
{
  "case_id": "demo-001",
  "task_type": "polish",
  "genre": "journal-abstract",
  "language": "mixed",
  "output_contract": {
    "polished_text": "string",
    "change_record": "array"
  }
}
```

材料 `materials/draft.md`（示意，待润色原文）：

```text
The resutls shows that our method could improved the accuracy to 92.3%. 
We think this is a 突破性 result. 该方法表明，精度提高至 92.3% [12]。
```

## 调用（示意）

Agent 按 SKILL.md 四步执行：
1. 读契约 → 抄下 `case_id=demo-001`、`output_contract` 的 `polished_text`/`change_record` 两字段；
2. 切句（3 句）+ 建术语表（accuracy→精度）；
3. 逐句润色（改 grammar/register，数字 92.3% 与引用 [12] 不动）；
4. 跑 `semantic_guard.py` → `verdict=pass`，落盘四个文件。

## 输出（示意）

`polished.md`（润色后全文）：

```text
The results show that our method could improve the accuracy to 92.3%.
This is a notable result. 该方法表明，精度提高至 92.3% [12]。
```

`change_record.md`（逐句清单，示意节选）：

| 句号 | 原文 | 改文 | 类型 | 理由 | 保护区核查 |
|-|-|-|-|-|-|
| 1 | The resutls shows that our method could improved… | The results show that our method could improve… | grammar | 拼写 resutls→results；主谓一致 shows→show；情态动词后 could improve | 通过 |
| 2 | We think this is a 突破性 result. | This is a notable result. | register | 删口语化人称"we think"与宣传化"突破性"，改中性"notable"；保留原句主张，未升/降结论强度 | 涉及保护区（限定词），已说明 |
| 3 | 该方法表明，精度提高至 92.3% [12]。 | （未改） | no_change | — | 通过 |

`result.json`（示意，节选）：

```json
{
  "case_id": "demo-001",
  "status": "success",
  "output_contract": {"polished_text": "…", "change_record": "…"},
  "change_record": [
    {"sent_id": 1, "original": "…", "revised": "…", "type": "grammar", "reason": "…", "protected_check": "通过"}
  ],
  "semantic_guard": {"verdict": "pass", "warn_reasons": []}
}
```

> 说明：正式评测使用平台提供的 3 个固定案例，本文件仅为接口示例，不冒充正式案例结果。


---

## 5. scripts/semantic_guard.py（语义守恒校验脚本）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""语义守恒检查（semantic guard）：比对"原文"与"润色稿"中的受保护内容。

受保护内容 = 润色时不得擅动、且可用于事后核验的语义承载项：
  1. 数字与单位（含百分号、±、区间、科学计数法、跟随单位）
  2. 引用编号（[1]、[2,3]、[12-15]、(Author, Year)、（作者，年份））
  3. 图表指向（Fig. 2 / Figure 2A / Table 1 / 图 2 / 表 3）
  4. 限定强度词（hedge：可能/表明/证实 与 may/suggest/prove 等）
  5. 量词（all/some/most/所有/部分 等）
  6. 否定词（not/no/never/不/未/无 等）
  7. 因果 vs 相关标记（导致/相关/associated/cause 等）

用法：
  python3 scripts/semantic_guard.py \
      --original /app/work/original.txt \
      --revised  /app/work/revised.txt \
      --out      /app/work/semantic_guard.json

退出码恒为 0；任何缺失/新增/改动都写进 JSON 的 missing / added / changed，
并在 summary 中给出 verdict（pass=守恒 / warn=有差异需回改或逐条说明）。

纯标准库实现，无第三方依赖，确定性输出（同一输入两次运行结果一致）。
"""
import argparse
import json
import re
import sys
from collections import Counter


# ---------------------------------------------------------------------------
# 受保护项抽取：每类返回 [(原文片段, 归一化片段), ...]（按出现顺序，可重复）
# ---------------------------------------------------------------------------

# 数字：整数/小数/科学计数法/百分比，允许跟随一个单位词（字母、%、°C、mL 等）
_NUM = r"(?<![\w])[-+]?\d+(?:\.\d+)?(?:[eE][-+]?\d+)?%?(?!\w)"
_NUM_WITH_UNIT = (
    r"(?<![\w])[-+]?\d+(?:\.\d+)?(?:[eE][-+]?\d+)?\s*"
    r"(?:%|‰|[a-zA-Zµμ°][a-zA-Z0-9/%·.\-]*)?"
)
# ±误差 / 区间
_PM = r"(?<![\w])±\s*\d+(?:\.\d+)?(?:[eE][-+]?\d+)?"
_RANGE = r"(?<![\w])\d+(?:\.\d+)?\s*[–—-]\s*\d+(?:\.\d+)?(?=[^\d]|$)"


def _extract_number_unit(text):
    out = []
    for pat in (_NUM_WITH_UNIT, _PM, _RANGE):
        for m in re.finditer(pat, text):
            tok = m.group(0)
            norm = re.sub(r"\s+", "", tok)
            out.append((tok, norm))
    return out


# 引用编号
_CITATION = (
    r"\[\s*\d+(?:\s*[,，]\s*\d+)*(?:\s*[–—-]\s*\d+)?\s*\]"   # [1] [2,3] [12-15]
    r"|\(\s*[A-Z][A-Za-z]*\s*(?:et\s+al\.?|等人)?\s*,?\s*\d{4}\s*[a-z]?\s*\)"  # (Smith, 2020)
    r"|（\s*[\u4e00-\u9fff]{2,6}\s*(?:等)?\s*，?\s*\d{4}\s*）"  # （张三，2020）
)


def _extract_citation(text):
    return [(m.group(0), re.sub(r"\s+", "", m.group(0)))
            for m in re.finditer(_CITATION, text)]


# 图表指向
_FIGREF = (
    r"(?:Fig(?:ure)?|Figure)\s*\.?\s*\d+\s*[a-zA-Z]?"   # Fig. 2 / Figure 2A
    r"|Table\s*\.?\s*\d+\s*[a-zA-Z]?"                    # Table 1
    r"|图\s*\d+\s*[a-zA-Z]?"                              # 图 2 / 图2
    r"|表\s*\d+\s*[a-zA-Z]?"                              # 表 3
)


def _extract_figure_ref(text):
    return [(m.group(0), re.sub(r"\s+", "", m.group(0)))
            for m in re.finditer(_FIGREF, text)]


# 限定强度词 / 量词 / 否定词 / 因果相关标记：固定词表，中英双语
HEDGES = [
    # 强→弱（英语）
    "prove", "proves", "proved", "demonstrate", "demonstrates", "demonstrated",
    "establish", "establishes", "established", "confirm", "confirms", "confirmed",
    "show", "shows", "shown", "indicate", "indicates", "indicated",
    "suggest", "suggests", "suggested", "imply", "implies", "implied",
    "reveal", "reveals", "revealed", "support", "supports", "supported",
    "may", "might", "could", "can", "would", "should",
    "likely", "unlikely", "possibly", "probably", "potentially", "apparently",
    "approximately", "about", "nearly", "almost", "roughly",
    "seem", "seems", "seemed", "appear", "appears", "appeared",
    "tend", "tends", "tended", "consistent with",
    # 中文
    "证明", "证实", "确立", "显示", "表明", "提示", "暗示", "揭示", "支持",
    "可能", "或许", "也许", "大概", "大致", "约", "大约", "近似", "接近", "几乎",
    "似乎", "看似", "倾向", "倾向于", "初步", "有待", "尚需", "需要进一步",
]

QUANTIFIERS = [
    "all", "every", "each", "some", "several", "many", "much", "most",
    "few", "a few", "none", "no", "any", "both", "neither",
    "所有", "全部", "每一个", "每个", "一些", "若干", "许多", "大部分",
    "绝大多数", "少数", "极少", "无一", "任何", "某些", "两者都", "两者均",
]

NEGATIONS = [
    "not", "no", "never", "none", "without", "fails to", "fail to",
    "failed to", "absence", "absent", "lack of", "unable to", "cannot",
    "不", "未", "无", "非", "从不", "从未", "没有", "缺乏", "无法", "未能",
]

CAUSAL_CORRELATIONAL = [
    "cause", "causes", "caused", "leads to", "led to", "lead to",
    "induces", "induced", "drives", "driven", "results in", "resulted in",
    "correlates with", "correlated with", "associated with", "relates to",
    "related to", "due to", "owing to", "attributable to",
    "导致", "引起", "引发", "促成", "诱发", "驱动", "使得", "造成",
    "相关", "关联", "与", "呈正相关", "呈负相关", "取决于", "归因于",
]


def _word_in_text(word, text):
    """中文词按字面出现；英文词按词边界匹配（避免 'may' 命中 'maybe'）。"""
    if re.search(r"[\u4e00-\u9fff]", word):
        return word in text
    return bool(re.search(r"(?<![A-Za-z])" + re.escape(word) + r"(?![A-Za-z])", text))


def _extract_list(text, words):
    found = []
    for w in words:
        n = len(re.findall(r"(?<![A-Za-z])" + re.escape(w) + r"(?![A-Za-z])", text)) \
            if not re.search(r"[\u4e00-\u9fff]", w) \
            else text.count(w)
        for _ in range(n):
            found.append((w, w))
    return found


def _extract_hedge(text):
    return _extract_list(text, HEDGES)


def _extract_quantifier(text):
    return _extract_list(text, QUANTIFIERS)


def _extract_negation(text):
    return _extract_list(text, NEGATIONS)


def _extract_causal(text):
    return _extract_list(text, CAUSAL_CORRELATIONAL)


EXTRACTORS = {
    "numbers_units": _extract_number_unit,
    "citations": _extract_citation,
    "figure_refs": _extract_figure_ref,
    "hedges": _extract_hedge,
    "quantifiers": _extract_quantifier,
    "negations": _extract_negation,
    "causal_correlational": _extract_causal,
}

# 硬守恒类：任一 missing/added 即 warn（数字、引用、图表指向不得增减）
HARD_CONSERVE = {"numbers_units", "citations", "figure_refs"}


def _norm_list(pairs):
    return [norm for _, norm in pairs]


def _multiset_diff(orig, rev):
    co, cr = Counter(orig), Counter(rev)
    missing = list((co - cr).elements())
    added = list((cr - co).elements())
    return missing, added


def _read(path):
    for enc in ("utf-8-sig", "utf-8", "gb18030"):
        try:
            with open(path, "r", encoding=enc) as f:
                return f.read()
        except (UnicodeDecodeError, UnicodeError):
            continue
    # 最后兜底：忽略错误解码
    with open(path, "r", encoding="utf-8", errors="replace") as f:
        return f.read()


def main(argv=None):
    ap = argparse.ArgumentParser(description="语义守恒检查（润色稿 vs 原文）")
    ap.add_argument("--original", required=True, help="原文文本文件路径")
    ap.add_argument("--revised", required=True, help="润色稿文本文件路径")
    ap.add_argument("--out", required=True, help="输出 JSON 路径")
    ap.add_argument("--tolerance", type=int, default=0,
                    help="允许的硬守恒项缺失数上限（默认 0，超过即 warn）")
    args = ap.parse_args(argv)

    orig_text = _read(args.original)
    rev_text = _read(args.revised)

    checks = {}
    summary = {}
    warn_reasons = []

    for name, extractor in EXTRACTORS.items():
        o_pairs = extractor(orig_text)
        r_pairs = extractor(rev_text)
        o_norm = _norm_list(o_pairs)
        r_norm = _norm_list(r_pairs)
        missing, added = _multiset_diff(o_norm, r_norm)
        # 保序去重展示（保留原文顺序）
        seen = set()
        missing_uniq = [x for x in missing if not (x in seen or seen.add(x))]
        seen = set()
        added_uniq = [x for x in added if not (x in seen or seen.add(x))]
        checks[name] = {
            "original": [t for t, _ in o_pairs],
            "revised": [t for t, _ in r_pairs],
            "missing": missing_uniq,
            "added": added_uniq,
        }
        if name in HARD_CONSERVE:
            bad = len(missing) + len(added)
            summary[name + "_preserved"] = (bad <= args.tolerance)
            if bad > args.tolerance:
                warn_reasons.append(
                    "%s 有 %d 处差异（缺失 %d / 新增 %d）" % (name, bad, len(missing), len(added)))
        else:
            changed = missing_uniq + added_uniq
            summary[name + "_changed"] = changed
            if changed:
                warn_reasons.append("%s 有改动：%s" % (name, "、".join(changed[:10])))

    verdict = "warn" if warn_reasons else "pass"

    result = {
        "original_file": args.original,
        "revised_file": args.revised,
        "checks": checks,
        "summary": summary,
        "verdict": verdict,
        "warn_reasons": warn_reasons,
    }
    with open(args.out, "w", encoding="utf-8") as f:
        json.dump(result, f, ensure_ascii=False, indent=2)
    print(json.dumps({"verdict": verdict, "warn_reasons": warn_reasons},
                     ensure_ascii=False))
    return 0  # 恒为 0：差异只报告，不判失败


if __name__ == "__main__":
    sys.exit(main())

```
