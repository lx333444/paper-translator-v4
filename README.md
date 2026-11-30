# paper-translator — 科研文献翻译 Skill：使用与方法说明

## 1. 用途与定位

把一篇真实科研论文（或明确段落区间）**逐段、完整**翻译成可复核的双语对照结果，重点解决
基础 Agent 的四类失败，即评分四问：

| 四问 | 落实手段 | 可验证证据 |
|---|---|---|
| 术语稳 | 先建术语表锁定译名，翻译只用表内译名，弃用译法显式记录 | `check_translation.py` 机器统计术语一致率 |
| 段落全 | 工具抽取全文段落+坐标阅读顺序，逐段翻译，段号对齐 | `check_translation.py` 报 source_count==translated_count、missing/duplicated |
| 关系准 | 数字单位/否定限定/因果让步/公式变量/文献编号逐项保留规则 | `verification.relation_accuracy` 逐项结论 |
| 可核验 | 每段带 page/block_id + 原文短引 + 译法依据 | `validate_result.py` 机械校验锚点定位 |

核心原则：**文字与坐标来自确定性工具，术语与段落核验用确定性脚本，语义翻译才交给 LLM**，
从而相对"纯 LLM 看着 PDF 凭印象翻译"获得可验证的质量与效率增益。

## 2. 输入输出

- **输入**：`/input/case.json`（case_id、材料路径、源/目标语言、范围、output_contract）、
  `/input/task.md`、材料 PDF。
- **输出**：`/app/output/result.json`（case_id + status + results + segments 双语段 +
  terminology_table + verification + evidence + uncertainty + change_record）、
  `translation.md`（完整中文译稿）、`bilingual.md`（双语对照稿）、`glossary.md`（术语表）、
  `qa.json`（自检）。

## 3. 调用方式（运行期 5 步）

```text
第1步 抽取原文(source.json) → 第2步 建术语表(glossary.json) → 第3步 逐段翻译(bilingual.json)
→ 第4步 核验(verification.json) → 第5步 组装 result.json + 机械校验
```

**主路径（平台工具，保证可用）**：`pdf-text-tool` 取文字+坐标、`pdf-render-tool` 渲染、
`ocr-tool` 处理扫描页。

**确定性脚本（有 python 时，加速与证据）**：

```bash
SKILL_DIR="/skills/weekly-skill"
PDF="/input/material/paper.pdf"

python3 "$SKILL_DIR/scripts/parse_pdf.py" "$PDF" --out-dir /app/work          # 抽取
python3 "$SKILL_DIR/scripts/check_translation.py" \
  --parse /app/work/parse_output.json --bilingual /app/work/bilingual.json \
  --glossary /app/work/glossary.json --out /app/work/verification.json        # 核验
python3 "$SKILL_DIR/scripts/validate_result.py" /app/output/result.json       # 机械校验
```

> `parse_pdf.py` 依赖 pdfplumber/PyMuPDF/pdftotext，缺依赖自动退化；`check_translation.py`
> 与 `validate_result.py` 只用标准库，保证可运行。脚本缺依赖时不阻塞，走平台工具路径即可。

## 4. 关键方法

| 阶段 | 方法 |
|---|---|
| 抽取 | 词→行→块聚类；坐标双栏检测与阅读顺序；页眉页脚分离；每块 page/block_id/bbox 锚点 |
| 术语 | 先建表锁定；一词一译；弃用译法记录；翻译请求内嵌术语表；机器统计一致率 |
| 翻译 | 语义边界切分、批量续译；数字单位/否定限定/因果让步/公式文献逐项保留 |
| 核验 | 术语一致性+段落完整性（确定性）；关系准确性（模型抽查+清单） |

## 5. 异常处理

加密 PDF → `refused`；扫描件 → OCR 兜底并标来源；公式/表格为图片 → 保留编号标"图片形式"；
参考文献无法解析 → 原样保留标"未解析"；原文残缺 → `missing_source`；材料缺失 → `refused`。
详见 `SKILL.md` §4。

## 6. 限制

- 不是完整翻译系统：不做术语库联网检索、不做母语级润色；
- 扫描件/图片公式/不可解析文献只"保留+标注"，不猜测补造；
- 学科术语最终以目标领域规范为准，本 Skill 保证全篇一致与可回看。

## 7. 价值边界（相对纯 LLM 直译，为何更准/更全/可验证）

| 维度 | 纯 LLM 直译（基础 Agent） | 本 Skill |
|---|---|---|
| 术语 | 译名随上下文漂移，无记录 | 先建表锁定、全篇同译、弃用译法留痕、机器统计一致率 |
| 完整性 | 长文易漏段、跨栏错位 | 段号与原文一一对应、`source_count==translated_count` 机器核验、缺失必须回译 |
| 关系 | 数字/单位/否定/文献编号易丢易改 | 逐句列出核验清单，规则前置 |
| 可核验 | 无定位，无法回看 | 每段 page/block_id + 原文短引 + 译法依据 |

边界：本 Skill 不追求"母语级润色"，只保证**全、稳、准、可回看**这四件机器可判的事；超出这四件（如学科译名权威性）需人工裁定。

## 8. 文件清单

```text
SKILL.md                                  Skill 本体（铁律 + 5 步工作流 + 输出契约）
README.md                                 本说明
requirements.txt                          可选 Python 依赖（缺依赖自动退化）
scripts/parse_pdf.py                      确定性 PDF 解析（阅读顺序/结构/锚点）
scripts/ocr_pages.py                      扫描页 OCR 兜底
scripts/check_translation.py              术语一致性 + 段落完整性核验
scripts/build_result.py                   组装 result.json / preview / qa
scripts/validate_result.py                result.json 机械校验（提交前必过）
references/*.md                           术语表/分段对齐/核验清单规则
templates/result-template.json             result.json 空白模板
examples/minimal-call-example.md          最小调用示例（标注为示例）
LICENSE / GITHUB_URL.txt                   开源与提交元信息
```

所有资源为 UTF-8 文本，无外部依赖，无个人文件路径，无符号链接。
