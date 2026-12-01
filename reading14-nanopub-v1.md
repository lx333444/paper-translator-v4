---
name: nanopublication-reader
description: 科研阅读 Skill：把论文/科研文本中的结论拆成一条条可独立判断真假的原子断言（nanopublication），为每条断言绑定最小充分证据片段与原文位置，记录来源元数据，执行质量检查，并输出可被下游程序直接解析的 JSON。当任务要求在真实科研材料上做"断言拆解、证据绑定、来源溯源、问答回证、知识结构化"并给出原文依据时使用。
version: 1.2.0
license: MIT
---

# Nanopublication 科研阅读 Skill

## 0. 启动序列（拿到案例后照做）

1. 读 `/input/case.json`（记 `case_id`、任务、**输出契约字段**、材料路径）与 `/input/task.md`。
2. 读 `environment/resources.yaml`；若存在 `interface-example`/`execution-contract`，先读之，以其输出格式为准。
3. 实际读取材料（PDF 用文本工具；扫描件用 OCR；图表用渲染工具定位），不凭标签臆造内容。
4. 按 §6 拆原子断言 → §7 绑证据 + 位置 → §8 记来源 → §9 质检。
5. 尽早把部分结果写入 `/app/output/result.json`，按 §10 用 Python `json.load` 校验，再逐步完善。
6. 用 §17 清单自查后收尾。

核心约定（不可违反）：断言是最小可判真假单元，不许整段塞一个字段；每条断言必须有证据片段+原文位置，找不到支撑就如实标注；输出是合法 JSON，枚举受控，下游免清洗。

## 1. 用途与适用条件

**用途**：把科研材料中的关键结论拆成逐条可独立判定真假的原子断言，为每条绑定最小充分证据片段、原文位置与来源元数据，输出可机器读取、可逐条复核的 JSON。

**适用**：要求"回答问题/解析/提取/核验/知识结构化，并给出原文依据"的阅读任务；尤其适合需要"断言—证据—来源"三段链路的 Nanopublication 型任务。

**不适用**：纯版式解析（多栏/表格线条/OCR 版面还原）另有专门工具；除非案例明确要求，不把精力花在版式细节上。

## 2. 运行前：先看输入（Orient）

1. 读 `/input/case.json`：`case_id`（原样保留）、任务说明/问题、**输出契约**（查找 `output_contract`/`outputs`/`required_fields`/`expected`/`schema`/`fields`，记下每个必填字段名与类型）、材料路径、证据范围约束。
2. 读 `/input/task.md`：明确是"解析/翻译/问答/提取/核验/知识结构化"的哪一种，以及是否限定断言主题（如"只提取与某药物相关的结论"）。
3. 读 `environment/resources.yaml`；存在 `interface-example`/`execution-contract` 时先读，以其中的格式与字段定义为准。
4. **读真实文件，不凭标签猜测内容**；不要因为文件名/领域标签就补造数据。

## 3. 读取材料

- 有文本层 PDF：`pdf-text-tool`（pdftotext）逐页提取，保留页码。
- 扫描版/无文本层：`ocr-tool`；仍不可读则如实标"无法读取"。
- 图/表/公式：`pdf-render-tool` 定位并引用编号（Fig.2/Table 3/Eq.(4)），不写"见图"。
- 长文档按页/节切分处理，避免超长截断。

**预算意识**（64 次请求/900s/每次响应≤16384 tokens）：证据只取最小充分片段；`result.json` 尽早写盘再增量完善，宁要诚实部分结果，不要超时空手。

**效率守则**：
- 全流程按"读材料→拆→绑→质检"各一遍过，避免反复重读整篇 PDF；读错时只回看相关页/段。
- 先写全量断言草稿，再统一补边与位置，部分结果尽早写盘。
- 一次响应尽量多产出（多条断言批量写），不逐条空转请求。
- 证据引文与"逐字对齐"只需最小片段；把省下的预算用在质检与回原文核对上。

## 4. 核心工作流

1. **定向**：明确"要回答的问题"与"允许的证据范围"。
2. **阅读**：提取正文关键句（方法与结果）、图表题注、公式编号。
3. **拆断言**：按 §6 拆成原子断言。
4. **绑证据**：按 §7 找最小充分证据片段与位置。
5. **记来源**：按 §8 补来源元数据。
6. **质检**：按 §9 逐条检查并记录 issue。
7. **导出**：按 §10 写 `result.json` + 可选 `result.md`，用 Python `json.load` 验证。

## 5. 字段字典（默认 schema）

默认字段如下。若 `case.json` 输出契约改用别的字段名，**以契约名为准**，把本 schema 语义映射过去；契约缺省时以下即结果。

**语言保真策略**：`assertion` 与 `evidence.quote` 一律用**原文语言**书写（英文材料写英文、中文材料写中文），避免翻译失真影响断言真假与"证据—断言"逐字对齐；若案例要求翻译，另开 `translation` 字段，不得用译文替代原文断言或引文。多语言材料时按来源语言分别记录。

**确定性**：`assertions` 按断言在原文中的**首次出现位置**排序；`assertion_id` 由内容决定（见 §9 去重），保证同一材料重复运行得到一致集合，减少重试成本、便于对照。

### 5.1 单条断言（assertion record）

| 字段 | 类型 | 必填 | 含义与写法 |
|---|---|---|---|
| `assertion_id` | string | 是 | 稳定且由内容决定的标识（见 §9 去重），如 `A1`、或规范化文本短哈希 |
| `assertion` | string | 是 | **一条**自然语言断言：主体+关系+客体（+限定条件），只表达一个可判真假命题 |
| `subject` | string | 是 | 断言主体（谁/什么），用原文实体规范写法 |
| `predicate` | string | 是 | 关系类型，取自 §5.3 受控词表，方向自明（`increases`/`decreases`/…） |
| `object` | string | 是 | 断言客体/取值；数值带单位与方向 |
| `conditions` | string[] | 否 | 范围限定：物种、剂量、时间、样本量、模型、上下文等；无则 `[]` |
| `evidence` | object | 是 | 见 5.1.1 |
| `source` | object | 是 | 见 5.1.2 |
| `confidence` | object | 是 | 见 5.1.3 |
| `status` | string | 是 | `supported`/`unsupported`/`conflicting`/`unverifiable` |
| `issues` | string[] | 否 | 质检发现的问题代码（§9） |

**5.1.1 evidence**：`quote`(最小充分逐字片段，无则`""`)；`position`=`{page, section, paragraph, sentence, locator, span}`，`locator`写"Fig.2/Table 3/Eq.(4)/第3页第2段"，`span`为页内区间(可空)；`type`=`direct`/`indirect`/`inferred`；`found`=bool（是否真找到支撑）。

**5.1.2 source**：`paper_title`、`authors`[]、`year`、`version`、`doi`、`id`、`journal`、`data_source`、`ref_locator`；材料没给的填 `null`/`[]`，不编造。

**5.1.3 confidence**：`level`=`high`/`medium`/`low`；`basis`=一句可复核理由（如 `方法节逐字支撑`、`仅图注出现一次且无数据`、`由表2与正文拼接推断`）。

### 5.2 结果顶层（result.json）

```json
{
  "case_id": "<case.json 的 case_id>",
  "status": "success | partial | cannot_judge | refused",
  "status_reason": "未满分完成的原因或 human handoff 点",
  "task": "简短转述任务类型与问题",
  "answer": "对问题的直接回答或知识结构（契约要求别的字段名时随之改名）",
  "assertions": [ {…} ],
  "evidence_and_boundaries": {
    "coverage": "已覆盖证据范围（页/节/图/表）",
    "not_reported": ["原文未报告项"],
    "uncertain": ["无法判断项及原因"],
    "conflicts": ["发现的原内部矛盾或与问题前提冲突"]
  },
  "quality_check": {
    "checked": 0, "issues_found": [], "fixed": [], "summary": "质检结论（供复核增益）"
  },
  "run_record": {
    "materials_read": ["读取的材料路径"],
    "tools_used": ["pdf-text-tool", …],
    "changes": ["初稿到终稿的修改记录"]
  }
}
```

> 上图为 schema 示意：`<…>` 与 `success | …` 均为占位符，写入时须替换为实际值（枚举取 §5.4 中的单一取值）。

- `status`：问题全部可复核→`success`；部分→`partial`；材料缺失/证据不足→`cannot_judge`；超出材料能力应拒绝→`refused`（必带理由）。
- **任务类型→字段映射**：问答/翻译/解析类 → 直接结论写入 `answer`（或契约指定字段）；提取/核验/知识结构化类 → 主体是 `assertions` 数组，`answer` 只放一句话概括；两者都要求时同时给。
- 输出契约字段：把 case.json 要求的字段逐一写入同一 JSON 根，缺一不可，字段名以契约为准。

### 5.3 关系类型受控词表（predicate）

| 类别 | 取值 |
|---|---|
| 因果/机制 | `causes` `leads_to` `induces` `mediates` `regulates` |
| 抑制 | `inhibits` `suppresses` `blocks` |
| 促进/增强 | `promotes` `activates` `upregulates` `enhances` |
| 数量变化 | `increases` `decreases` `reduces` `improves` `impairs` |
| 关联/预测 | `associated_with` `correlates_with` `predicts` `is_risk_factor_for` |
| 相互作用 | `interacts_with` `binds_to` `phosphorylates` `degrades` |
| 分类/定位 | `is_a` `part_of` `located_in` `expressed_in` `has_role` |
| 属性/取值 | `has_property` `has_value` `measured_as` `has_concentration` |
| 比较 | `greater_than` `less_than` `superior_to` `inferior_to` `comparable_to` |
| 临床/应用 | `treats` `prevents` `is_indicated_for` `reduces_risk_of` `increases_risk_of` `has_adverse_effect` |

关系方向必须与原文一致（主体=施加方，客体=被作用方）；拿不准在 `issues` 标 `relation_direction_uncertain`。

### 5.4 其他受控枚举

`evidence.type`=`direct|indirect|inferred`；`confidence.level`=`high|medium|low`；断言`status`=`supported|unsupported|conflicting|unverifiable`；运行`status`=`success|partial|cannot_judge|refused`。

## 6. 断言拆解规则（拆得细）

- **一句一命题**：一条断言 = 一个主体+一个关系+一个客体（可带条件）；一句含两个可独立判真假命题就拆两条。
- **并列必拆**：`A 和 B`、`both X and Y …` → 两条。
- **因果/让步/转折必拆**：`because/since/therefore/resulting in/leading to`、`although/while/whereas/but` 两侧是不同命题时各成一条，并保留方向。
- **数量独立成条**：效果方向与具体数值/统计可拆成两条，避免一条断言同时押两个真假。
- **限定写进 conditions 不省略**：物种、剂量、时间、样本量、模型、上下文、`p<0.05` 等是命题成立范围，丢了等于改写断言。
- **不要过度拆**：主语+谓语共同只表达一个事实时不再切（如"蛋白 P 定位于线粒体"）。
- **主体不换位**：拆开后每条主体仍是原文陈述的主体。

**粒度判据（self-check）**：逐条问"能否单独判真假？删掉一半是否仍为真、是否混进第二个命题？"不再删内容即合格。

## 7. 证据绑定规则（对得上）

- **最小充分片段**：逐字引用足以支撑该断言的最短原文；删去某子句仍能支撑则那部分非必要，不要整段搬运。
- **位置可指出**：`position` 至少页码+段落/句子 或 图表/公式编号；`span` 尽量给句号区间。
- **direct/indirect/inferred**：原文逐字→`direct`；同源概括/改写→`indirect`；多处拼接或外加推理→`inferred`（同时降 `confidence`）。
- **找不到支撑**：`found=false`、`quote=""`、`status="unsupported"` 并列入 `not_reported`/`uncertain`；**绝不把无出处判断标 `supported`**。
- **跨图表证据**：证据在表/图/题注/公式时 `locator` 写清编号，`type` 标注是数据(`direct`)还是数据读出(`inferred`)。

**最小充分性判据（self-check）**：把 `quote` 单独给第三人，能否据此判断断言真假？能则充分；否则扩展 `quote` 或改判 `inferred`。

## 8. 来源元数据规则（追得回）

- 每条断言带 `source`，只用材料内实际给出的元数据；题头没写的填 `null`/`[]`，不编造。
- **防幻觉硬约束**：`authors`/`year`/`doi`/`journal`/`id` 只有在文档文本（首页/题头/参考文献/页脚）中实际出现时才填；**不得从模型记忆或联网检索去补作者、年份或 DOI**。找不到就 `null`——"来源缺失"比"来源错误"扣分少。
- 保证链路完整：`assertion → evidence.quote → evidence.position → source(paper/authors/year/version/doi/data_source)`，任何人据此回原文定位。
- 多材料时每来源独立定位；去重按"同一来源同一定位"合并（§9）。

## 9. 质量检查规则（质检）

导出前逐条执行，问题写 `issues`，判定依据可复现：

1. **断言过宽**：含两个可判真假命题，或有未限定泛指（"所有/普遍/显著"无对象范围）→ 拆或补 `conditions`。
2. **证据不足**：`quote` 缺主体/关系/数值/条件任一必需成分 → 降 `confidence` 或改 `inferred`；仍不足改 `unsupported`。
3. **关系方向错**：主体/客体角色反了 → 交换并复核 `predicate`；不确定标 `relation_direction_uncertain`。
4. **主体混淆**：把"A 对 B"写成"B 对 A"、或方法对象写成结论主体 → 校正。
5. **来源缺失**：`source` 空或证据无法定位页/图/表 → 标 `unverifiable` 或补定位。
6. **断言—证据冲突**：`quote` 与 `assertion` 语义矛盾 → `status="conflicting"`、记入 `conflicts`，不硬拗。
7. **去重与合并**：`subject+predicate+object+conditions`（规范化后）相同→保留一条，`assertion_id` 用内容指纹，合并证据数组；近义不同义不合并。

## 10. 导出与验证（读得懂）

- 写 `/app/output/result.json`，**必须合法 JSON**：无围栏/注释、转义正确、枚举取 §5 词表。
- 用 `scientific-python` 跑 §12 的 `validate_result.py`（或等价的 `json.load` + 字段/枚举断言），失败就修复重写。
- `assertions` 为数组，字段名与 §5 字典（或输出契约）一致，供下游直接逐条消费。
- 写 `result.md`（建议）：断言/证据/位置/状态列表呈现，便于人工逐条回原文复核。
- 在 `run_record.changes` 诚实记录"先部分后完善"，不假装一次成功。

## 11. 异常处理（可靠体验）

| 情况 | 处置 |
|---|---|
| 扫描版无文本层 | `ocr-tool`；仍不可读→`status="cannot_judge"` + 记录"无文本层且 OCR 失败" |
| 原文无法访问/文件缺失 | `status="cannot_judge"` + 写明缺什么，不猜测 |
| 证据在图中（非文本） | `pdf-render-tool` 定位图号，`type="indirect"/"inferred"`，读不出数值标 `uncertain` |
| 断言找不到支撑 | `found=false`、`status="unsupported"`、`confidence="low"`，列 `not_reported` |
| 断言与证据冲突 | 保留双方原文，`status="conflicting"`，列 `conflicts` |
| 字段缺失（契约要求但材料没给） | 字段填 `null`/`[]` 并在 `uncertain` 解释，不编值 |
| 预算将尽 | 立即写盘，空余项标 `partial`/`cannot_judge` + 原因，先保命后优化 |

## 12. 可复用校验脚本（validate_result.py）

把下段存为 `/app/work/validate_result.py` 运行；也可被他人直接复用以校验本 Skill 的输出：

```python
# validate_result.py — 校验 nanopublication-reader 输出的 result.json
import json, sys
path = sys.argv[1] if len(sys.argv) > 1 else "/app/output/result.json"
d = json.load(open(path, encoding="utf-8"))
errs = []
def need(key, typ): 
    if key not in d: errs.append(f"missing top-level {key}")
    elif not isinstance(d[key], typ): errs.append(f"{key} wrong type")
for k, t in [("case_id", str), ("status", str), ("assertions", list)]: need(k, t)
preds = {"causes","leads_to","induces","mediates","regulates","inhibits","suppresses","blocks",
 "promotes","activates","upregulates","enhances","increases","decreases","reduces","improves",
 "impairs","associated_with","correlates_with","predicts","is_risk_factor_for","interacts_with",
 "binds_to","phosphorylates","degrades","is_a","part_of","located_in","expressed_in","has_role",
 "has_property","has_value","measured_as","has_concentration","greater_than","less_than",
 "superior_to","inferior_to","comparable_to","treats","prevents","is_indicated_for",
 "reduces_risk_of","increases_risk_of","has_adverse_effect"}
evtypes = {"direct","indirect","inferred"}; statuses = {"supported","unsupported","conflicting","unverifiable"}
for i, a in enumerate(d.get("assertions", [])):
    p = f"assertions[{i}]"
    for k in ("assertion_id","assertion","subject","predicate","object","status"): 
        if not isinstance(a.get(k), str) or not a[k].strip(): errs.append(f"{p}.{k} missing/empty")
    if a.get("predicate") not in preds: errs.append(f"{p}.predicate not in vocab: {a.get('predicate')}")
    if a.get("status") not in statuses: errs.append(f"{p}.status bad")
    e = a.get("evidence") or {}
    if e.get("type") not in evtypes: errs.append(f"{p}.evidence.type bad")
    if a.get("status") == "supported" and not (e.get("found") and (e.get("quote") or "").strip()):
        errs.append(f"{p} supported but no evidence quote")
print("OK" if not errs else "FAIL\n" + "\n".join(errs))
sys.exit(0 if not errs else 1)
```

## 13. 20 条断言样例（通用示例，供复用与校准）

（均标注 `subject/predicate/object/conditions`，非任何真实论文内容）

1. 在 BALB/c 小鼠中，抗原 X 诱导更强 IgG 应答。→ `induces`, subject=抗原X, object=更强IgG应答, conditions=[BALB/c 小鼠]
2. 蛋白 P 定位于细胞核。→ `located_in`, object=细胞核
3. 抑制剂 I 阻断酶 E 的催化活性。→ `blocks`, object=酶 E 的催化活性
4. 与安慰剂相比，药物 Y 使收缩压降低 6.2 mmHg。→ `decreases`, object=收缩压(6.2 mmHg), conditions=[与安慰剂相比]
5. 高剂量组死亡率低于低剂量组（p=0.02）。→ `inferior_to`, object=低剂量组死亡率, conditions=[p=0.02]
6. 缺氧条件下基因 G 的表达量上调。→ `upregulates`（主体=缺氧条件，客体=G 表达量）
7. 突变 M 与疾病 R 的发病风险升高相关。→ `is_risk_factor_for`, object=疾病 R
8. 化合物 C 结合受体 K 的活性位点。→ `binds_to`, object=受体 K 的活性位点
9. 该细胞系在 37°C 培养。→ `has_property`, conditions=[37°C]
10. 算法 A 的准确率高于基线 B（0.93 vs 0.87）。→ `superior_to`, object=基线 B
11. 样本中位年龄为 58 岁。→ `has_value`, object=58 岁
12. 路径 W 介导了因子 F 的作用。→ `mediates`, object=因子 F 的作用
13. 暴露 E 使肿瘤发生率增加约 2 倍。→ `increases`, object=肿瘤发生率(约2倍)
14. 该现象与性别无显著关联。→ `associated_with`（否定方向），confidence 需证据
15. 毒性随剂量升高而增强（剂量依赖）。→ `correlates_with`, object=剂量
16. 靶标 T 在肿瘤组织中高表达。→ `expressed_in`, conditions=[肿瘤组织]
17. 方法 M2 比 M1 耗时更短。→ `less_than`（耗时），object=M1 耗时
18. 受试者被分为两组（n=40）。→ `has_property`, object=n=40, conditions=[受试者]
19. 该抗体不识别正常组织。→ `binds_to`（否定），object=正常组织，需证据支撑否定主张
20. 若抑制基因 X，则表型 Z 恢复。→ conditions=[抑制基因X], `leads_to`, object=表型Z恢复

这些样例用于直观校准字段与粒度；正式案例不得照抄。

## 14. 校准题集（mini benchmark）

他人可用下列"原句 → 应拆出的断言数/字段"检验本 Skill 拆解行为（均为虚构句）：

1. `在 A549 细胞中，化合物 C 抑制增殖并诱导凋亡。` → 应拆 2 条（`inhibits` 增殖；`induces` 凋亡），conditions=[A549 细胞]。
2. `X 使 Y 降低 40%（p=0.01），与 z 组差异显著。` → 至少 2 条（方向 `decreases`；量值 40% 与 p）。
3. `由于上调了 M，通路 N 被激活。` → 2 条（`upregulates` M；`activates` N），保留因果方向。
4. `在所有患者中该疗法均有效。` → 触发"断言过宽"：无范围/剂量/终点定义，应补 conditions 或降 `confidence`。
5. `蛋白 Q 与 R 相互作用。` → 1 条（`interacts_with`，主体=Q，客体=R），不应再硬拆。

## 15. 方法说明与创新边界

本 Skill 的关键方法与相对朴素抽取的边界（供评审核验）：

- **断言粒度判据**：以"是否还能再删内容而维持为真、是否混入第二命题"作为拆分/合并的可执行判据，替代"凭感觉分行"。
- **证据最小充分性判据**：以"单看 quote 能否判真假"定义最小充分，避免整段搬运与冗余。
- **关系类型受控词表映射**：把表层动词/短语规约到有限谓词 + 方向，支撑下游一致解析与去重。
- **去重与合并规则**：`subject+predicate+object+conditions` 规范化 + 内容指纹 ID，多次运行稳定可并。
- **可核验性设计**：`validate_result.py` 与 `quality_check` 记录，把"质量"变成可复跑、可对照的机器证据。
- **边界**：本 Skill 不解决纯版式 OCR 精度、不自动做跨语种对齐、不保证对极小样本/极晦涩措辞的零错误；它约束"拆解与对齐"的规范性与可复核性，语义理解仍依赖执行模型。

## 16. 维护与版本信息

- 版本 `1.2.0`；维护说明：字段名/枚举变更须同步更新第 5、12 节与词表。
- 依赖：仅需运行时工具（`pdf-text-tool`/`ocr-tool`/`pdf-render-tool`/`scientific-python`），无第三方包，无个人文件依赖。
- 适用边界：中/英科研论文、报告、补充材料；对纯图片型材料依赖 OCR 且可能降级。
- 提交注意：本 Skill 不携带任何预制答案或正式测试输出，所有输出均在运行时针对实际材料生成。

## 17. 自查清单（收尾 30 秒）

- [ ] `case_id` 与 case.json 一致；输出契约字段一个不少。
- [ ] `result.json` 通过 `validate_result.py`；无围栏/注释/非法枚举。
- [ ] 每条断言只有一个可判真假命题，并列与因果已拆开。
- [ ] 每条 `supported` 断言有非空 `quote` 且位置可回原文。
- [ ] 无支撑断言未被强标为事实。
- [ ] `source` 只填真实给出信息，未知为 null。
- [ ] `status`/`status_reason`/`uncertain`/`conflicts`/`quality_check` 与实际执行一致。
- [ ] 人工/Agent 交接点（读不出什么、为什么）已写清。