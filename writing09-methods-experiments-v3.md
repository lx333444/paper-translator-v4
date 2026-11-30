---
name: methods-experiments-writing
description: 依据科研材料（代码、配置文件、实验日志、数据说明、论文、实验记录）撰写、补全或校对学术论文/报告/学位论文的“方法与实验”章节，覆盖方法步骤、实验设置、参数与来源、数据集与划分、对照实验、可复现性与限制条件六类要素，并对事实、数字、引用保留可回溯的来源定位。适用于“从材料抽取要素—对齐正文—发现缺口并追问”的章节写作、改写与复核场景。Use when writing or revising a Methods / Experiments / Experimental Setup section from source materials (code, config files, logs, data descriptions, papers), or auditing such a section for completeness, accuracy, source traceability and reproducibility.
---

# 方法与实验章节写作（自包含版 · v3 · 单文件即可用）

> 版本：v3（填空模板 + 只强制写 2 个文件）。历史：v1 证据先行 6 步（61 分）、v2 章节蓝图+金标准示例（64.67 分）。

把科研材料整理成**完整、准确、可复现**的方法与实验章节。做法：**先读材料，再照着下面的"正文模板"逐节填空，最后写 result.json**。填空原则只有一条：**材料里有的全写、并标来源；材料里没有的写"未提供"，绝不编数。**

## 铁律（五条）

1. 只写材料里可查证的事实；文件名、目录名、标签都不是内容，必须读文件。
2. 数字、参数、版本、指标，材料没有就写"未提供"，绝不编；但先读全材料再下"缺失"结论。
3. 每个数字/版本/指标后标 `[来源文件:行/表/图]`。
4. 尽早写 `/app/output/result.json`（`case_id` + `output_contract` 全字段），完成后更新；没写完就 `status=partial`。
5. 用写文件工具真正落盘到 `/app/output/`。

## 执行步骤（就三步）

### ① 读
读 `/input/case.json`（并在 `/input/`、`/app/`、当前目录找 `task.md`），记下：`case_id`、任务类型（生成/改写/校对/结构化）、`output_contract` 的每个字段、材料路径。然后**把每个材料文件逐行/逐节完整读一遍**（不跳读；PDF 用 pdf-text-tool，扫描件用 ocr-tool），边读边记事实+来源；读完再填空，不要凭文件名猜内容。

### ② 写（照模板填空，逐节填满）
**把下面的"正文模板"整段复制到 `manuscript.md`，然后逐节填写，六个小节标题一个都不许删、一个都不许空。** 若 case 要求 LaTeX/Word，把同样结构转成对应格式，小节与内容不变。

> 填空深度要求：每节除表格外还要有 3–5 句解释性正文；参数表**逐条列出材料中每一个参数**（一行一个，不合并、不省略）；正文每个数字后标 `[来源]`。

**正文模板（复制后填写）：**

```
## 方法与实验

### 1 方法步骤
（填写：把材料中体现的所有操作整理成有序步骤 1..N，写全不遗漏，至少 3 步；每步写清 输入→操作→输出→判断条件，每步末尾标 [来源文件:行]）

### 2 实验设置
（训练/验证/测试分开三段写；每段逐项写【硬件 / 软件版本 / 运行环境 / 随机种子 / 重复次数 / 停止条件】，材料缺哪项就写"该项未提供"；每个数字标 [来源]；禁止把训练条件写成测试条件）

### 3 参数与来源
| 参数 | 取值 | 作用对象 | 来源 |
|-|-|-|-|
|（逐条列出材料中每一个参数，一行一个；无来源写"未提供"）|

### 4 数据集与划分
（写名称/版本/规模/预处理/划分比例与随机方式/各子集用途；版本不明写"版本未标注"；标 [来源]）

### 5 对照实验
（写基线名称/版本/对照条件是否同预算/评价指标/统计方式；标 [来源]）

### 6 可复现性与限制
（写复现清单：代码版本/环境/种子/命令/数据获取方式；限制落到具体失效场景；标 [来源]）
```

**任务变体**：改写→在 result.json 的 `change_record` 记"原文→改稿"逐处差异与理由；校对→`change_record` 逐条列"问题+位置+建议"，不擅自大改；结构化→把结构化产物写独立文件（如 `tables.md`），result.json 用路径引用。

### ③ 交（只强制写 2 个文件，其余并入 result.json）
1. 写 `manuscript.md`（或题目指定的 .tex/.docx）：成稿正文，六小节填满。
2. 写 `result.json`：`case_id` + `output_contract` 全字段 + 默认字段，并把成稿全文内联进 `manuscript` 字段。**来源台账、待确认、缺口、修改记录分别写进 `facts_and_sources`、`human_confirm`、`gaps`、`change_record` 字段**，不必再单独写 evidence.md / questions.md / changes.md。
3. 成稿为 LaTeX/Office/图时渲染 PDF/PNG 预览，路径写进 `preview_path`。

## 填充范例（示意，体会"填满"的深度；禁止照抄其中的 CIFAR/ResNet 等内容）

```markdown
## 方法与实验

### 1 方法步骤
(1) 读取 IMDB 影评并按样本 ID 去重，重复率>1% 即告警 [src/prep.py:12]；(2) 转小写、去 URL 后用 BERT 分词，截断到 256 词元 [configs/prep.yaml:3]；(3) 按 8:1:1 分层随机划分训练/验证/测试，seed=42 [configs/prep.yaml:7]；(4) 用 TextCNN 训练，学习率 1e-4、批大小 64、早停耐心 5 轮 [configs/train.yaml:9]。

### 2 实验设置
训练与验证在 4×A100-80GB、PyTorch 2.1.0、CUDA 12.1 上进行，种子 42，每组重复 3 次，验证连续 5 轮无提升即早停 [configs/train.yaml:5]。测试用同环境、固定种子、单次评测。

### 3 参数与来源
| 参数 | 取值 | 作用对象 | 来源 |
|-|-|-|-|
| learning_rate | 1e-4 | 优化器 | configs/train.yaml:9 |
| batch_size | 64 | 训练/验证 | configs/train.yaml:11 |
| dropout | 未提供 | 全连接层 | — |

### 4 数据集与划分
使用 IMDB 2024-06 快照，共 50000 条（训练 40000/验证 5000/测试 5000），二分类 [data/README.md:3]。按 8:1:1 分层、seed=42 划分 [configs/prep.yaml:7]。

### 5 对照实验
与 BiLSTM（隐藏 128、双向，baselines/bilstm.py）比较，同数据、同预算，报告 3 次种子的 test_acc 均值±标准差 [baselines/README.md:2]。

### 6 可复现性与限制
复现命令 bash run.sh train [run.sh:1]；代码 commit 未提供、待确认。限制：仅验证 IMDB 英文二分类，超过 256 词元被截断，更长文本不适用。
```

## result.json 模板（以 case.json 的 output_contract 为准，并叠加下面字段）

```json
{
  "case_id": "…",
  "status": "success|partial|failed",
  "output": {"manuscript_path": "manuscript.md", "manuscript": "【成稿全文内联到这里】", "format": "markdown", "language": "zh", "preview_path": null},
  "facts_and_sources": [{"claim":"…","kind":"数字|术语|引用|图表|论断","value":"…","source":"文件:行","status":"verified|unverified|conflict"}],
  "six_elements_coverage": {
    "steps": {"covered": true, "source": "…"},
    "setup": {"covered": true, "source": "…"},
    "parameters": {"covered": true, "source": "…"},
    "datasets": {"covered": true, "source": "…"},
    "baselines": {"covered": true, "source": "…"},
    "reproducibility_limits": {"covered": true, "source": "…"}
  },
  "gaps": [], "conflicts": [], "human_confirm": [], "change_record": [],
  "uncertainty": "材料不足/冲突/无来源的具体说明",
  "limits": "具体失效场景与适用范围"
}
```

## 异常处理

| 情形 | 处置 |
|-|-|
| 材料缺失/打不开 | 该要素记 unverified、正文写"无法读取 X"，其余照常，status=partial |
| 参数无来源/版本不明 | 写"未提供/未标注"，列入 human_confirm |
| 配置与日志冲突 | 两处并记、标 conflict，列入 human_confirm |
| output_contract 缺失 | 用上面默认字段 |
| 工具失败/权限不足 | 记录原因，产出能产出的部分，status=partial/failed |

## 交付前自查（逐项"数一数"，不满足就回去补）

1. **数小节**：`manuscript.md` 里有 1～6 六个小节标题吗？缺哪个补哪个，一个不能少。
2. **数参数**：参数表行数 ≥ 材料里出现的参数个数吗？少了就继续补行。
3. **数来源**：正文每个数字/版本/指标后面都有 `[来源]` 吗？没有的补上，或改成"未提供"。
4. **查编数**：正文里有没有台账里查不到的数字？有就删掉或改"未提供"。
5. **查缺口**：`result.json` 的 `human_confirm`/`gaps` 是否列了所有"未提供/冲突"项？`case_id` 和 `output_contract` 字段是否都填了？
6. **查限制**：限制是不是具体失效场景（而非"仍需研究"）？
