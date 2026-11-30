---
name: paper-translator
description: 科研文献翻译与双语核验工作流。当任务要求翻译科研论文/文献的标题、摘要、正文、图表题注、表头、公式或参考文献，并输出术语一致、段落完整、关系准确、可回溯源文的双语对照结果时使用；触发词包括“文献翻译”“论文翻译”“翻译摘要”“双语对照”“译文核验”“translate this paper”。禁止总结、禁止改写大意、禁止编造原文，必须逐段翻译并回链原文。
---

# 科研文献翻译 Skill（paper-translator）

把材料里的真实论文**逐段、完整**地翻译成可复核的双语对照结果。

> **核心铁律（一句话）：完整性第一。** 宁可每段译文朴素、少润色，也**绝不少译一段、不漏一个图注/表头/公式/文献条目**；术语全篇只用一个译名；数字/单位/否定/文献编号照原样；每段都回链原文页码+短引。

四个硬目标（对应评分四问）：

1. **术语稳**：同一术语全篇只用一个译名；术语表先建、锁定、真正执行。
2. **段落全**：正文、图注、表头、公式、参考文献逐段翻译；跨页跨栏不漏、不重、不错位。
3. **关系准**：指代、否定、限定、因果/让步、数字单位、公式与文献编号与原文一致。
4. **可核验**：每段译文指回原文页码/段落/区块并说明译法依据；译不准处显式标注。

## 0. 铁律（最高优先级，违反即失分）

1. **禁止总结、禁止改写大意**：必须逐段给"原文 + 译文"双语对齐，不是摘要、不是 paraphrase。
2. **禁止编造**：`source` 字段必须来自工具抽取的真实文字，不得凭记忆或文件名想象论文内容。
3. **必须全译**：抽取到多少段就译多少段；禁止只译摘要/首段而跳过其余；完成后机器核对段数。
4. **术语表先于翻译**：先建术语表并锁定译名，翻译时只用表内译名；弃用译法显式记录。
5. **永远写出 result.json**：无论核验是否通过、预算是否紧张，最终 `/app/output/result.json` 必须存在且非空；宁可 `status=partial` 也要把文件写好，绝不让评测器读不到文件。

## 1. 输入契约

先读 `/input/case.json` 与 `/input/task.md`（存在才读），确定并记录：

| 项目 | 来源/缺省 |
|---|---|
| `case_id` | case.json 的 id/case_id，必须回传 |
| 材料路径 | case.json 的 material/pdf/file/path 字段；无则在 `/input/` 下找 PDF |
| 源/目标语言 | source_lang/target_lang，缺省 en→zh |
| 翻译范围 | scope/range/section，缺省=全文 |
| 输出字段 | `output_contract`（或 outputs/expected_outputs），**必须全部回填** |

## 2. 工作流（5 步，每步落盘；预算 64 次模型请求，务必批量）

### 第 1 步 · 抽取原文（用工具，禁止凭记忆）

1. 用平台 `pdf-text-tool` 抽取 PDF 全部文字；若无坐标，用 `pdf-render-tool` 渲染辅助。
2. 按段落/块整理为 `/app/work/source.json`，每段给稳定 id、page、原文 text。
3. 双栏串行时按坐标重排阅读顺序（或运行 `scripts/parse_pdf.py <pdf> --out-dir /app/work`）。
4. 扫描页/无文字层 → `scripts/ocr_pages.py` 或 `ocr-tool`，来源记 `ocr`。
5. **逐项核对覆盖**：标题、摘要、关键词、每节正文段落、图注、表头+表单元格、公式+编号、脚注、参考文献，逐项确认是否抽到；缺失项（如表格在图片里）写进 `/app/work/coverage.json` 的 `missing_elements`，不许静默跳过。

**完成标志**：`source.json` 覆盖上述全部要素，`coverage.json` 记录每项"抽到/缺失及原因"，每段有 page 锚点。

### 第 2 步 · 建术语表（翻译前，锁定译名）

1. 从标题/摘要/关键词/正文/图注/结论抽领域术语，定唯一译名；**全篇反复出现 ≥2 次的实义术语必须全部进表**（领域名词、方法名、指标名、专有缩写），不允许只列几个示例。
2. 一词多义按上下文定一种，其余写入 `rejected_variants`；品牌/机构/基因/蛋白/软件/变量 `do_not_translate`。
3. 写 `/app/work/glossary.json`，字段：`source_term, target_term, domain, first_seen, rejected_variants, do_not_translate, notes`。
4. **翻译时凡术语表中的词，一律用 `target_term`，不得新造译名**；同一术语在标题/摘要/正文/图注/结论必须同译。

**完成标志**：术语表已建，每个术语有唯一译名；后续翻译只用表内译名。

### 第 3 步 · 逐段翻译（批量，禁止总结）

1. 按 `source.json` 顺序，**5–10 段一批**放进同一请求，携带章节标题 + 术语表 + 相邻段要点。
2. **翻译范围 = `source.json` 的全部段落 + 全部图注/表头/公式/参考文献条目**，禁止自行缩小范围（如只译摘要/正文而跳过图注表头）；若预算紧张，**减少每段润色，而不是减少段落数**。
3. **每一段都必须翻译**，输出：`原文 + 译文 + 页码 + 术语依据 + 不确定标记`。
4. 每段译文严格保留：
   - 数字单位照抄（不换算不改写）；正负号、百分号、统计量、p 值不变；
   - 否定/限定逐字核对（not/no/only/except/unless/absent 不漏"不/仅/除…外"）；
   - 因果/让步/转折方向强度不变（because/therefore/however/although/whereas/unless）；
   - 指代明确（代词必要时补先行词）；
   - 公式、变量、文献标记 `[n]`、`(Author, 2024)`、脚注编号原样保留。
5. 写 `/app/work/bilingual.json`：`{"segments":[{id, section, paragraph_no, page, block_id, source, translation, evidence:[{page,block_id,quote}], translation_basis, uncertain}]}`，其中 `quote` 为原文短引（≤60 字，逐字来自 source，用于回链）。

**完成标志**：`bilingual.json` 的段数 == `source.json` 段数；**任何一段缺失都必须回译补齐后才能进入第 4 步**。

### 第 4 步 · 核验（机器 + 语义）

1. 机器核验（确定性，不占模型请求）：
   ```bash
   python3 /skills/weekly-skill/scripts/check_translation.py \
     --parse /app/work/parse_output.json --bilingual /app/work/bilingual.json \
     --glossary /app/work/glossary.json --out /app/work/verification.json
   ```
   产出术语一致率与段落完整率（missing/duplicated）。**有 missing 必须补译**。
2. 语义核验：把全篇含否定/限定/比较级/因果让步/数字单位的句子**逐一列出（原文+译文）**，逐句确认未变义；公式与文献标记逐处核对；结果写进 `verification.relation_accuracy` 的对应列表（**不得为空列表**）。
3. 译不准处写入 `uncertainty`，不静默。

**完成标志**：`verification.json` 通过（术语无漂移、段数对齐）；关系抽查无变义。

### 第 5 步 · 组装 + 机械校验

1. **先把 `/app/output/result.json` 写入磁盘**（哪怕暂时 `status=partial`，也绝不让该文件缺失），再逐步完善；若时间/预算不足，宁可字段少、也要文件在。
2. 写 `/app/output/bilingual.md`（双语对照可编辑稿）、`/app/output/translation.md`（完整中文译稿）与 `/app/output/glossary.md`（术语表）。
3. 尽量通过机械校验再结束：
   ```bash
   python3 /skills/weekly-skill/scripts/validate_result.py /app/output/result.json
   ```
   若校验失败且来不及修复，**保留 result.json 并标 `status=partial` + `status_reason` 说明缺口**，禁止删除或重写为空。

**完成标志**：`result.json` 已写入磁盘且含 case_id + 双语段 + 术语表 + 核验 + 证据；output_contract 字段尽量回填；完整译稿/双语稿已写入 `translation.md` / `bilingual.md`（与 result.json 分离，避免污染结果结构）。

## 3. 输出契约（result.json）

```json
{
  "case_id": "…",
  "status": "success | partial | failed | refused",
  "status_reason": "异常原因或 null",
  "output_contract_keys": ["…case.json 给的字段名…"],
  "results": { "…output_contract 字段…": { "value": "…", "evidence": [{"page":3,"block_id":12,"quote":"…","source":"pdf-text-tool"}] } },
  "segments": [
    { "id": "S1.2", "section": "Abstract", "paragraph_no": 2, "page": 1, "block_id": 3,
      "source": "原文（逐字来自工具）", "translation": "译文",
      "evidence": [{"page":1,"block_id":3,"quote":"…","source":"pdf-text-tool"}],
      "translation_basis": "术语「X」→「Y」（术语表）", "uncertain": false }
  ],
  "terminology_table": [
    { "source_term": "…", "target_term": "…", "domain": "…", "first_seen": "S1.2",
      "rejected_variants": ["…"], "do_not_translate": false, "notes": "…" }
  ],
  "verification": {
    "terminology_consistency": { "checked": true, "issues": [] },
    "paragraph_completeness": { "source_count": 0, "translated_count": 0, "missing": [], "duplicated": [] },
    "relation_accuracy": { "numbers_units": [], "negation_quantifiers": [], "causal_concessive": [], "formula_citation": [], "issues": [] }
  },
  "evidence": [ { "source": "pdf-text-tool", "page": 3, "bbox": [0,0,0,0], "block_id": 12 } ],
  "uncertainty": { "not_reported": [], "cannot_judge": [], "conflicts": [] },
  "change_record": [ { "step": "…", "detail": "…" } ],
  "qa": {}
}
```

规则：case.json 给了 `output_contract` 字段名 → **逐字段回填到 `results`（每个字段给 `value`+`evidence`）**；没给 → 用上表。回填时：标题/摘要/正文/图注/术语表这些翻译结果，**同时保证能从 `results` 和 `segments` 两处读到**（`results` 供 output_contract 校验，`segments` 供双语对照与回链）。`status` 诚实；译不准处进 `uncertainty` 或段内 `uncertain`。

## 4. 异常处理（简表）

| 情形 | 处置 |
|---|---|
| 加密 PDF | `status=refused`，注明缺密码，不尝试破解 |
| 扫描件/无文字层 | OCR 兜底，标 `ocr` 来源与低置信度 |
| 公式/表格为图片 | 保留原文图片引用与编号，标"图片形式" |
| 参考文献无法解析 | 原样保留条目与编号，标"未解析"，不虚构 |
| 原文残缺/语言混杂 | 残缺标 `missing_source`；混杂按原文语言逐段处理并记录 |
| 材料缺失/路径无效 | 在 `/input/` 下查找；仍缺失 `status=refused` |

## 5. 完成自查（提交前逐项打勾）

- [ ] 全文段落有稳定 id，段数与原文一一对应，无漏无重；标题/摘要/图注/表头/公式/文献已逐项核对覆盖
- [ ] 术语表覆盖全篇反复出现的实义术语，译名统一，弃用译法已列
- [ ] 数字/单位/公式/文献标记/否定/限定/因果让步已逐句核验（列表非空）
- [ ] 每段译文有原文定位 + 原文短引(quote) + 译法依据，不确定处已标注
- [ ] 完整中文译稿与双语对照稿已写入 `translation.md` / `bilingual.md`（不进 result.json）
- [ ] `validate_result.py` 通过；case_id + output_contract 字段齐全

## 6. 参考文件（按需读，勿一次加载全部）

`references/glossary-format.md`、`references/segmentation-and-alignment.md`、`references/verification-checklist.md`、`templates/result-template.json`、`examples/minimal-call-example.md`（示例，非正式结果）。
