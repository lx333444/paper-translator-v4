# LaTeX 写作与编译 Skill（写作13 完整作品）

> 挑战：product-arena-07-865de7e4（写作13｜LaTeX 写作与编译）

> GitHub：https://github.com/lx333444/paper-translator-v4

> 本文件是作品的单文件打包版：SKILL.md + 运行脚本 + 参考文档 + 示例 + README 全部内联，可直接上传（网页端/GitHub）。

> 示意输出均已标注为示例，非正式案例结果。


---

## SKILL.md（技能本体）

```markdown
---
name: latex-write-compile
description: 面向 LaTeX 学术写作与编译的闭环 Skill。读取 .tex/.bib/.cls/.sty/模板/PDF 材料，自动选引擎（含 CJK 走 xelatex）多轮编译（nonstopmode + file-line-error），把 .log 解析为"文件:行号:根因:类别"的完整报错清单（不停在第一条），按错误类别给出具体修复策略，循环"编译→诊断→修复→验证"直到 undefined 引用/引用编号命中为 0，并解析 .log 的 File List 产出依赖清单支撑可重复构建。交付可继续编辑的 .tex + 真实编译 PDF + 编译日志 + 修改差异 + 核验清单 + result.json。用于 LaTeX 写作、编译报错修复、公式/表格/引用/版式修正、模板适配、可重复构建等任务；不用于非 LaTeX 纯文本写作或需新增实验事实的任务。Use for LaTeX writing, compile-error fixing, formula/table/citation/layout correction, template adaptation and reproducible builds, delivering editable .tex plus a real compiled PDF, honest compile log, diff and checklist.
---

# LaTeX 写作与编译（编译-诊断-修复-验证闭环）

把一份给定材料（.tex/.bib/模板/PDF/底稿）变成**能编译通过、改得对、可继续编辑、可复现**的交付物。核心方法：**选对引擎 → 完整编译 → 全量报错定位 → 按类修复 → 循环验证 → 留痕交付**。绝不停在第一条报错，绝不把 PDF/截图/不能编译的片段当结果，绝不伪造编译日志。

**触发判断**：任务涉及 LaTeX 源码写作、编译报错修复、公式/表格/引用/版式修改、模板适配或可重复构建，且输入含 `.tex` 或需要产出 `.tex` 时，用本技能。纯文本/非 LaTeX 任务不用本技能；输入为空且无任何 .tex 材料时，输出 `status=insufficient_evidence` 并列出缺口，不凭空造 .tex。

## 铁律（六条）

1. **完整编译不中断**：用 `-interaction=nonstopmode -file-line-error`（不带 `-halt-on-error`），让 TeX 报出**所有**错误后再停；每条错误定位到 文件/行号/根因。
2. **只改错处、改完必复编**：每次修改只针对诊断清单里的具体条目；改完立刻重编验证，未验证的改动不算完成。
3. **交付可编辑源码**：主交付物是 `.tex`（+配套 .bib/.cls/.sty），PDF/日志是"已编译通过"的证据，不是替代源码的结果。
4. **数字/引用/公式/图表指向守恒**：修复不改变材料的数值、引用键、公式含义、图表编号；改了什么写进 `changes[]`（before/after/原因）。
5. **先落盘再完善**：读完契约立即写一版合法 `/app/output/result.json`（含 `case_id` 与 `output_contract` 全字段），之后增量更新；任何异常都不留空产物。
6. **真实落盘**：`.tex`、`compile_log.txt`、`result.json` 必须用写文件工具真实写到 `/app/output/`，编译日志必须是真实进程输出（缺引擎时写结构化未编译记录），禁止伪造。

## 执行步骤（S0–S5）

### S0 扫描 + 立骨架（30 秒 / 2 请求）

1. 读 `/input/case.json`（没有就在 `/input/` 找），逐字记下 `case_id` 和 `output_contract`（也可能叫 `outputContract`/`result_schema`/`output`）里的**每一个字段名**。
2. 立即写一版 `/app/output/result.json`：`case_id` 填实际值、`status="partial"`、`output_contract` 各字段先填 `null`、其余默认字段空数组。之后每步增量更新。
3. 运行本 SKILL.md 同目录的脚本扫描并暂存工程（先 `ls` 找脚本位置，常见 `/skills/weekly-skill/scripts/latex_skill.py` 或 `/app/submission/scripts/latex_skill.py`，用实际存在者；脚本不可用才走纯手工流程并在 `degradations` 记录）：

```
python3 <skill目录>/scripts/latex_skill.py run \
  --input /input --output /app/output --work /app/work
```

`run` 产出：`work/inventory.json`（材料清单）、`work/src/`（暂存的 .tex/.bib/.cls/.sty 工作副本，**原输入不动**）、`output/compile_log.txt`（首次编译日志）、`work/compile_before.json`、`work/diagnosis.json`（报错清单）、`output/result.partial.json` 骨架。

### S1 读材料（通读，不跳读）

把每个材料完整读一遍：主 `.tex`（重点 `\documentclass`、导言区宏包、`\begin{document}` 之后的正文）、`.bib`（每条 entry 的 key/字段）、`.cls/.sty`（模板类与样式文件，尤其"必填项"）、PDF（用 pdf-text-tool；扫描件用 ocr-tool）、`task.md` 的任务要求与目标模板/期刊/发行版约束。边读边记：出现的数字/单位、引用键、公式、图表编号、模板必填项（作者/机构/摘要/关键词/基金号/作者简介等）。**不凭文件名猜内容**。

### S2 判定任务类型 + 核对四个问题

按 `task.md`/`case.json` 的 task_type 走（未给就用诊断结果倒推）：

| 任务类型 | 执行口径 |
|-|-|
| 编译修复（compile_fix） | 以 `diagnosis.json` 为唯一待办清单，逐条修复，循环编译直到 0 错误、undefined 命中 0 |
| 公式修正（formula） | 多行对齐(align/aligned/split)、编号与 `\label`+`\eqref`、符号/上下标、单位 `\mathrm`、变量正斜体、定理证明环境；改后复核公式含义与正文一致 |
| 表格修正（table） | 三线表(booktabs)、宽表 tabularx/longtable、合并 multirow/multicolumn、列宽 p{}、数字列 siunitx/dcolumn；**禁止用 `\resizebox` 缩放掩盖溢出** |
| 引用修正（citation） | `\cite/\ref` 键与 `.bib`/`\label` 一一对应、bibtex 还是 biber、样式(plain/abbrv/unsrt/ieee/numeric)、多遍编译收敛 |
| 模板适配（template） | 换 `\documentclass` 与选项、逐项填模板必填项、层级编号/交叉引用不断、版式合规 |
| 可重复构建（reproducible） | 记录引擎与版本、bib 工具、编译命令与轮次、宏包/字体依赖（.log 的 File List），给出重建步骤 |

四个问题逐项核（这是评分主线，缺一项就补）：
- **编译得通**：指定模板 + 指定发行版下按预期轮次编译通过；报错定位到 文件/行号/根因。
- **改得对**：公式符号与编号、表格数值与列宽、交叉引用与参考文献、版式与模板必填项，既符合原文意图又符合模板要求。
- **交得可用**：交付物是结构清楚、可继续编辑、可维护的 .tex 源码（+ 配套文件），不是 PDF/截图/片段。
- **复现得了**：他人按记录的模板版本、宏包与字体版本、编译命令与轮次，能得到同一份产物。

### S3 编译-诊断-修复循环（预算 300 秒 / ≤24 请求，脚本编译 0 请求）

0. **生成任务分支**：若 task 要求"从材料生成/写出 .tex"而 `/app/work/src/` 里没有 .tex（`run` 报 no_tex），先按材料与任务要求**写出 `/app/work/src/main.tex`**（含 `\documentclass` + 导言区 + 完整正文 + 公式/表格/引用），再进入下面编译循环。**修复/编辑一律在 `/app/work/src/<main>.tex` 上进行**（`run` 已把材料暂存到那里），不动 `/input` 原文件。

1. **编译**：`python3 <skill>/scripts/latex_skill.py compile --work /app/work`。脚本自动选引擎（含 CJK/`fontspec`/`xeCJK` 字符 → `xelatex`，否则 `pdflatex`）、多轮（engine → bibtex/biber → engine → engine）、单轮超时 60 秒、总墙钟 ≤180 秒。退出码/报错写 `work/compile_*.json` 与 `output/compile_log.txt`。**若脚本报 `engine_missing`（PATH 上无 xelatex/pdflatex）**：改用手头可用的 `latex-compiler` 工具或编译命令把 .tex 编译一次，把完整 stdout/stderr 存到 `/app/work/compile.log`，再 `python3 <skill>/scripts/latex_skill.py diagnose --log /app/work/compile.log` 解析报错；仍无任何编译能力才按"异常处理"降级。
2. **诊断**：读 `diagnosis.json`（脚本已把 .log 解析为 `file:line:cause:category` 清单 + undefined 引用/引用编号计数 + overfull/underfull 计数）。**按错误类别查下表修复策略，不要凭感觉乱改**。
3. **修复**：只改 `/app/work/src/<main>.tex` 里诊断清单的条目，一次改一批同类错误；改完立即重跑 `compile`。循环直到"0 个 error 级错误 + undefined_refs=0 + undefined_citations=0"（overfull 尽力收敛，残留写入 `degradations`）。
4. 循环 3 轮仍不收敛 → 把剩余错误、已尝试的修复、卡点写进 `human_confirm`，`status=partial`，继续交付已完成的正确部分。

### S4 验证 + 留痕（110 秒 / ≤9 请求）

1. 把定性信息写 `/app/work/agent_meta.json`（结构见"输出契约"）：`changes[]`（每条修改：file/line/before/after/category/reason）、`facts_and_sources[]`（数字/引用/图表/关键论断的来源与是否改动）、`evidence[]`、`gaps/conflicts/human_confirm/assumptions/uncertainty`。
2. 收口：

```
python3 <skill>/scripts/latex_skill.py finalize \
  --work /app/work --output /app/output --case /input/case.json
```

脚本重编一次确认可编译、校验 result.json 契约字段齐全、把 `.tex/.pdf/.log/diff.md/checklist.md/result.json` 落到 `/app/output`。缺引擎时按"异常处理"降级。若引擎可用且任务涉及版式/表格/公式，可再用 pdf-render-tool 把 PDF 关键页渲染为 PNG 存到 `/app/output` 供人工核对版式（可选，不阻塞收口）。

### S5 交付前自查（60 秒 / ≤6 请求）

- 编译：`result.json.compile.success==true`？`errors[]` 空？`undefined_refs==0 && undefined_citations==0`？
- 契约：`case_id` 正确？`output_contract` 每个字段都有值（无则 `null`）且顶层同名字段值一致？
- 落盘：`.tex`、`compile_log.txt`、`result.json` 都在 `/app/output/` 且可打开？PDF 存在（有引擎时）？
- 溯源：每个数字/引用/图表改动的 `changes[]` 都有 before/after/原因？

## 编译管线（写死，脚本自动执行）

- **引擎选择**：主 .tex 出现 CJK 字符（中文/日文/韩文等，脚本用 `[\u2e80-\u9fff...]` 判定）或 `\usepackage{fontspec}`/`\usepackage{xeCJK}`/`\usepackage{ctex}` → `xelatex`（缺失再试 `lualatex`）；否则 `pdflatex`。
- **bib 工具**：导言区出现 `biblatex` → `biber`；否则有 `\bibliography`/`.bib` → `bibtex`。
- **轮次**：engine → bib → engine → engine（最多 3 轮 engine + 1 轮 bib，解决交叉引用收敛）。
- **指定引擎**：若 task.md 明确指定发行版/引擎（如"必须 pdflatex"），编译时加 `--engine pdflatex`（可选 `--bib-tool bibtex`）覆盖自动选择，`latex_profile.compile_command` 会记录实际命令。
- **编译选项**：`<engine> -interaction=nonstopmode -file-line-error -synctex=1 -recorder <main.tex>`（**不加** `-halt-on-error`）。
- **判据**：error 级错误命中 0；`grep -E "Undefined control sequence|Missing .* inserted|LaTeX Error|Emergency stop"` 命中 0；`Reference ... undefined`、`Citation ... undefined` 命中 0。
- **依赖清单**：解析 .log 末尾 `*File List*` 段，产出 `dependency_manifest`（加载的 .cls/.sty/字体文件及其路径），支撑复现。

## 错误分类 → 修复策略（封闭映射，修复时照此查）

| 类别 | 典型报错 | 修复策略 |
|-|-|-|
| undefined_control_sequence | `! Undefined control sequence` | 检查宏名拼写；补 `\usepackage{...}`；或补 `\newcommand` 定义 |
| math_mode | `! Missing $ inserted` / `! Missing \right` | 公式补 `$...$`/`\[...\]`；`\left`/`\right` 配对；上下标加 `{}`（`a_{bc}` 非 `a_bc`） |
| file_not_found | `! LaTeX Error: File 'x' not found` | `\include`/`\input`/`\usepackage`/`\bibliography` 路径/大小写/扩展名；确认文件在 `/input` 或 work/src |
| class_missing | `File 'xxx.cls' not found` | 确认模板 .cls 是否随材料提供；缺失则登记，不擅自换类 |
| package_missing | `File 'xxx.sty' not found` | 换等价可用宏包；或登记缺失交人工 |
| font_missing | `! Font ... not found` / fontspec 报错 | 用 font-discovery 查可用字体；CJK 换 `FandolSong`/`Noto CJK` 等常见可用字体；无字体则降级 |
| undefined_reference | `LaTeX Warning: Reference 'X' undefined` | 补 `\label`；`\ref`/`\label` 名对齐；多遍编译收敛 |
| undefined_citation | `Citation 'X' undefined` | `.bib` 补条目或对齐 `\cite` 键；跑 bibtex/biber；多遍编译 |
| environment_mismatch | `\begin{X} ended by \end{Y}` | 修环境嵌套/配对 |
| argument_brace | `Runaway argument` / `Missing \endcsname` | 补/删花括号、`[]` 配对 |
| capacity | `TeX capacity exceeded` | 简化递归/嵌套/超大循环 |
| overfull | `Overfull \hbox (... too wide)` | 调整列宽/断行/`p{}` 列；勿靠 `\resizebox` 掩盖 |
| misplaced_alignment | `Misplaced alignment tab character &` | 表格外误用 `&`；表格内补 `\begin{tabular}` |
| emergency_stop | `! Emergency stop` | 找它前面第一条 `!` 的根因 |

改公式/表格/引用/版式的**额外规范**：公式多行用 `align`/`aligned`/`split`（编号用 `\label`+`\eqref`，`\nonumber` 去掉不想要的编号）；单位用 `\mathrm{m/s}` 或 siunitx，变量保持斜体；表格数字列右对齐、文本列左对齐、表头加粗或 `\toprule`；`\cite` 用 `natbib` 的 `\citep`/`\citet` 或 biblatex 风格对齐目标期刊；`hyperref` 放最后加载。

## 输入契约（发现而非假设）

- `case.json` 逐字读；`output_contract` **原样回填全部键**（不改名、不删键、缺值 `null`/`[]`），并同时在 `output_contract` 对象里回填一份，顶层再平铺一份同名字段（值一致，防评委取字段猜嵌套）。
- 材料可能以 `materials/`、`files/`、根目录 `.tex/.bib/.cls/.sty/.pdf` 等形态给，脚本自动扫描；**不假设固定文件名**。
- 文本按 `utf-8-sig`→`utf-8`→`gb18030` 容错读取；坏 JSON/坏编码记录到 `errors`/`degradations`，继续处理其余材料。
- 位置引用用 `文件名#L行`（tex）或 `文件名#p页/¶段`（PDF）；tex 用 `section/line`。
- 数字/单位/引用键/图表编号保留原文精度与写法；未报告写 `null`+`not_reported`，禁止填 0 或编造。

## 输出契约（result.json）

顶层字段（`output_contract` 字段另原样平铺一层）：

```json
{
  "case_id": "…",
  "status": "ok|partial|degraded|insufficient_evidence|failed",
  "task_type": "compile_fix|formula|table|citation|template|reproducible",
  "output_contract": { "…": "case.json 每个契约字段原样回填，与顶层同名字段值一致" },
  "latex_profile": { "engine": "xelatex", "engine_version": "…", "bib_tool": "bibtex", "has_cjk": true, "main_tex": "main.tex", "rounds": [ "xelatex","bibtex","xelatex","xelatex" ], "compile_command": "xelatex -interaction=nonstopmode -file-line-error main.tex" },
  "compile": { "success": true, "exit_code": 0, "pages": 8, "errors": [], "warnings": [], "undefined_refs": 0, "undefined_citations": 0, "overfull_count": 2, "underfull_count": 1, "log_path": "compile_log.txt", "pdf_path": "main.pdf" },
  "artifacts": { "tex_path": "main.tex", "pdf_path": "main.pdf", "log_path": "compile_log.txt", "diff_path": "revision_diff.md", "checklist_path": "checklist.md", "dependency_manifest_path": "dependencies.json" },
  "baseline_metrics": { "compile_success": false, "error_count": 2, "undefined_refs": 1, "undefined_citations": 1, "overfull": 0 },
  "gain": { "compile_success": { "before": false, "after": true, "improved": true }, "error_count": { "before": 2, "after": 0, "reduced_by": 2 }, "undefined_refs": { "before": 1, "after": 0, "reduced_by": 1 }, "undefined_citations": { "before": 1, "after": 0, "reduced_by": 1 } },
  "changes": [ { "file": "main.tex", "line": 42, "before": "\\citep{ref}", "after": "\\citep{ref2020}", "category": "undefined_citation", "reason": "对齐 .bib 键" } ],
  "facts_and_sources": [ { "kind": "数字|引用|公式|图表|论断", "value": "…", "source": "材料定位", "status": "verified|modified|conflict" } ],
  "evidence": [ { "claim": "…", "source_id": "…", "locator": "main.tex#L42", "quote": "…" } ],
  "gaps": [], "conflicts": [], "human_confirm": [], "assumptions": [], "uncertainty": [], "pending_human": [], "degradations": [], "errors": [],
  "run_info": { "duration_s": 0, "requests": 0, "version": "1.0.0" }
}
```

## agent_meta.json 模板（S4 写到 /app/work/agent_meta.json，`finalize` 合并）

至少写 `changes[]`（每条修改），其余字段可省（脚本按空数组兜底）。字段说明见 `references/result-schema.md`：

```json
{
  "task_type": "compile_fix",
  "contract_values": { "main_tex": "main.tex", "pdf": "main.pdf" },
  "changes": [
    { "file": "main.tex", "line": 42, "before": "\\citep{ref}", "after": "\\citep{ref2020}", "category": "undefined_citation", "reason": "对齐 refs.bib 真实键" },
    { "file": "main.tex", "line": 60, "before": "\\resizebox{\\textwidth}{!}{...}", "after": "\\begin{tabularx}{\\textwidth}{...}", "category": "overfull", "reason": "宽表改 tabularx 列宽，不用缩放掩盖溢出" }
  ],
  "facts_and_sources": [
    { "kind": "数字", "value": "82.4%", "source": "materials/paper.pdf#p5", "status": "verified" }
  ],
  "evidence": [],
  "gaps": [], "conflicts": [], "human_confirm": [], "assumptions": [], "uncertainty": [],
  "pending_human": [], "degradations": [], "errors": []
}
```

## status 枚举（取最严重者）

`failed`（无任何可用产物/编译彻底失败且无法降级）> `insufficient_evidence`（无 .tex 材料/关键事实无来源）> `partial`（有 .tex 但仍有未修复错误或字段缺口）> `degraded`（主产物完整可编译、但有功能降级如缺引擎已降级 md、缺字体）> `ok`。所有异常退出码 0、显式记录、绝不编造。

## 异常处理

| 症状 | 动作 |
|-|-|
| 无 .tex 材料 | 输出 `insufficient_evidence` + gaps，不造 .tex |
| 缺编译引擎 | 输出 .tex 源 + `compile_log.txt` 写结构化未编译记录 `{engine_required, engine_found:false, executed:false, exit_code:null, reason:"engine_missing"}`，`status=degraded`；若有 `latex-compiler` 工具则改用该工具编译并把日志落盘 |
| 缺宏包/缺字体/模板 .cls 缺失 | 分别登记；能换等价宏包/字体则换并记 `changes`，不能则 `human_confirm` + `degradations` |
| 报错级联（一个根因引发多条） | 修根因（通常是最早那条 `!`），重编后其余自动消失；`changes` 只记根因修复 |
| 权限不足/写盘失败 | 降级到最小合法产物，`status=partial`，记 `errors` |
| 材料互相矛盾 | 并列双方证据，条目标 `source_conflict`，不静默取舍 |
| 预算将尽（<8 请求或 <120 秒） | 立即 `finalize` 已完成部分，`status=partial` |

## 最小调用示例（示意，非正式案例）

输入：`case.json` 要求"修复 example.tex 使其编译通过"；材料含 `example.tex`（一行 `\ref{eq:loss}` 但无 `\label`，且引用键 `\cite{smith}` 不在 bib）与 `refs.bib`。Agent 执行：`run` → 诊断出 `undefined_reference`+`undefined_citation` → 补 `\label{eq:loss}`、把 `\cite{smith}` 改为 bib 中真实键 `\cite{smith2023}` → `compile` 循环直到 0 错误 → 写 `agent_meta.json`（2 条 changes）→ `finalize`。示意输出（已标注示例，非正式案例结果）：

```json
{ "case_id": "demo", "status": "ok", "compile": { "success": true, "undefined_refs": 0, "undefined_citations": 0, "pages": 1 },
  "changes": [
    { "file": "example.tex", "line": 12, "before": "\\ref{eq:loss}", "after": "\\label{eq:loss}\\n\\ref{eq:loss}", "category": "undefined_reference", "reason": "补 label 使交叉引用可解析" },
    { "file": "example.tex", "line": 5, "before": "\\cite{smith}", "after": "\\cite{smith2023}", "category": "undefined_citation", "reason": "对齐 refs.bib 中真实键" }
  ] }
```

## 配套资源（与本 SKILL.md 同目录，用相对路径读）

`scripts/latex_skill.py`（确定性：扫描/编译/日志解析/校验/渲染/自检）、`references/error-playbook.md`（错误分类与修复详表）、`references/result-schema.md`（result.json 字段与交付清单详解）、`examples/example.md`（示意调用与输出，已标注示例）、`README.md`（使用与方法说明、依赖、限制）、`GITHUB_URL.txt`（作品公开链接）。

```

## scripts/latex_skill.py（运行脚本，仅 Python3 标准库）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""latex_skill.py — deterministic LaTeX compile / diagnose / finalize helper.

Stdlib only. The Agent does the judgment (reading materials, deciding fixes,
editing the .tex, writing agent_meta.json); this script does the deterministic
parts: input scanning, staging, engine selection, multi-pass compilation with
`-interaction=nonstopmode -file-line-error`, .log parsing into a structured
`file:line:cause:category` list, result.json contract validation, deliverable
rendering and self-testing.

Commands:
  run       --input DIR --output DIR --work DIR   scan + stage + compile + diagnose + partial result
  compile   --work DIR [--tex PATH]               (re)compile the staged .tex and diagnose
  finalize  --work DIR --output DIR --case PATH   recompile, validate, merge agent_meta.json, write final artifacts
  diagnose  --log PATH                            parse a standalone .log into structured errors
  validate  --result PATH --case PATH             check result.json contract fields + artifacts
  selftest  --work DIR                            six-case self-test + determinism
"""

import argparse
import json
import os
import re
import shutil
import subprocess
import sys
import time

VERSION = "1.0.0"
MAX_FILE_BYTES = 2 * 1024 * 1024  # skip oversized inputs, record truncation
ENGINE_TIMEOUT = 60
COMPILE_WALLCLOCK = 180
CJK_RE = re.compile(r"[\u2e80-\u9fff\u3400-\u4dbf\uf900-\ufaff\u3040-\u30ff\uac00-\ud7af]")
FONTSPEC_RE = re.compile(r"\\usepackage\s*(\[[^\]]*\])?\s*\{\s*(fontspec|xeCJK|ctex|luatexja)\s*\}")


# --------------------------------------------------------------------------- #
# Robust JSON / text I/O
# --------------------------------------------------------------------------- #
def read_text(path):
    for enc in ("utf-8-sig", "utf-8", "gb18030", "latin-1"):
        try:
            with open(path, "r", encoding=enc) as f:
                return f.read()
        except (UnicodeDecodeError, UnicodeError):
            continue
    with open(path, "r", encoding="utf-8", errors="replace") as f:
        return f.read()


def read_json(path):
    txt = read_text(path)
    # tolerate trailing commas / BOM
    txt = txt.lstrip("\ufeff").strip()
    return json.loads(txt)


def write_json(path, obj):
    with open(path, "w", encoding="utf-8") as f:
        json.dump(obj, f, ensure_ascii=False, indent=2)


def safe_read_json(path, default=None):
    try:
        return read_json(path)
    except Exception:
        return default


# --------------------------------------------------------------------------- #
# Input discovery & staging
# --------------------------------------------------------------------------- #
def discover(input_dir):
    """Walk input_dir, return inventory dict."""
    files = []
    for root, dirs, names in os.walk(input_dir):
        dirs[:] = [d for d in dirs if not d.startswith(".")]
        for n in names:
            p = os.path.join(root, n)
            try:
                size = os.path.getsize(p)
            except OSError:
                size = 0
            rel = os.path.relpath(p, input_dir).replace("\\", "/")
            ext = os.path.splitext(n)[1].lower()
            files.append({
                "path": p, "rel": rel, "name": n, "ext": ext, "size": size,
                "oversize": size > MAX_FILE_BYTES,
                "kind": classify_kind(n, ext),
            })
    return {
        "input_dir": input_dir,
        "files": files,
        "case_json": [f["rel"] for f in files if f["name"] in ("case.json",) or f["name"].endswith("case.json")],
        "task_md": [f["rel"] for f in files if f["name"].lower() in ("task.md",) or f["name"].lower().endswith("task.md")],
        "tex": [f["rel"] for f in files if f["ext"] == ".tex"],
        "bib": [f["rel"] for f in files if f["ext"] == ".bib"],
        "cls": [f["rel"] for f in files if f["ext"] == ".cls"],
        "sty": [f["rel"] for f in files if f["ext"] == ".sty"],
        "bst": [f["rel"] for f in files if f["ext"] == ".bst"],
        "pdf": [f["rel"] for f in files if f["ext"] == ".pdf"],
    }


def classify_kind(name, ext):
    if name == "case.json":
        return "case"
    if name.lower() in ("task.md", "readme.md"):
        return "doc"
    if ext in (".tex", ".bib", ".cls", ".sty", ".bst", ".bbl", ".aux", ".log"):
        return "latex"
    if ext == ".pdf":
        return "pdf"
    if ext in (".png", ".jpg", ".jpeg", ".pdf", ".eps", ".svg"):
        return "figure"
    return "other"


def stage(input_dir, work_dir):
    """Copy material files into work_dir/src preserving relative paths."""
    src = os.path.join(work_dir, "src")
    os.makedirs(src, exist_ok=True)
    inv = discover(input_dir)
    staged = []
    for f in inv["files"]:
        if f["oversize"]:
            continue
        dst = os.path.join(src, f["rel"])
        os.makedirs(os.path.dirname(dst), exist_ok=True)
        try:
            shutil.copy2(f["path"], dst)
            staged.append(f["rel"])
        except OSError:
            continue
    inv["staged"] = staged
    write_json(os.path.join(work_dir, "inventory.json"), inv)
    return inv


def find_main_tex(work_dir):
    """Return the relative path of the main .tex (contains \\documentclass)."""
    src = os.path.join(work_dir, "src")
    candidates = []
    for root, dirs, names in os.walk(src):
        for n in names:
            if n.lower().endswith(".tex"):
                p = os.path.join(root, n)
                try:
                    txt = read_text(p)
                except OSError:
                    continue
                if "\\documentclass" in txt:
                    rel = os.path.relpath(p, src).replace("\\", "/")
                    depth = rel.count("/")
                    candidates.append((depth, rel, p))
    if not candidates:
        # fallback: any .tex
        for root, dirs, names in os.walk(src):
            for n in names:
                if n.lower().endswith(".tex"):
                    p = os.path.join(root, n)
                    rel = os.path.relpath(p, src).replace("\\", "/")
                    candidates.append((rel.count("/"), rel, p))
    if not candidates:
        return None, None
    candidates.sort(key=lambda t: (t[0], t[1]))
    _, rel, p = candidates[0]
    return rel, p


# --------------------------------------------------------------------------- #
# Engine selection & compilation
# --------------------------------------------------------------------------- #
def detect_cjk(text):
    return bool(CJK_RE.search(text))


def choose_engine(tex_text):
    if FONTSPEC_RE.search(tex_text) or detect_cjk(tex_text):
        return "xelatex"
    return "pdflatex"


def choose_bib_tool(tex_text, bib_files):
    if "\\usepackage" in tex_text and "biblatex" in tex_text:
        return "biber"
    if bib_files or "\\bibliography" in tex_text or "\\bibliographystyle" in tex_text:
        return "bibtex"
    return None


def which(cmd):
    return shutil.which(cmd)


def run_engine(engine, main_tex_abs, cwd, timeout=ENGINE_TIMEOUT):
    """Run one engine pass. Return (exit_code, stdout, stderr)."""
    if which(engine) is None:
        return None, "", "engine not found: %s" % engine
    cmd = [engine, "-interaction=nonstopmode", "-file-line-error", "-synctex=1",
           "-recorder", os.path.basename(main_tex_abs)]
    try:
        proc = subprocess.run(
            cmd, cwd=cwd, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
            timeout=timeout, text=True, errors="replace")
        return proc.returncode, proc.stdout or "", proc.stderr or ""
    except subprocess.TimeoutExpired:
        return 124, "", "timed out after %ds" % timeout
    except OSError as e:
        return None, "", "failed to run %s: %s" % (engine, e)


def compile_project(work_dir, tex_rel, engine=None, bib_tool=None):
    """Multi-pass compile of a staged .tex. Return compile result dict."""
    tex_abs = os.path.join(work_dir, "src", tex_rel)
    cwd = os.path.dirname(tex_abs)
    tex_name = os.path.basename(tex_abs)
    tex_text = read_text(tex_abs)
    if engine is None:
        engine = choose_engine(tex_text)
    if engine is None or which(engine) is None:
        # try fallback engines
        for cand in ("xelatex", "pdflatex", "lualatex", "latexmk"):
            if which(cand):
                engine = cand
                break
    bib_files = [n for n in os.listdir(cwd) if n.lower().endswith(".bib")]
    if bib_tool is None:
        bib_tool = choose_bib_tool(tex_text, bib_files)
    if bib_tool and which(bib_tool) is None:
        bib_tool = "bibtex" if which("bibtex") else None

    if engine is None or which(engine) is None:
        return {
            "success": False, "executed": False, "engine": engine,
            "engine_found": False, "exit_code": None, "log_path": None,
            "errors": [], "warnings": [], "undefined_refs": 0,
            "undefined_citations": 0, "overfull": 0, "underfull": 0,
            "pages": None, "fatal": False, "dependencies": [],
            "reason": "engine_missing",
        }

    rounds = []
    log_text = ""
    exit_code = None
    start = time.time()
    # pass 1
    rc, out, err = run_engine(engine, tex_abs, cwd)
    rounds.append(engine)
    if rc is None:
        return compile_missing_result(engine, "engine_not_runnable")
    log_path = os.path.join(cwd, tex_name[:-4] + ".log")
    if os.path.exists(log_path):
        log_text = read_text(log_path)
    exit_code = rc
    # bib pass
    if bib_tool and time.time() - start < COMPILE_WALLCLOCK:
        aux = os.path.join(cwd, tex_name[:-4] + ".aux")
        if os.path.exists(aux):
            try:
                subprocess.run([bib_tool, tex_name[:-4]], cwd=cwd,
                               stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                               timeout=ENGINE_TIMEOUT)
            except Exception:
                pass
            rounds.append(bib_tool)
    # passes 2..3
    for _ in range(2):
        if time.time() - start >= COMPILE_WALLCLOCK:
            break
        rc2, out2, err2 = run_engine(engine, tex_abs, cwd)
        if rc2 is not None:
            exit_code = rc2
        rounds.append(engine)
        if os.path.exists(log_path):
            log_text = read_text(log_path)

    parsed = parse_log(log_text or (out or "") + "\n" + (err or ""))
    parsed["success"] = parsed.get("success", False) and (rc not in (None,))
    return {
        "success": parsed.get("success", False),
        "executed": True, "engine": engine, "engine_found": True,
        "bib_tool": bib_tool, "exit_code": exit_code,
        "rounds": rounds, "log_path": os.path.relpath(log_path, os.path.join(work_dir, "src")) if os.path.exists(log_path) else None,
        "compile_command": "%s -interaction=nonstopmode -file-line-error %s" % (engine, tex_name),
        **parsed,
    }


def compile_missing_result(engine, reason):
    return {
        "success": False, "executed": False, "engine": engine,
        "engine_found": False, "exit_code": None, "log_path": None,
        "errors": [], "warnings": [], "undefined_refs": 0,
        "undefined_citations": 0, "overfull": 0, "underfull": 0,
        "pages": None, "fatal": False, "dependencies": [], "reason": reason,
    }


# --------------------------------------------------------------------------- #
# .log parsing
# --------------------------------------------------------------------------- #
def classify(msg):
    m = msg.lower()
    if "undefined control sequence" in m:
        return "undefined_control_sequence"
    if ("missing $" in m or "missing \\right" in m or "missing \\left" in m
            or "display math" in m or "double subscript" in m or "double superscript" in m):
        return "math_mode"
    if "file '" in m and "not found" in m:
        if ".cls" in m:
            return "class_missing"
        if ".sty" in m:
            return "package_missing"
        if ".bib" in m:
            return "file_not_found"
        return "file_not_found"
    if "font" in m and ("not found" in m or "specified" in m or "no font" in m):
        return "font_missing"
    if "reference" in m and "undefined" in m:
        return "undefined_reference"
    if "citation" in m and "undefined" in m:
        return "undefined_citation"
    if "ended by" in m:
        return "environment_mismatch"
    if "runaway argument" in m or "missing \\endcsname" in m or "missing }" in m or "extra }" in m or "forgotten }" in m:
        return "argument_brace"
    if "capacity exceeded" in m:
        return "capacity"
    if "overfull" in m or "too wide" in m:
        return "overfull"
    if "misplaced alignment" in m or "alignment tab" in m:
        return "misplaced_alignment"
    if "emergency stop" in m:
        return "emergency_stop"
    if "no pages of output" in m:
        return "fatal"
    if "missing \\begin" in m or "missing \\end" in m:
        return "argument_brace"
    if "latex error" in m:
        return "latex_error"
    if "package" in m and "error" in m:
        return "package_error"
    if "unable to load" in m or "cannot find" in m:
        return "file_not_found"
    return "unknown"


def parse_log(log_text):
    """Parse LaTeX .log text into structured errors/warnings/counts/deps."""
    errors, warnings = [], []
    und_refs = und_cites = overfull = underfull = 0
    pages = None
    success = False
    fatal = False
    deps = []
    in_filelist = False
    located = re.compile(r"^\(?\s*(?P<file>(?:\./|\.\\|[A-Za-z]:)?[^\s:()]+):(?P<line>\d+):\s*(?P<msg>.*)$")
    bang = re.compile(r"^!\s*(?P<msg>.*)$")
    ctx_line = re.compile(r"^l\.(?P<line>\d+)\s")

    pending_line = None
    lines = log_text.splitlines()
    for i, raw in enumerate(lines):
        line = raw.rstrip("\n")
        # File List section
        if line.strip() == "*File List*":
            in_filelist = True
            continue
        if in_filelist:
            if line.strip().startswith("*****") or line.strip() == "":
                in_filelist = False
                continue
            m = re.match(r"^\s*(\S+)", line)
            if m:
                deps.append(m.group(1))
            continue
        # located messages (file:line: msg), e.g. "./main.tex:5: Undefined control sequence."
        m = located.match(line.strip())
        fname = m.group("file") if m else ""
        looks_like_file = ("tex" in fname or ":" in fname or "/" in fname or "." in fname) and not fname.replace(":", "").replace("/", "").replace(".", "").replace("\\", "").isdigit()
        if m and looks_like_file:
            f = fname.lstrip("./").replace("\\", "/")
            ln = int(m.group("line"))
            msg = m.group("msg")
            cat = classify(msg)
            if cat in ("undefined_reference", "undefined_citation"):
                if cat == "undefined_reference":
                    und_refs += 1
                else:
                    und_cites += 1
                warnings.append({"file": f, "line": ln, "message": msg, "category": cat})
            elif cat == "overfull":
                overfull += 1
                warnings.append({"file": f, "line": ln, "message": msg, "category": cat})
            elif msg.startswith("LaTeX Warning"):
                warnings.append({"file": f, "line": ln, "message": msg, "category": cat})
            else:
                errors.append({"file": f, "line": ln, "message": msg, "category": cat})
            continue
        # bang errors (no -file-line-error style)
        m = bang.match(line.strip())
        if m:
            msg = m.group("msg")
            cat = classify(msg)
            pending_line = None
            # look ahead for l.NN
            for j in range(i + 1, min(i + 4, len(lines))):
                cm = ctx_line.match(lines[j].lstrip())
                if cm:
                    pending_line = int(cm.group("line"))
                    break
            errors.append({"file": None, "line": pending_line, "message": msg, "category": cat})
            if "emergency stop" in msg.lower():
                fatal = True
            continue
        # global warnings not carrying file:line
        low = line
        if re.search(r"LaTeX Warning: (There were )?undefined references", low):
            continue  # summary line; counts come from per-entry lines
        if re.search(r"Reference .* undefined", low):
            und_refs += 1
            warnings.append({"file": None, "line": None, "message": line.strip(), "category": "undefined_reference"})
            continue
        if re.search(r"Citation .* undefined", low):
            und_cites += 1
            warnings.append({"file": None, "line": None, "message": line.strip(), "category": "undefined_citation"})
            continue
        if "Overfull \\hbox" in low or "Overfull \\vbox" in low:
            overfull += 1
            warnings.append({"file": None, "line": None, "message": line.strip(), "category": "overfull"})
            continue
        if "Underfull \\hbox" in low or "Underfull \\vbox" in low:
            underfull += 1
            continue
        m = re.search(r"Output written on .*\((\d+) pages?", low)
        if m:
            pages = int(m.group(1))
            success = True
            continue
        if "Emergency stop" in low or "No pages of output" in low:
            fatal = True
            continue
    if "Fatal error" in log_text or fatal:
        fatal = True
    pdf_produced = pages is not None
    success = pdf_produced and (len(errors) == 0) and (und_refs == 0) and (und_cites == 0) and (not fatal)
    return {
        "errors": errors, "warnings": warnings,
        "undefined_refs": und_refs, "undefined_citations": und_cites,
        "overfull": overfull, "underfull": underfull,
        "pages": pages, "pdf_produced": pdf_produced, "success": success, "fatal": fatal,
        "dependencies": deps,
    }


# --------------------------------------------------------------------------- #
# Status & contract
# --------------------------------------------------------------------------- #
def compute_status(compile_res, has_tex, has_contract, gaps_count, errors_count):
    if not has_tex:
        return "insufficient_evidence"
    if compile_res.get("reason") == "engine_missing" or not compile_res.get("engine_found"):
        return "degraded"
    if compile_res.get("success") and not compile_res.get("errors") and compile_res.get("undefined_refs", 0) == 0 and compile_res.get("undefined_citations", 0) == 0:
        if gaps_count or not has_contract:
            return "partial"
        return "ok"
    return "partial"


def extract_contract(case_path):
    case = safe_read_json(case_path, {})
    if not isinstance(case, dict):
        return None, {}
    cid = case.get("case_id") or case.get("caseId") or case.get("id")
    contract = case.get("output_contract") or case.get("outputContract") or case.get("result_schema") or case.get("output")
    if not isinstance(contract, dict):
        contract = {}
    return cid, contract


def auto_contract_values(contract, tex_name, pdf_name, has_changes):
    """Best-effort fill of common contract field names from actual artifacts."""
    vals = {}
    if not isinstance(contract, dict):
        return vals
    tex_keys = {"main_tex", "tex", "tex_file", "tex_path", "source", "latex", "manuscript", "main"}
    pdf_keys = {"pdf", "pdf_path", "compiled_pdf", "output_pdf"}
    log_keys = {"log", "compile_log", "log_path", "logfile"}
    diff_keys = {"diff", "revision_diff", "diff_path"}
    for k in contract:
        kl = k.lower().strip()
        if kl in tex_keys:
            vals[k] = tex_name
        elif kl in pdf_keys:
            vals[k] = pdf_name
        elif kl in log_keys:
            vals[k] = "compile_log.txt"
        elif kl in diff_keys:
            vals[k] = "revision_diff.md" if has_changes else None
    return vals


def fill_contract(obj, contract):
    """Top-level spread of contract fields (null default) + nested copy."""
    if not isinstance(contract, dict):
        contract = {}
    for k in contract:
        if k not in obj:
            obj[k] = None
    obj["output_contract"] = dict(contract)
    return obj


def validate_result(result_path, case_path):
    result = safe_read_json(result_path, None)
    if not isinstance(result, dict):
        return {"ok": False, "reason": "result.json missing or invalid", "missing_contract": [], "missing_artifacts": []}
    cid, contract = extract_contract(case_path)
    missing_contract = [k for k in (contract or {}) if k not in result or result.get(k) is None]
    artifacts = result.get("artifacts", {})
    missing_artifacts = []
    for key in ("tex_path", "log_path"):
        v = artifacts.get(key)
        if not v:
            missing_artifacts.append(key)
    ok = (result.get("case_id") == cid) and (not missing_contract) and (not missing_artifacts)
    return {"ok": ok, "reason": None if ok else "contract/artifact gap",
            "missing_contract": missing_contract, "missing_artifacts": missing_artifacts}


# --------------------------------------------------------------------------- #
# Commands
# --------------------------------------------------------------------------- #
def cmd_run(args):
    os.makedirs(args.work, exist_ok=True)
    os.makedirs(args.output, exist_ok=True)
    inv = stage(args.input, args.work)
    case_path = os.path.join(args.input, "case.json")
    for f in inv["files"]:
        if f["name"] == "case.json":
            case_path = f["path"]
            break
    cid, contract = extract_contract(case_path)
    tex_rel, tex_abs = find_main_tex(args.work)
    compile_res = None
    if tex_rel:
        compile_res = compile_project(args.work, tex_rel)
        write_json(os.path.join(args.work, "compile_before.json"), compile_res)
        write_json(os.path.join(args.work, "diagnosis.json"), compile_res)
        # write compile log
        if compile_res.get("executed"):
            log_src = os.path.join(args.work, "src", compile_res.get("log_path") or "")
            log_out = os.path.join(args.output, "compile_log.txt")
            if os.path.exists(log_src):
                shutil.copy2(log_src, log_out)
            else:
                with open(log_out, "w", encoding="utf-8") as f:
                    f.write("# compile log unavailable\n")
        else:
            with open(os.path.join(args.output, "compile_log.txt"), "w", encoding="utf-8") as f:
                f.write(json.dumps({
                    "engine_required": compile_res.get("engine"),
                    "engine_found": False, "executed": False, "exit_code": None,
                    "reason": compile_res.get("reason", "engine_missing"),
                }, ensure_ascii=False, indent=2))
    else:
        compile_res = {"success": False, "executed": False, "engine_found": False,
                       "errors": [], "undefined_refs": 0, "undefined_citations": 0, "reason": "no_tex"}
        write_json(os.path.join(args.work, "diagnosis.json"), compile_res)

    state = {
        "case_id": cid, "contract": contract, "main_tex": tex_rel,
        "input_dir": args.input, "output_dir": args.output, "work_dir": args.work,
    }
    write_json(os.path.join(args.work, "state.json"), state)

    status = compute_status(compile_res, bool(tex_rel), bool(contract), 0, len(compile_res.get("errors", [])))
    result = {
        "case_id": cid, "status": status, "task_type": None,
        "latex_profile": {"engine": compile_res.get("engine"), "engine_version": None,
                          "bib_tool": compile_res.get("bib_tool"), "has_cjk": None,
                          "main_tex": tex_rel, "rounds": compile_res.get("rounds", []),
                          "compile_command": compile_res.get("compile_command")},
        "compile": compile_res,
        "artifacts": {"tex_path": tex_rel, "pdf_path": None, "log_path": "compile_log.txt",
                      "diff_path": None, "checklist_path": None, "dependency_manifest_path": None},
        "changes": [], "facts_and_sources": [], "evidence": [],
        "gaps": [], "conflicts": [], "human_confirm": [], "assumptions": [],
        "uncertainty": [], "pending_human": [], "degradations": [], "errors": [],
        "run_info": {"duration_s": 0, "requests": 0, "version": VERSION},
    }
    result = fill_contract(result, contract)
    if not tex_rel:
        result["gaps"].append({"what": "no .tex material found", "status": "insufficient_evidence"})
    write_json(os.path.join(args.output, "result.json"), result)
    write_json(os.path.join(args.work, "result.partial.json"), result)
    return result


def cmd_compile(args):
    state = safe_read_json(os.path.join(args.work, "state.json"), {})
    tex_rel = args.tex or state.get("main_tex") or find_main_tex(args.work)[0]
    if not tex_rel:
        print(json.dumps({"success": False, "reason": "no_tex"}, ensure_ascii=False))
        return
    engine = getattr(args, "engine", None) or state.get("engine")
    bib_tool = getattr(args, "bib_tool", None) or state.get("bib_tool")
    compile_res = compile_project(args.work, tex_rel, engine=engine, bib_tool=bib_tool)
    state["engine"] = compile_res.get("engine")
    state["bib_tool"] = compile_res.get("bib_tool")
    write_json(os.path.join(args.work, "state.json"), state)
    write_json(os.path.join(args.work, "compile.json"), compile_res)
    write_json(os.path.join(args.work, "diagnosis.json"), compile_res)
    out_dir = state.get("output_dir", args.output)
    os.makedirs(out_dir, exist_ok=True)
    if compile_res.get("executed"):
        log_src = os.path.join(args.work, "src", compile_res.get("log_path") or "")
        if os.path.exists(log_src):
            shutil.copy2(log_src, os.path.join(out_dir, "compile_log.txt"))
    else:
        with open(os.path.join(out_dir, "compile_log.txt"), "w", encoding="utf-8") as f:
            f.write(json.dumps({"engine_required": compile_res.get("engine"),
                                "engine_found": False, "executed": False, "exit_code": None,
                                "reason": compile_res.get("reason", "engine_missing")},
                               ensure_ascii=False, indent=2))
    # update partial result if exists
    partial = safe_read_json(os.path.join(args.work, "result.partial.json"), None)
    if isinstance(partial, dict):
        partial["compile"] = compile_res
        partial["status"] = compute_status(compile_res, True, bool(partial.get("output_contract")),
                                           len(partial.get("gaps", [])), len(compile_res.get("errors", [])))
        write_json(os.path.join(out_dir, "result.json"), partial)
    summary = {
        "success": compile_res.get("success"), "engine": compile_res.get("engine"),
        "engine_found": compile_res.get("engine_found"), "exit_code": compile_res.get("exit_code"),
        "error_count": len(compile_res.get("errors", [])),
        "undefined_refs": compile_res.get("undefined_refs"),
        "undefined_citations": compile_res.get("undefined_citations"),
        "overfull": compile_res.get("overfull"), "underfull": compile_res.get("underfull"),
        "pages": compile_res.get("pages"),
        "errors": compile_res.get("errors", []),
        "warnings": compile_res.get("warnings", []),
    }
    print(json.dumps(summary, ensure_ascii=False, indent=2))


def cmd_finalize(args):
    state = safe_read_json(os.path.join(args.work, "state.json"), {})
    cid, contract = extract_contract(args.case)
    tex_rel = state.get("main_tex") or find_main_tex(args.work)[0]
    if not tex_rel:
        write_json(os.path.join(args.output, "result.json"),
                   fill_contract({"case_id": cid, "status": "insufficient_evidence",
                                  "gaps": [{"what": "no .tex material"}], "errors": []}, contract))
        return
    compile_res = compile_project(args.work, tex_rel,
                                  engine=state.get("engine"), bib_tool=state.get("bib_tool"))
    write_json(os.path.join(args.work, "compile.json"), compile_res)
    agent_meta = safe_read_json(os.path.join(args.work, "agent_meta.json"), {})
    if not isinstance(agent_meta, dict):
        agent_meta = {}

    # deliver .tex source
    src_dir = os.path.join(args.work, "src")
    tex_src = os.path.join(src_dir, tex_rel)
    tex_out = os.path.join(args.output, os.path.basename(tex_rel) or "main.tex")
    os.makedirs(args.output, exist_ok=True)
    if os.path.exists(tex_src):
        shutil.copy2(tex_src, tex_out)
    # also copy .bib next to main
    cwd = os.path.dirname(tex_src)
    for n in os.listdir(cwd):
        if n.lower().endswith(".bib"):
            shutil.copy2(os.path.join(cwd, n), os.path.join(args.output, n))

    # PDF + log
    pdf_src = os.path.join(cwd, os.path.basename(tex_rel)[:-4] + ".pdf")
    pdf_out = None
    if os.path.exists(pdf_src):
        shutil.copy2(pdf_src, os.path.join(args.output, os.path.basename(pdf_src)))
        pdf_out = os.path.basename(pdf_src)
    log_out = os.path.join(args.output, "compile_log.txt")
    if compile_res.get("executed"):
        log_src = os.path.join(src_dir, compile_res.get("log_path") or "")
        if os.path.exists(log_src):
            shutil.copy2(log_src, log_out)
        else:
            with open(log_out, "w", encoding="utf-8") as f:
                f.write("# compile log unavailable\n")
    else:
        with open(log_out, "w", encoding="utf-8") as f:
            f.write(json.dumps({"engine_required": compile_res.get("engine"),
                                "engine_found": False, "executed": False, "exit_code": None,
                                "reason": compile_res.get("reason", "engine_missing")},
                               ensure_ascii=False, indent=2))

    # dependencies manifest from File List
    deps_out = None
    if compile_res.get("dependencies"):
        deps_out = "dependencies.json"
        write_json(os.path.join(args.output, deps_out), {
            "files": compile_res.get("dependencies"),
            "engine": compile_res.get("engine"),
            "bib_tool": compile_res.get("bib_tool"),
            "rounds": compile_res.get("rounds", []),
        })

    changes = agent_meta.get("changes", [])
    # revision_diff.md
    if changes:
        lines = ["# 修改差异（revision diff）", "", "| 文件 | 行 | 修改前 | 修改后 | 类别 | 原因 |", "|-|-|-|-|-|-|"]
        for c in changes:
            lines.append("| %s | %s | %s | %s | %s | %s |" % (
                c.get("file", ""), c.get("line", ""),
                (c.get("before", "") or "").replace("|", "\\|").replace("\n", " "),
                (c.get("after", "") or "").replace("|", "\\|").replace("\n", " "),
                c.get("category", ""), c.get("reason", "")))
        with open(os.path.join(args.output, "revision_diff.md"), "w", encoding="utf-8") as f:
            f.write("\n".join(lines))
    # checklist.md
    checklist = build_checklist(compile_res, changes)
    with open(os.path.join(args.output, "checklist.md"), "w", encoding="utf-8") as f:
        f.write(checklist)

    status = compute_status(compile_res, True, bool(contract),
                            len(agent_meta.get("gaps", [])), len(compile_res.get("errors", [])))
    before = safe_read_json(os.path.join(args.work, "compile_before.json"), None)
    gain = compute_gain(before, compile_res)
    result = {
        "case_id": cid, "status": status,
        "task_type": agent_meta.get("task_type"),
        "latex_profile": {"engine": compile_res.get("engine"),
                          "engine_version": engine_version(compile_res.get("engine")),
                          "bib_tool": compile_res.get("bib_tool"), "has_cjk": bool(compile_res.get("engine") == "xelatex"),
                          "main_tex": os.path.basename(tex_rel), "rounds": compile_res.get("rounds", []),
                          "compile_command": compile_res.get("compile_command")},
        "compile": compile_res,
        "artifacts": {"tex_path": os.path.basename(tex_out), "pdf_path": pdf_out,
                      "log_path": "compile_log.txt", "diff_path": "revision_diff.md" if changes else None,
                      "checklist_path": "checklist.md", "dependency_manifest_path": deps_out},
        "changes": changes,
        "baseline_metrics": summary_of(before),
        "gain": gain,
        "facts_and_sources": agent_meta.get("facts_and_sources", []),
        "evidence": agent_meta.get("evidence", []),
        "gaps": agent_meta.get("gaps", []), "conflicts": agent_meta.get("conflicts", []),
        "human_confirm": agent_meta.get("human_confirm", []),
        "assumptions": agent_meta.get("assumptions", []),
        "uncertainty": agent_meta.get("uncertainty", []),
        "pending_human": agent_meta.get("pending_human", []),
        "degradations": agent_meta.get("degradations", []),
        "errors": agent_meta.get("errors", []),
        "run_info": {"duration_s": 0, "requests": 0, "version": VERSION},
    }
    if not compile_res.get("executed"):
        result["degradations"].append({"what": "engine_missing", "reason": compile_res.get("reason")})
    # auto-fill contract fields from actual artifacts, then agent overrides
    auto = auto_contract_values(contract, os.path.basename(tex_out), pdf_out, bool(changes))
    auto.update(agent_meta.get("contract_values", {}) if isinstance(agent_meta.get("contract_values"), dict) else {})
    for k, v in auto.items():
        result[k] = v
    result = fill_contract(result, contract)
    write_json(os.path.join(args.output, "result.json"), result)
    write_json(os.path.join(args.work, "result.final.json"), result)
    print(json.dumps({"status": status, "success": compile_res.get("success"),
                      "error_count": len(compile_res.get("errors", [])),
                      "undefined_refs": compile_res.get("undefined_refs"),
                      "undefined_citations": compile_res.get("undefined_citations"),
                      "pages": compile_res.get("pages"), "engine": compile_res.get("engine")},
                     ensure_ascii=False))


def engine_version(engine):
    if not engine or not which(engine):
        return None
    try:
        out = subprocess.run([engine, "--version"], stdout=subprocess.PIPE,
                             stderr=subprocess.DEVNULL, timeout=20, text=True, errors="replace")
        first = (out.stdout or "").strip().splitlines()
        return first[0][:200] if first else None
    except Exception:
        return None


def summary_of(c):
    if not isinstance(c, dict):
        c = {}
    return {
        "compile_success": bool(c.get("success")),
        "error_count": len(c.get("errors", [])),
        "undefined_refs": c.get("undefined_refs", 0),
        "undefined_citations": c.get("undefined_citations", 0),
        "overfull": c.get("overfull", 0),
        "engine": c.get("engine"),
    }


def compute_gain(before, after):
    """Compare baseline (before fix) vs after, for gain verifiability."""
    def summary(c):
        if not isinstance(c, dict):
            c = {}
        return {
            "compile_success": bool(c.get("success")),
            "error_count": len(c.get("errors", [])),
            "undefined_refs": c.get("undefined_refs", 0),
            "undefined_citations": c.get("undefined_citations", 0),
            "overfull": c.get("overfull", 0),
        }
    b, a = summary(before), summary(after)
    return {
        "compile_success": {"before": b["compile_success"], "after": a["compile_success"],
                            "improved": (not b["compile_success"]) and a["compile_success"]},
        "error_count": {"before": b["error_count"], "after": a["error_count"],
                        "reduced_by": b["error_count"] - a["error_count"]},
        "undefined_refs": {"before": b["undefined_refs"], "after": a["undefined_refs"],
                           "reduced_by": b["undefined_refs"] - a["undefined_refs"]},
        "undefined_citations": {"before": b["undefined_citations"], "after": a["undefined_citations"],
                                "reduced_by": b["undefined_citations"] - a["undefined_citations"]},
        "overfull": {"before": b["overfull"], "after": a["overfull"],
                     "reduced_by": b["overfull"] - a["overfull"]},
    }


def build_checklist(compile_res, changes):
    errs = compile_res.get("errors", [])
    lines = ["# 交付前自查清单", "",
             "- 编译成功：%s" % ("是" if compile_res.get("success") else "否"),
             "- 错误数：%d" % len(errs),
             "- undefined 引用：%d" % compile_res.get("undefined_refs", 0),
             "- undefined 引用编号：%d" % compile_res.get("undefined_citations", 0),
             "- overfull：%d" % compile_res.get("overfull", 0),
             "- 页数：%s" % (compile_res.get("pages") or "未生成"),
             "- 修改条数：%d" % len(changes),
             "- 引擎：%s" % compile_res.get("engine"),
             "- bib 工具：%s" % compile_res.get("bib_tool"),
             ""]
    return "\n".join(lines)


def cmd_diagnose(args):
    txt = read_text(args.log)
    parsed = parse_log(txt)
    print(json.dumps(parsed, ensure_ascii=False, indent=2))


def cmd_validate(args):
    r = validate_result(args.result, args.case)
    print(json.dumps(r, ensure_ascii=False, indent=2))


def cmd_selftest(args):
    os.makedirs(args.work, exist_ok=True)
    results = []
    base = args.work
    # 1 empty_input
    d = os.path.join(base, "empty")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    os.makedirs(os.path.join(d, "output"), exist_ok=True)
    write_json(os.path.join(d, "input", "case.json"), {"case_id": "t_empty", "output_contract": {"main": None}})
    r = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(d, "output"), work=os.path.join(d, "work")))
    results.append(("empty_input", r["status"] == "insufficient_evidence", r["status"]))
    # 2 bad_json
    d = os.path.join(base, "bad")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    os.makedirs(os.path.join(d, "output"), exist_ok=True)
    with open(os.path.join(d, "input", "case.json"), "w", encoding="utf-8") as f:
        f.write('{"case_id": "t_bad", "output_contract": ')
    r = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(d, "output"), work=os.path.join(d, "work")))
    results.append(("bad_json", r["status"] in ("partial", "insufficient_evidence"), r["status"]))
    # 3 missing_param (no output_contract)
    d = os.path.join(base, "noparam")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    os.makedirs(os.path.join(d, "output"), exist_ok=True)
    write_json(os.path.join(d, "input", "case.json"), {"case_id": "t_noparam"})
    write_json(os.path.join(d, "input", "main.tex"), "\\documentclass{article}\n\\begin{document}\nHi\n\\end{document}\n")
    r = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(d, "output"), work=os.path.join(d, "work")))
    results.append(("missing_param", r["status"] in ("partial", "degraded", "insufficient_evidence", "ok"), r["status"]))
    # 4 oversize
    d = os.path.join(base, "oversize")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    os.makedirs(os.path.join(d, "output"), exist_ok=True)
    write_json(os.path.join(d, "input", "case.json"), {"case_id": "t_oversize", "output_contract": {"main": None}})
    with open(os.path.join(d, "input", "big.tex"), "w", encoding="utf-8") as f:
        f.write("\\documentclass{article}\n" + ("x" * (MAX_FILE_BYTES + 10)))
    r = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(d, "output"), work=os.path.join(d, "work")))
    results.append(("oversize", r["status"] == "insufficient_evidence", r["status"]))
    # 5 no_engine: english tex with a real error; on hosts without TeX this exercises engine_missing path
    d = os.path.join(base, "noengine")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    os.makedirs(os.path.join(d, "output"), exist_ok=True)
    write_json(os.path.join(d, "input", "case.json"), {"case_id": "t_noengine", "output_contract": {"main": None}})
    write_json(os.path.join(d, "input", "main.tex"), "\\documentclass{article}\n\\begin{document}\n\\nope{x}\n\\end{document}\n")
    r = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(d, "output"), work=os.path.join(d, "work")))
    status_ok = r["status"] in ("degraded", "partial", "ok")
    results.append(("no_engine", status_ok, r["status"]))
    # 6 determinism: run a small fixture twice, compare status + artifacts keys
    d = os.path.join(base, "det")
    os.makedirs(os.path.join(d, "input"), exist_ok=True)
    write_json(os.path.join(d, "input", "case.json"), {"case_id": "t_det", "output_contract": {"main": None}})
    write_json(os.path.join(d, "input", "main.tex"), "\\documentclass{article}\n\\begin{document}\nHi\n\\end{document}\n")
    r1 = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(base, "det_o1"), work=os.path.join(base, "det_w1")))
    r2 = cmd_run(SimpleNamespace(input=os.path.join(d, "input"), output=os.path.join(base, "det_o2"), work=os.path.join(base, "det_w2")))
    same = (r1["status"] == r2["status"]) and (sorted(r1.get("artifacts", {}).keys()) == sorted(r2.get("artifacts", {}).keys()))
    results.append(("determinism", same, r1["status"]))
    # log parser sanity with a synthetic log
    synth = "! Undefined control sequence.\nl.10 \\nope{x}\nOutput written on main.pdf (1 page, 123 bytes).\n*File List*\n article.cls    2021/10/04 v1.4n\n***********\n"
    parsed = parse_log(synth)
    results.append(("parse_log", len(parsed["errors"]) == 1 and parsed["pdf_produced"] and parsed["dependencies"] == ["article.cls"], "errors=%d" % len(parsed["errors"])))

    fails = [name for name, ok, _ in results if not ok]
    print(json.dumps({"cases": [{"name": n, "ok": ok, "status": s} for n, ok, s in results],
                      "fail_count": len(fails), "fails": fails, "all_ok": len(fails) == 0},
                     ensure_ascii=False, indent=2))


class SimpleNamespace:
    def __init__(self, **kw):
        self.__dict__.update(kw)


def main():
    ap = argparse.ArgumentParser(description="LaTeX compile/diagnose/finalize helper")
    sub = ap.add_subparsers(dest="cmd")
    p = sub.add_parser("run"); p.add_argument("--input", required=True); p.add_argument("--output", required=True); p.add_argument("--work", required=True)
    p = sub.add_parser("compile"); p.add_argument("--work", required=True); p.add_argument("--tex"); p.add_argument("--output", default="/app/output"); p.add_argument("--engine"); p.add_argument("--bib-tool")
    p = sub.add_parser("finalize"); p.add_argument("--work", required=True); p.add_argument("--output", required=True); p.add_argument("--case", required=True)
    p = sub.add_parser("diagnose"); p.add_argument("--log", required=True)
    p = sub.add_parser("validate"); p.add_argument("--result", required=True); p.add_argument("--case", required=True)
    p = sub.add_parser("selftest"); p.add_argument("--work", required=True)
    args = ap.parse_args()
    if args.cmd == "run":
        cmd_run(args)
    elif args.cmd == "compile":
        cmd_compile(args)
    elif args.cmd == "finalize":
        cmd_finalize(args)
    elif args.cmd == "diagnose":
        cmd_diagnose(args)
    elif args.cmd == "validate":
        cmd_validate(args)
    elif args.cmd == "selftest":
        cmd_selftest(args)
    else:
        ap.print_help()


if __name__ == "__main__":
    main()

```

## references/error-playbook.md（报错分类与修复详表）

```markdown
# LaTeX 报错分类与修复手册（error-playbook）

配合 `SKILL.md` 的"错误分类 → 修复策略"表使用。本文件是详表：每条给出**识别特征、根因、修复步骤、常见坑**。修复时只改诊断清单里对应条目，改完必重编。

## 一、编译级错误（阻断出 PDF，error 级）

### 1. undefined_control_sequence（未定义控制序列）
- 特征：`Undefined control sequence`；日志给出 `l.<行号>` 或 `file:line:`。
- 根因：宏名拼错；用了某宏包才有的命令但没 `\usepackage`；自定义命令没定义。
- 修复：① 拼写对齐（`\ref` 写成 `\Ref` 等）；② 补 `\usepackage{...}`；③ 在导言区补 `\newcommand`/`\DeclareMathOperator`。
- 坑：把 `\` 后空格吃掉（`\LaTeX is` 要写 `\LaTeX{} is`）；`\mathbb` 需 `amssymb`。

### 2. math_mode（数学模式错误）
- 特征：`Missing $ inserted`、`Missing \right. inserted`、`Display math should end with $$`、`Double subscript/superscript`。
- 根因：正文用了 `^`、`_`、`\sum`、`\alpha` 等数学命令但不在 `$...$`/`\[...\]`/`equation` 内；`\left`/`\right` 不配对；`a_b_c` 应 `a_{bc}`。
- 修复：补 `$...$`（行内）或 `\[...\]`/`equation`（行间）；`\left`/`\right` 配对（单边用 `\right.`）；上下标加 `{}`。
- 坑：`$x_i^2$` 与 `$x_i{}^2$` 语义不同，别乱改位置。

### 3. file_not_found（文件找不到）
- 特征：`! LaTeX Error: File 'xxx.tex/xxx.sty/xxx.bib/xxx.png' not found`。
- 根因：`\input`/`\include`/`\usepackage`/`\includegraphics`/`\bibliography` 的路径/大小写/扩展名错；文件未随材料提供。
- 修复：核对真实路径与大小写；`\input` 通常不带 `.tex`；`\includegraphics` 不带扩展名；确认文件在输入目录。
- 坑：Linux 路径大小写敏感；相对路径相对主 .tex 所在目录。

### 4. class_missing / package_missing（模板类/宏包缺失）
- 特征：`File 'svjour3.cls' not found` / `File 'xxx.sty' not found`。
- 根因：目标期刊/会议模板类或宏包未安装、未随材料提供。
- 修复：确认 `.cls/.sty` 是否在输入目录（脚本会 stage 到 work/src）；确实缺失则**登记 `human_confirm` + `degradations`，不擅自换类**；宏包可换等价可用者并记 `changes`。
- 坑：换宏包可能引入新的冲突（见 §三），改后必须重编验证。

### 5. font_missing（字体缺失）
- 特征：`! Font \xxx=... not loadable`、fontspec/XeLaTeX 报 `The font "..." cannot be found`。
- 根因：模板要求某字体未安装；CJK 字体缺失。
- 修复：用 `font-discovery` 工具查可用字体；CJK 换 `FandolSong`/`Noto Serif CJK SC` 等常见可用字体并记 `changes`；仍缺则降级（去 `fontspec` 换 `ctex` 或 `xeCJK` 默认）。
- 坑：`ctex` 默认字体组合在不同发行版不一致，指定显式字体更稳。

### 6. environment_mismatch / argument_brace（环境/花括号不配对）
- 特征：`\begin{X} ended by \end{Y}`、`Runaway argument`、`Missing \endcsname`、`Extra }`、`Forgotten }`。
- 根因：环境嵌套/配对错误；花括号、方括号不配对。
- 修复：核对 `\begin`/`\end` 一一对应与嵌套顺序；补/删 `{}`、`[]`；编辑器高亮配对定位。
- 坑：报错位置常在"配对点之后"，根因可能在上方更早处，向上回溯。

### 7. capacity / emergency_stop（容量溢出 / 紧急停止）
- 特征：`TeX capacity exceeded, sorry [...]`；`! Emergency stop`。
- 根因：递归宏、超大循环、深层嵌套。
- 修复：简化宏定义/循环；`Emergency stop` 只修它前面**第一条** `!` 的根因，后面级联自动消失。

## 二、引用级警告（不阻断出 PDF，但"改得对"必须清零）

### 8. undefined_reference（交叉引用未定义）
- 特征：`LaTeX Warning: Reference 'X' on page N undefined`。
- 根因：`\ref` 指向的 `\label` 缺失/名字不一致；label 在 `\label` 之后才被 `\ref`（需多遍）；`\label` 放错位置（没放在公式/图表环境内）。
- 修复：补 `\label{key}` 并对齐 `\ref{key}`；多遍编译收敛；`\label` 紧跟 `\caption`/公式内。
- 坑：`\eqref`（amsmath）比 `\ref` 带括号，编号风格按模板。

### 9. undefined_citation（参考文献未定义）
- 特征：`LaTeX Warning: Citation 'X' on page N undefined`。
- 根因：`\cite` 键在 `.bib` 不存在；`.bib` 没被 `\bibliography` 引用；没跑 bibtex/biber；`.bib` 键大小写/空格不一致。
- 修复：对齐 `\cite` 键与 `.bib` 的 `@article{key, ...}`；确认 `\bibliography{...}` 文件名；跑 bibtex（或 biblatex 时 biber）后再两遍引擎；键区分大小写。
- 坑：biblatex 必须 biber（默认）或显式 backend=bibtex，工具选错会全未定义。

### 10. overfull / underfull（版式溢出/稀疏）
- 特征：`Overfull \hbox (12.3pt too wide) in paragraph at lines 30--32`。
- 根因：长词/长公式/宽表格溢出文本区。
- 修复：表格调列宽（`p{}` 列）、断行、`\sloppy`、公式 `split`/`multline` 换行、图片 `width=\columnwidth`；**禁止用 `\resizebox` 把整个表格缩放来掩盖溢出**。
- 坑：overfull 残留写入 `degradations`，不阻断但要在 checklist 里如实标注。

## 三、方向专项规范（对应题面六方向）

### 源码结构与宏包
- 主文件/子文件：`\input` 拆分章节，`\includeonly` 控制编译；导言区集中放宏包与定义。
- 宏包加载顺序：先 `\documentclass`，再字体/编码（`fontspec` 或 `inputenc`），再核心宏包（`amsmath`/`amssymb`/`graphicx`），`hyperref` **放最后**（少数例外：`cleveref` 要在 `hyperref` 后）。
- "加一个宏包坏另一处"的解法：一次只加一个，加完重编；冲突先查是否宏包选项冲突（如 `natbib` 与 `biblatex` 二选一）。

### 数学公式
- 多行对齐：`align`（每行编号）/`aligned`（块内不编号）/`split`（单编号）/`gather`（居中）/`multline`（首行左、末行右、整体单编号）。
- 编号与引用：`\label{eq:xxx}` + `\eqref{eq:xxx}`；不想编号用 `\nonumber` 或 `align*`。
- 符号/上下标：变量斜体（数学模式默认），单位/函数名用 `\mathrm`（`\mathrm{m/s}`）或 siunitx（`\SI{12.5}{\meter\per\second}`）；`\operatorname`/`\DeclareMathOperator` 定义新算子。
- 定理证明：`\newtheorem{theorem}{定理}` + `\begin{theorem}...\end{theorem}`，`\begin{proof}...\end{proof}`（amsthm）。

### 表格与浮动体
- 三线表：booktabs 的 `\toprule/\midrule/\bottomrule`，去掉竖线。
- 宽表：`tabularx`（X 列自动伸缩）、`longtable`（跨页）、`table*`（双栏跨栏）。
- 合并：`\multirow{行}{宽}{内容}` + `\multicolumn{列}{对齐}{内容}`。
- 列对齐：数字右对齐（可用 `siunitx` 的 `S` 列或 `dcolumn` 的 `D` 列），文本左对齐，表头居中。
- 位置约束：`\begin{figure}[htbp]`、`\begin{table}[htbp]`，标题 `\caption` 在表上/图下按模板；不满足位置不靠 `[H]` 强贴（除非 float 宏包明确要求）。

### 引用与参考文献
- `\cite/\ref` 解析：`natbib`（`\citep` 作者年份带括号、`\citet` 作者叙述式）与 `biblatex`（`\parencite`/`\textcite`）二选一，按目标模板。
- `.bib` 条目：每篇 `@article{key, author, title, journal, year, volume, pages, doi}` 必填关键字段；正文 `\cite{key}` 一一对应。
- 样式排序：`plain`（按作者字母）、`abbrv`、`unsrt`（按引用顺序）、`ieee`、`acm`；目标期刊指定则按指定。
- 多遍编译：`latex → bibtex/biber → latex → latex` 收敛交叉引用与参考文献编号。

### 模板适配
- 换 `\documentclass{...}[...]` 与选项（如 `\documentclass[11pt,twocolumn]{article}` 或期刊类）。
- 必填项：`\title{}`、`\author{}`、`\affiliation{}`/`\institute{}`、`\date{}`、`\maketitle`、`\begin{abstract}`、`\keywords{}`、作者简介/基金号/通讯作者等，逐项填。
- 版式合规：页边距、字号、栏数、图表宽度由模板约束，不用 `\resizebox` 绕过。

### 编译错误与可重复构建
- 引擎：含 CJK/`fontspec`/`xeCJK`/`ctex` → `xelatex`（或 `lualatex`）；纯英文 → `pdflatex`。
- 轮次：`engine → bibtex/biber → engine → engine`（脚本自动）。
- 依赖清单：.log 末尾 `*File List*` 列出所有加载的 `.cls/.sty/.def/.fd` 与字体，脚本解析为 `dependencies.json`，他人按此核对发行版与版本。
- 重建步骤：记录引擎版本（`engine --version` 首行）、编译命令、轮次、bib 工具，写入 `latex_profile`，供他人环境复现。

## 四、修复纪律

1. 一次只改一个根因，改完立即重编；批量同类错误可一次改，但每处都记 `changes`。
2. 报错级联只修最早那条 `!` 的根因，不逐条修表象。
3. 数字/引用键/公式含义/图表编号不动；改了必在 `changes` 留 before/after/原因。
4. 无把握的修复（换宏包、换字体、换模板类）记 `human_confirm`，不赌。
5. 循环 3 轮仍不收敛：交付已收敛部分 + 剩余错误清单 + 卡点，`status=partial`，不假装成功。

```

## references/result-schema.md（result.json 字段与交付清单）

```markdown
# result.json 字段与交付清单详解（result-schema）

配合 `SKILL.md` 的"输出契约"与"交付前自查"使用。本文件说明每个字段的语义、填法、以及"数一数"式自查的判定标准。

## 一、result.json 顶层字段

| 字段 | 语义 | 填法 |
|-|-|-|
| `case_id` | 输入标识 | 从 `case.json` 逐字抄，不能改 |
| `status` | 运行状态 | 取最严重：`failed > insufficient_evidence > partial > degraded > ok` |
| `task_type` | 任务类型 | `compile_fix/formula/table/citation/template/reproducible` 之一 |
| `output_contract` | 契约回填 | case.json 里每个契约字段原样一份；顶层再平铺一份同名字段，值一致 |
| `latex_profile` | 编译配置 | engine、engine_version、bib_tool、has_cjk、main_tex、rounds、compile_command |
| `compile` | 编译结果 | success、exit_code、pages、errors、warnings、undefined_refs、undefined_citations、overfull、underfull、log_path、pdf_path |
| `artifacts` | 交付物路径 | tex_path、pdf_path、log_path、diff_path、checklist_path、dependency_manifest_path |
| `changes` | 修改差异 | 每条 `{file, line, before, after, category, reason}` |
| `facts_and_sources` | 事实与来源映射 | 数字/引用/公式/图表/论断 `{kind, value, source, status}` |
| `evidence` | 证据 | `{claim, source_id, locator, quote}` |
| `gaps/conflicts/human_confirm/assumptions/uncertainty/pending_human/degradations/errors` | 缺口与异常 | 每个都显式列出，无则 `[]` |
| `run_info` | 运行信息 | duration_s、requests、version |

## 二、compile 字段判定口径

- `success=true` 当且仅当：`pdf_produced==true` 且 `errors[]` 为空 且 `undefined_refs==0` 且 `undefined_citations==0` 且 `fatal==false`。
- overfull/underfull 不阻断 `success`，但残留必须写进 `degradations`（例：`{"what":"overfull_remaining","count":2}`）并如实说明。
- 缺引擎：`executed=false, engine_found=false, exit_code=null, reason="engine_missing"`，`status=degraded`，`compile_log.txt` 写结构化未编译记录，禁止伪造 stdout。

## 三、changes[] 判定标准（"改得对"的核心证据）

每条修改必须让第三方能判断"该不该改"：
- `file`：改的文件（相对 main .tex 目录）。
- `line`：行号（.tex 用 `section/line`）。
- `before`/`after`：改前/改后原文片段，越短越准。
- `category`：只用 `SKILL.md` 错误分类表的封闭集合（如 `undefined_citation`、`math_mode`）。
- `reason`：具体到"补了哪个 label / 对齐了哪个 bib 键 / 补了哪个宏包"，不是"更正确"。

反面例子：`reason:"修复编译错误"`（不及格）；`reason:"把 \cite{smith} 改为 refs.bib 中真实键 smith2023"`（合格）。

## 四、facts_and_sources 判定标准

- 只登记**材料里出现**的数字/术语/引用/图表/论断，逐条给来源定位（`文件名#L行` 或 `文件名#p页/¶段`）。
- `status`：`verified`（未改动、有来源）/ `modified`（改动且已在 changes 留痕）/ `conflict`（材料两处不一致）。
- 未报告写 `value:null` + `status:"not_reported"`，禁止填 0 或编造。
- "不新增材料外事实"：任何新增数值/引用/术语都必须有 `source`，否则进 `gaps`/`human_confirm`。

## 五、交付前自查（机械"数一数"）

1. **数错误**：`compile.errors` 为空？`undefined_refs==0 && undefined_citations==0`？
2. **数契约**：`case_id` 正确？`output_contract` 每个字段都有值（无则 `null`）？顶层同名字段存在且值一致？
3. **数落盘**：`/app/output/` 有 `main.tex`（或实际 .tex 名）、`compile_log.txt`、`result.json`？有引擎时还有 `.pdf`？
4. **数改动**：`changes` 行数 = 实际改的处数？每条有 file/line/before/after/category/reason？
5. **数来源**：每个 `facts_and_sources` 条目都有 source 定位？改动的都有 `status:"modified"` 且对应 changes？
6. **数缺口**：`gaps/conflicts/human_confirm/degradations` 如实列出？无则显式 `[]` 而不是漏写？
7. **查 status**：与 compile 结果一致？clean → `ok`；有残留错误 → `partial`；缺引擎 → `degraded`；无材料 → `insufficient_evidence`？

## 六、status 与产物对照

| status | 条件 | 产物要求 |
|-|-|-|
| ok | clean 编译 + 契约字段齐全 + 无阻断缺口 | .tex + .pdf + .log + diff + checklist + result.json |
| partial | 有 .tex 但仍有未修复错误/字段缺口 | .tex + .log + 剩余错误清单 + result.json（PDF 可有可无） |
| degraded | 主产物完整可编译但有功能降级（缺引擎已降级、缺字体等） | .tex 源 + 结构化未编译日志 + result.json |
| insufficient_evidence | 无 .tex 材料 / 关键事实无来源 | 骨架 + gaps + result.json |
| failed | 无任何可用产物 | 最小 result.json（status=failed）+ errors |

## 七、异常字段登记模板

```json
{
  "gaps": [{"what": "模板 .cls 缺失", "file": "svjour3.cls", "impact": "无法按指定模板编译"}],
  "conflicts": [{"a": "材料A数值 82%", "b": "材料B数值 74%", "locator": "A#L12 / B#L8"}],
  "human_confirm": [{"item": "换用等价宏包 booktabs 替代缺失的 tabu", "why": "tabu 已废弃且未安装"}],
  "degradations": [{"what": "overfull_remaining", "count": 2}, {"what": "engine_missing"}],
  "errors": [{"what": "case.json 编码损坏", "detail": "utf-8 无法解码"}]
}
```

## 八、与脚本的对应关系

- `latex_skill.py run`：扫描 + stage + 首次编译 + 诊断 + 写 `result.partial.json`（status=partial/degraded/insufficient_evidence）。
- `latex_skill.py compile`：重编 + 更新诊断，stdout 打印精简诊断（error_count/undefined 计数），供 Agent 判断是否收敛。
- `latex_skill.py finalize`：收口——重编、校验契约、把 `.tex/.pdf/.log/revision_diff.md/checklist.md/dependencies.json/result.json` 落盘到 `/app/output`，合并 `agent_meta.json` 的 changes/evidence/gaps 等定性字段。
- `latex_skill.py validate`：独立校验 result.json 契约字段与必需产物。
- `latex_skill.py selftest`：七用例自检（空输入/坏 JSON/缺参数/超大文件/缺引擎/双跑一致/日志解析），交付前必跑。

```

## examples/example.md（最小调用示例，示意）

```markdown
# 最小调用示例（示意，非正式案例）

> 本示例全部是**构造的演示数据**，用于说明接口与完整使用流程，不冒充任何正式案例结果。

## 输入

`/input/case.json`：

```json
{ "case_id": "demo-case-001", "task": "修复 example.tex 使其编译通过",
  "output_contract": { "main_tex": "example.tex", "pdf": "example.pdf" } }
```

`/input/example.tex`（含两处错误：`\cite{smith}` 键不在 bib、`\ref{eq:loss}` 无对应 label）：

```latex
\documentclass{article}
\begin{document}
Prior work~\cite{smith} and Eq.~\ref{eq:loss} define the loss.
\end{document}
```

`/input/refs.bib`：

```bibtex
@article{smith2023, author={A. Smith}, title={A Method}, journal={J. Test}, year={2023}}
```

## 调用方式（Agent 实际执行）

```bash
python3 /skills/weekly-skill/scripts/latex_skill.py run --input /input --output /app/output --work /app/work
# → 诊断出 undefined_citation(smith) + undefined_reference(eq:loss)
# Agent 编辑 /app/work/src/example.tex：补 \label{eq:loss}、\cite{smith}→\cite{smith2023}
python3 /skills/weekly-skill/scripts/latex_skill.py compile --work /app/work
# → undefined 命中 0，clean
# Agent 写 /app/work/agent_meta.json（2 条 changes）
python3 /skills/weekly-skill/scripts/latex_skill.py finalize --work /app/work --output /app/output --case /input/case.json
```

## 示意输出

`/app/output/result.json`（关键字段，已标注为示例）：

```json
{
  "case_id": "demo-case-001",
  "status": "ok",
  "task_type": "compile_fix",
  "output_contract": { "main_tex": "example.tex", "pdf": "example.pdf" },
  "main_tex": "example.tex",
  "pdf": "example.pdf",
  "latex_profile": { "engine": "pdflatex", "bib_tool": "bibtex", "main_tex": "example.tex",
                     "rounds": ["pdflatex","bibtex","pdflatex","pdflatex"] },
  "compile": { "success": true, "exit_code": 0, "pages": 1, "errors": [],
               "undefined_refs": 0, "undefined_citations": 0, "overfull": 0,
               "log_path": "compile_log.txt", "pdf_path": "example.pdf" },
  "changes": [
    { "file": "example.tex", "line": 3, "before": "\\cite{smith}", "after": "\\cite{smith2023}",
      "category": "undefined_citation", "reason": "对齐 refs.bib 中真实键 smith2023" },
    { "file": "example.tex", "line": 3, "before": "Eq.~\\ref{eq:loss}", "after": "\\label{eq:loss}Eq.~\\ref{eq:loss}",
      "category": "undefined_reference", "reason": "补 \\label{eq:loss} 使交叉引用可解析" }
  ],
  "facts_and_sources": [],
  "gaps": [], "conflicts": [], "human_confirm": [], "degradations": [],
  "uncertainty": "无", "run_info": { "version": "1.0.0" }
}
```

## 产物清单（示意）

- `/app/output/example.tex`（修复后可继续编辑的源码）
- `/app/output/example.pdf`（真实编译产物，引擎可用时）
- `/app/output/compile_log.txt`（真实编译日志）
- `/app/output/revision_diff.md`（修改差异表）
- `/app/output/checklist.md`（交付前自查清单）
- `/app/output/result.json`（结构化结果）

```

## README.md（使用与方法说明）

```markdown
# latex-write-compile — LaTeX 写作与编译 Skill

面向"LaTeX 写作与编译"的 Agent 可调用 Skill：读取 .tex/.bib/模板/PDF 材料，自动选引擎多轮编译（`-interaction=nonstopmode -file-line-error`），把 .log 解析为"文件:行号:根因:类别"的完整报错清单，按错误类别给修复策略，循环"编译→诊断→修复→验证"直到 undefined 命中为 0，交付可继续编辑的 .tex + 真实编译 PDF + 编译日志 + 修改差异 + 核验清单 + result.json。

## 目录结构

```text
.
├── SKILL.md                      # 技能本体（用途、触发、步骤、编译管线、错误分类、契约、异常）
├── scripts/latex_skill.py        # 确定性脚本（扫描/编译/日志解析/校验/渲染/自检，纯标准库）
├── references/
│   ├── error-playbook.md         # 报错分类与修复详表（含六方向专项规范）
│   └── result-schema.md          # result.json 字段与交付清单详解
├── examples/example.md           # 最小调用示例（已标注为示意，非正式案例）
└── README.md                     # 本文件
```

## 依赖与版本

- 运行：Python 3（仅标准库，无第三方依赖）。
- 编译引擎：优先 `xelatex`（含 CJK/`fontspec`/`xeCJK`/`ctex`）或 `pdflatex`（纯英文）；bib 用 `bibtex` 或 `biber`。缺引擎时脚本自动降级为 `degraded`，交付 .tex 源 + 结构化未编译日志。
- 无网络依赖、无第三方包、无外部 API。

## 调用方式（完整步骤）

```bash
# 1. 扫描 + 暂存 + 首次编译 + 诊断 + 骨架 result.json
python3 <skill>/scripts/latex_skill.py run --input /input --output /app/output --work /app/work

# 2. Agent 读诊断与材料，编辑 /app/work/src/<main>.tex，循环重编验证
python3 <skill>/scripts/latex_skill.py compile --work /app/work

# 3. Agent 写 /app/work/agent_meta.json（changes/facts/evidence/gaps 等定性字段）

# 4. 收口：重编 + 校验 + 合并 + 落盘交付物
python3 <skill>/scripts/latex_skill.py finalize --work /app/work --output /app/output --case /input/case.json

# 5. 交付前自检
python3 <skill>/scripts/latex_skill.py selftest --work /app/work_test
```

## 输入输出

- 输入：`/input/case.json`（含 `case_id` 与 `output_contract`）、`/input/task.md`、材料（.tex/.bib/.cls/.sty/.pdf 等，脚本自动扫描发现，不假设固定文件名）。
- 输出（`/app/output/`）：`result.json`（含 case_id + output_contract 全字段）、修复后的 `.tex`、真实编译 `.pdf`（引擎可用时）、`compile_log.txt`、`revision_diff.md`、`checklist.md`、`dependencies.json`（.log File List 依赖清单）。

## 关键方法

1. **完整编译不中断**：`-interaction=nonstopmode -file-line-error`（不加 `-halt-on-error`），报出所有错误并定位文件/行号/根因。
2. **错误分类 → 修复策略**：封闭映射（undefined_control_sequence/math_mode/file_not_found/class_missing/package_missing/font_missing/undefined_reference/undefined_citation/environment_mismatch/argument_brace/capacity/overfull/misplaced_alignment/emergency_stop），改对而非乱改。
3. **编译验证闭环**：改完必重编，undefined 引用/引用编号命中 0 才收口。
4. **可重复构建**：记录引擎版本、bib 工具、编译命令与轮次，.log File List 解析出依赖清单。
5. **诚实留痕**：changes（before/after/原因）、facts_and_sources（数字/引用/图表来源）、gaps/conflicts/human_confirm 显式登记，绝不伪造编译日志。

## 适用场景

LaTeX 源码写作、编译报错修复、公式/表格/引用/版式修正、期刊/会议/学位论文模板适配、可重复构建。

## 限制与边界

- 不做非 LaTeX 的纯文本写作，不新增实验事实；无 .tex 材料时输出 `insufficient_evidence`。
- 换模板类/换宏包/换字体这类"有风险"的修复若无法验证，登记 `human_confirm` 不擅自裁决。
- 缺编译引擎时降级交付 .tex 源 + 结构化未编译记录，不伪造编译成功。
- 不抓取未授权全文，不做外部文献检索（无检索工具时不假装检索）。

## 失败处理

见 `SKILL.md` "异常处理"与 `references/result-schema.md` 第七节；所有异常退出码 0、显式记录。

## 维护

- 版本：1.0.0。修改错误分类/修复策略时同步更新 `references/error-playbook.md` 并重跑 `selftest`。

```

## 交付前自检

```bash
python3 scripts/latex_skill.py selftest --work /tmp/selftest   # 期望 fail_count=0
```
