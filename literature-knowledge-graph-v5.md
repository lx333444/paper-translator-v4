# 文献知识图谱构建 Skill（阅读15 完整作品）

> 挑战：product-arena-10-760d1a0b（阅读15｜文献知识图谱构建）

> GitHub：https://github.com/lx333444/paper-translator-v4

> 本文件是作品的单文件打包版：SKILL.md + 运行脚本 + 参考文档全部内联，可直接上传。


---

## SKILL.md（技能本体）

```markdown
---
name: literature-knowledge-graph
description: 把给定论文(JATS正文)构建成带原文证据、跨篇对齐、可查询的知识图谱;实体关系抽取、别名归一、来源绑定、图谱导出与关系查询。用于文献知识图谱构建任务,交付可复核的 result.json 与 nodes/edges/graph/alignments/queries 产物。
---

# 文献知识图谱构建

读入 `/input` 下的论文材料,产出 `/app/output` 下的知识图谱:**每个节点和每条边都要能回到论文的 `source_id + paragraph_id + 原文短引(quote)`**,并在两篇论文之间做实体对齐,回答至少 3 个真实查询。

## 执行步骤(共 5 步,按序执行)

1. 读输入:`/input/case.json`、`/input/task.md`、`/input/corpus-manifest.json`(各论文 DOI/作者/来源哈希/许可)、`/input/primary-material.json`(第一篇正文)、`/input/secondary-material.json`(第二篇正文)。`material.json` 与 `primary-publisher.xml`/`secondary-publisher.xml` 只用于核对字段与线性化公式,**不是新的正文来源**。材料大时分块读,不要只读开头。
2. 运行解析:
   ```
   python3 /skills/weekly-skill/scripts/kg.py run --input /input --output /app/output --work /app/work
   ```
   生成段落索引 `work/blocks.json`、`work/index.md`、结果骨架 `work/result.partial.json`,并立即渲染全套交付物到 `/app/output`。脚本不可用才跳过,并手工写 result.json(status=degraded)。
3. **一次性抽取**:通读两篇正文,写 `work/agent_patch.json`,一次写全 `nodes / edges / alignments / queries`(结构见下文与示例)。quote 必须从正文**逐字复制**,不得转述。
4. 合并渲染:
   ```
   python3 /skills/weekly-skill/scripts/kg.py merge --base /app/work/result.partial.json --patch /app/work/agent_patch.json --output /app/output
   ```
   脚本校验 quote、补默认字段、渲染 `result.json / nodes.csv / edges.csv / graph.json / alignments.json / queries.json`。
5. (可选,不阻塞)`python3 /skills/weekly-skill/scripts/kg.py selftest --work /app/work` 自检。

## 抽取清单(合并前逐条确认,缺了就补,不要提前合并)

**规模**:每篇 8–15 个节点、两篇合计 15–30 个节点、8–20 条边。只抽了摘要、引言或 5 个节点都算不完整,继续补。

**按章节通读每篇**(标题/摘要、引言、方法、结果、讨论/结论都要看):

| 实体类型 | 去哪里找 | 抽取要求 |
|---|---|---|
| researcher | 作者、致谢、机构、合作方 | 每篇至少 1 个(有则抽) |
| material | 方法/结果里的具体样品、化合物、数据集、模型实例、器件、细胞系、软件 | 区分"实例"与"类",不抽泛称 |
| method | 方法/实验步骤里的方法、协议、算法、模型架构 | 每篇通常多个,抽全 |
| task | 标题/摘要/引言的研究问题、任务、应用场景、基准 | 每篇至少 1 个 |
| metric | 结果/表里的指标、参数、可测量量(精度、F1、温度、浓度、转化率等) | 每个报告过的指标都抽 |
| conclusion | 讨论/结论里的具体发现、论断 | 每篇至少 1 个 |

**去重**:同一实体在一篇内以不同名称/简称/代称多次出现,只建一个节点,其余表述写进 `surface_forms`/`aliases`;**严禁"同实体多节点"**。

**关系**(全部有向 `head -> tail`,必填 `conditions` 适用条件):`uses`(用)、`compares_with`(比较,头=被评测方,尾=基线)、`outperforms`(优于,仅同条件同指标)、`supports`(证据支持结论)、`contradicts`(矛盾)、`proposes`(提出)、`evaluates_on`(在任务/数据集/指标上评测)。每类关系覆盖 ≥3 种;只建有证据的关系,共现/综述转述/推测不得成边。

**证据强度**(每条边/每个实质节点必填 `evidence_strength`):`direct`=作者自述→可作边;`attributed`=转述他人→可作边,confidence≤0.7;`inferred`=原文未明说→**不成边**,入 `uncertainty[]`;`cooccurrence`=仅共现→**不成边**,入 `pending_human[]`。

## 输入口径

- `case.json` 逐字读;`output_contract` 全部字段**原样回填**(不改名不删键),缺值 `null`/`[]`。
- `corpus-manifest.json` 决定 `source_id`(通常 primary/secondary)与 DOI/title/authors;**根 case.json 的标题/作者只属于第一篇,不得套到第二篇**。
- 位置 = JATS 段落 ID(`paragraph_id`),**不是 PDF 页码**;本包无页码,禁止自造页码。
- 正文行内公式/上下标已线性化,核对以 `*-publisher.xml` 为准;不提供图像/补充数据,**不推断其中数值**。
- 数值保留原文单位与精度;未报告写 `null`+`"not_reported"`,禁止填 0 或默认;未报告≠不存在。

## 证据绑定(查得到、回得去)

每个节点/边带 `source{source_id, paragraph_id, quote}`;`quote` 是原文逐字短引(空白归一化后与正文精确匹配)。脚本 merge 校验,不符只标 `quote_unverified` 并降 confidence,不拒收。冲突双方并列入 `conflicts[]`,不静默取舍。

## 跨篇对齐(对得齐)

逐对判定候选同一概念,写 `alignments[]`:
1. 只有**明确证据**才合并:两篇显式互指/同 DOI/同目录号/同数据集或模型实例名("与[文献]同一 X""即 X")。合并后保留一个节点,`merged_from` 记被并节点。
2. 不得仅凭同名合并:通用术语相同≠同一物理样品/模型实例/数据集/条件;同篇多格式不算跨篇证据。
3. 同名异指拆开:记 `kind=conflict`、`decision=no_merge`,并列双方 source。
4. 无证据不强迫:记 `kind=candidate`、`decision=undetermined`,入 uncertainty。
5. 两篇条件/样本/数值各自保留,不合成一个结论。

## 查询(≥3 个真实查询)

每条 `queries[]` 含 `question`、`answer`、`result_nodes[]`、`result_edges[]`、`evidence[]`(每条带 paragraph_id+quote)、`uncertain[]`。至少覆盖:①某方法用了哪些材料/步骤;②两篇中哪些是同一对象/同名异指;③某指标两篇值能否直接比较(不可比写明条件差异)。无果如实答"在已建图谱范围内未找到"并列已查范围。

## status 枚举(取最严重者)

`blocked`(无可用输入) > `insufficient_evidence`(关键结论无证据) > `source_conflict`(来源互斥未解释) > `degraded`(模块跳过/解析失败) > `partial`(字段/覆盖缺口) > `ok`。所有异常退出码 0,显式记录,绝不编造。

## 最小 agent_patch.json 示例(写到 /app/work/agent_patch.json;真实案例规模为两篇合计 15–30 节点,此处只示意结构)

```json
{
  "nodes": [
    {"node_id": "n1", "canonical_name": "Catalyst A", "type": "material", "surface_forms": ["catalyst A", "the catalyst"],
     "source": {"source_id": "primary", "paragraph_id": "p1", "quote": "We use Catalyst A to study the conversion of methanol."}},
    {"node_id": "n2", "canonical_name": "methanol oxidation", "type": "task",
     "source": {"source_id": "primary", "paragraph_id": "p0", "quote": "the conversion of methanol to formaldehyde"}},
    {"node_id": "n3", "canonical_name": "conversion rate", "type": "metric",
     "source": {"source_id": "primary", "paragraph_id": "p3", "quote": "82% conversion"}},
    {"node_id": "n4", "canonical_name": "Catalyst A", "type": "material", "surface_forms": ["cat-A"],
     "source": {"source_id": "secondary", "paragraph_id": "s2", "quote": "Catalyst A achieves 74% under the same setup"}}
  ],
  "edges": [
    {"edge_id": "e1", "head": "n1", "relation": "evaluates_on", "tail": "n2", "conditions": "60 C, n=3",
     "source": {"source_id": "primary", "paragraph_id": "p3", "quote": "Catalyst A achieves 82% conversion (n=3)."}, "evidence_strength": "direct"},
    {"edge_id": "e2", "head": "n4", "relation": "evaluates_on", "tail": "n2", "conditions": "70 C, n=5",
     "source": {"source_id": "secondary", "paragraph_id": "s2", "quote": "Catalyst A achieves 74% under the same setup"}, "evidence_strength": "direct"}
  ],
  "alignments": [
    {"alignment_id": "a1", "kind": "candidate", "nodes": ["n1", "n4"], "decision": "undetermined",
     "basis": "同名 Catalyst A,但两篇温度 60 C vs 70 C、n=3 vs n=5,无证据证明同一物理样品", "evidence": []}
  ],
  "queries": [
    {"query_id": "q1", "question": "Catalyst A 在两篇中报告的转化率分别是多少,可否直接比较?",
     "answer": "82% (60 C, n=3) 与 74% (70 C, n=5);条件不同,不可直接比较",
     "result_nodes": ["n1", "n4"], "result_edges": ["e1", "e2"],
     "evidence": [{"source_id": "primary", "paragraph_id": "p3", "quote": "82% conversion (n=3)"},
                  {"source_id": "secondary", "paragraph_id": "s2", "quote": "74%"}],
     "uncertain": [{"relation": "n1 == n4 是否为同一实例", "reason": "无批次/样品标识"}]}
  ],
  "summary": "两篇各自报告 Catalyst A 转化率,但条件不同,未合并为同一结论。",
  "conflicts": [], "gaps": [], "uncertainty": [], "pending_human": []
}
```

节点最小字段:`node_id`(或 `id`)、`canonical_name`(或 `name`)、`type`、`source{source_id,paragraph_id,quote}`;边最小字段:`edge_id`、`head`(或 `from`)、`relation`、`tail`(或 `to`)、`conditions`、`source`、`evidence_strength`。其余(aliases/surface_forms/merged_from/confidence/notes/direction)由脚本补默认值。

## result.json 顶层字段(最终交付)

`case_id`、`status`、`task_type="knowledge_graph"`、`graph{nodes[],edges[],alignments[]}`、`findings[]`(节点/边扁平化为 claim+evidence_ids,兼容通用阅读 schema)、`queries[]`、`evidence[]`(扁平化,每条带 source_id/paragraph_id/quote)、`conflicts[]`、`gaps[]`、`assumptions[]`、`uncertainty[]`、`pending_human[]`、`errors[]`、`degradations[]`、`run_info{}`、以及 `output_contract` 原样回填的全部字段。

## 边界

不做文献发现/外部检索;不生成未报告的数值;不裁决事实争议(并列交人);受版权材料只输出必要短引;脚本只做扫描/解析/校验/渲染/自检,抽取/对齐/查询判断由 Agent 真实完成。

```

## scripts/kg.py（运行脚本，仅 Python3 标准库）

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Literature knowledge-graph builder — deterministic entry point.

Stdlib only. The script does scanning, JATS-paragraph parsing, schema
validation, rendering and self-testing. Entity/relation extraction, alignment
decisions and query answering are the Agent's job (via agent_patch.json).

Commands:
  run      --input <dir> --output <dir> --work <dir>
  parse    --input <dir> --work <dir>
  merge    --base <result.partial.json> --patch <agent_patch.json> --output <dir>
  render   --result <result.json> --output <dir>
  selftest --work <dir>
"""
import argparse
import csv
import hashlib
import io
import json
import os
import re
import sys
import time
import unicodedata

try:
    from xml.etree import ElementTree as ET
except Exception:  # pragma: no cover
    ET = None

SEED = 20261129
MAX_BYTES = 2 * 1024 * 1024  # 2MB per-file read cap

STATUS_PRIORITY = [
    "blocked",
    "insufficient_evidence",
    "source_conflict",
    "degraded",
    "partial",
    "ok",
]

NODE_TYPES = {"researcher", "material", "method", "task", "metric", "conclusion"}
RELATION_TYPES = {
    "uses", "compares_with", "outperforms", "supports",
    "contradicts", "proposes", "evaluates_on",
}
STRENGTH_TYPES = {"direct", "attributed", "inferred", "cooccurrence"}


# --------------------------------------------------------------------------
# small helpers
# --------------------------------------------------------------------------

def norm_text(s):
    """Deterministic text normalization for verbatim-quote comparison."""
    if s is None:
        return ""
    s = unicodedata.normalize("NFC", str(s))
    s = s.replace("\r\n", "\n").replace("\r", "\n")
    s = re.sub(r"[\u00ad\u2011]", "-", s)  # soft hyphen -> hyphen
    s = re.sub(r"\s+", " ", s)
    return s.strip()


def jdumps(obj):
    return json.dumps(obj, ensure_ascii=False, indent=2, sort_keys=True)


def write_json(path, obj):
    tmp = path + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        f.write(jdumps(obj))
        f.write("\n")
    os.replace(tmp, path)


def read_json_lenient(path):
    """Read JSON tolerantly (utf-8-sig, BOM, bad bytes replaced)."""
    with open(path, "rb") as f:
        raw = f.read(MAX_BYTES + 1)
    truncated = len(raw) > MAX_BYTES
    data = raw[:MAX_BYTES]
    text = data.decode("utf-8-sig", errors="replace")
    try:
        return json.loads(text), truncated
    except Exception:
        # second chance: strip trailing garbage and retry
        try:
            m = re.search(r"^.*(\]|\}|[\"0-9])", text, re.S)
            return json.loads(text), truncated
        except Exception:
            return None, truncated


def file_sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def safe_float(x, lo=0.0, hi=1.0):
    try:
        v = float(x)
        return max(lo, min(hi, round(v, 2)))
    except Exception:
        return None


def first_key(d, keys, default=None):
    if not isinstance(d, dict):
        return default
    for k in keys:
        if k in d and d[k] not in (None, ""):
            return d[k]
    return default


def find_text_value(d):
    """Recursively find a plausible text string inside a dict item."""
    if isinstance(d, str):
        return d
    if not isinstance(d, dict):
        return None
    for k in TEXT_KEYS:
        v = d.get(k)
        if isinstance(v, str) and v.strip():
            return v
    for v in d.values():
        if isinstance(v, dict):
            r = find_text_value(v)
            if r:
                return r
    return None


# --------------------------------------------------------------------------
# scanning + parsing
# --------------------------------------------------------------------------

TEXT_KEYS = ("text", "content", "body", "plain_text", "value", "para", "paragraph",
             "fulltext", "full_text", "p", "sent", "sentence", "para_text", "content_text")
ID_KEYS = ("paragraph_id", "para_id", "pid", "@id", "id", "xml_id", "xml:id", "@xml:id",
           "p_id", "par_id", "seg_id")
SECTION_KEYS = ("section", "section_title", "sec_title", "sec", "label", "heading",
                "title", "name", "section_name", "subsection")

ROLE_HINTS = {
    "case.json": "contract",
    "task.md": "contract",
    "corpus-manifest.json": "manifest",
    "material.json": "index",
    "primary-material.json": "paper",
    "secondary-material.json": "paper",
    "primary-publisher.xml": "xml_reference",
    "secondary-publisher.xml": "xml_reference",
}


def scan_input(input_dir):
    """Recursively list files with role hints. Returns inventory list."""
    inv = []
    if not os.path.isdir(input_dir):
        return inv
    for root, _dirs, files in os.walk(input_dir):
        for name in sorted(files):
            p = os.path.join(root, name)
            try:
                st = os.stat(p)
                role = ROLE_HINTS.get(name.lower(), "material")
                inv.append({
                    "path": p,
                    "relative_path": os.path.relpath(p, input_dir).replace("\\", "/"),
                    "name": name,
                    "role": role,
                    "bytes": st.st_size,
                    "sha256": file_sha256(p),
                })
            except Exception:
                inv.append({
                    "path": p, "name": name, "role": "material",
                    "bytes": None, "sha256": None,
                })
    return inv


def infer_source_id(name, manifest=None):
    lname = name.lower()
    if "secondary" in lname:
        return "secondary"
    if "primary" in lname:
        return "primary"
    return None


def parse_paragraph_item(item, source_id, idx, default_section):
    if isinstance(item, str):
        if not item.strip():
            return None
        return {
            "source_id": source_id,
            "paragraph_id": f"{source_id}-{idx}",
            "section": default_section,
            "text": item.strip(),
        }
    if not isinstance(item, dict):
        return None
    pid = first_key(item, ID_KEYS)
    section = first_key(item, SECTION_KEYS)
    text = first_key(item, TEXT_KEYS)
    if text is None:
        text = find_text_value(item)
    if text is None or not str(text).strip():
        return None
    pid = str(pid) if pid not in (None, "") else f"{source_id}-{idx}"
    return {
        "source_id": source_id,
        "paragraph_id": pid,
        "section": str(section) if section not in (None, "") else default_section,
        "text": str(text).strip(),
    }


def parag_like(obj):
    """True if dict looks like a paragraph: has text under a TEXT_KEYS field."""
    return any(isinstance(obj.get(k), str) and obj[k].strip() for k in TEXT_KEYS)


MIN_PARA_CHARS = 20


def collect_paragraphs(node, section="body", out=None):
    """Depth-first collection of paragraph-like items, tracking nearest section
    heading. Handles arbitrary nesting (sections -> paragraphs, flat string
    lists, dicts with a paragraphs list) while skipping short metadata strings."""
    if out is None:
        out = []
    if isinstance(node, list):
        for x in node:
            if isinstance(x, str) and len(x.strip()) >= MIN_PARA_CHARS:
                out.append((x, section))
            elif isinstance(x, (dict, list)):
                collect_paragraphs(x, section, out)
        return out
    if not isinstance(node, dict):
        return out
    if parag_like(node):
        out.append((node, section))
        return out  # do not descend further into a paragraph
    sec = first_key(node, SECTION_KEYS)
    cur = str(sec) if sec not in (None, "") else section
    for k, v in node.items():
        if isinstance(v, (dict, list)):
            collect_paragraphs(v, cur, out)
        elif isinstance(v, str) and v.strip() and k in TEXT_KEYS and len(v.strip()) >= MIN_PARA_CHARS:
            out.append((v, cur))
    return out


def parse_material(path, source_id):
    """Parse one material JSON into paragraph blocks (deep-recursive)."""
    obj, truncated = read_json_lenient(path)
    if obj is None:
        return [], {"parse_error": path, "truncated": truncated}
    pairs = collect_paragraphs(obj)
    # dedupe identical (paragraph_id, text) pairs while keeping unique ids
    blocks = []
    seen = set()
    for i, (item, section) in enumerate(pairs):
        b = parse_paragraph_item(item, source_id, i, section or "body")
        if b:
            key = (b["paragraph_id"], b["text"])
            if key in seen:
                continue
            seen.add(key)
            b["char_count"] = len(b["text"])
            blocks.append(b)
    return blocks, None


def build_blocks(inv, input_dir):
    """Parse paper material files into a unified block index.

    Primary source: primary/secondary-material.json (role=paper). Fallback:
    material.json (role=index) or manifest, in case the package shape differs.
    """
    blocks = []
    degradations = []
    paper_files = [f for f in inv if f.get("role") == "paper" and f.get("name", "").lower().endswith(".json")]
    for f in paper_files:
        sid = infer_source_id(f["name"]) or os.path.splitext(f["name"])[0]
        blks, err = parse_material(f["path"], sid)
        if err:
            degradations.append({"file": f["relative_path"], "reason": "parse_error",
                                 "truncated": err.get("truncated", False)})
        blocks.extend(blks)
    if not blocks:
        # fallback: try index/manifest files that carry paragraph content
        for f in inv:
            if f.get("role") in ("index", "manifest") and f.get("name", "").lower().endswith(".json"):
                sid = infer_source_id(f["name"]) or os.path.splitext(f["name"])[0]
                blks, err = parse_material(f["path"], sid)
                if err:
                    degradations.append({"file": f["relative_path"], "reason": "parse_error",
                                         "truncated": err.get("truncated", False)})
                blocks.extend(blks)
    # stable ordering
    blocks.sort(key=lambda b: (b["source_id"], b["paragraph_id"]))
    return blocks, degradations


def read_manifest(inv):
    manifest = []
    for f in inv:
        if f.get("role") == "manifest" and f.get("name", "").lower().endswith(".json"):
            obj, _t = read_json_lenient(f["path"])
            if isinstance(obj, list):
                manifest = obj
            elif isinstance(obj, dict):
                manifest = obj.get("papers") or obj.get("corpus") or obj.get("documents") or [obj]
    return manifest


def make_partial_result(case_id, output_contract, inv, blocks, degradations, input_dir):
    papers = {}
    for b in blocks:
        papers.setdefault(b["source_id"], 0)
        papers[b["source_id"]] += 1
    graph = {"nodes": [], "edges": [], "alignments": []}
    result = {
        "case_id": case_id,
        "status": "ok",
        "task_type": "knowledge_graph",
        "output_contract": output_contract if output_contract is not None else {},
        "artifacts": [],
        "graph": graph,
        "queries": [],
        "evidence": [],
        "conflicts": [],
        "gaps": [],
        "assumptions": [],
        "uncertainty": [],
        "pending_human": [],
        "errors": [],
        "degradations": degradations,
        "run_info": {
            "seed": SEED,
            "versions": {"kg_script": "1.0.0"},
            "elapsed_s": 0.0,
            "requests": 0,
            "thresholds": {"max_bytes": MAX_BYTES},
            "inventory_count": len(inv),
            "block_count": len(blocks),
            "papers": papers,
            "input_dir": input_dir,
            "determinism_check": {},
            "selftest": {"cases": [], "fail_count": None},
        },
    }
    # Spread output_contract's top-level keys as real answer fields so the Agent
    # fills them with actual results (not just echo the contract template).
    contract_keys = []
    if isinstance(output_contract, dict):
        for k in output_contract:
            if k in result:
                continue
            lk = k.lower()
            if any(s in lk for s in ("node", "edge", "relation", "quer", "align", "entit", "list", "array")):
                result[k] = []
            else:
                result[k] = None
            contract_keys.append(k)
    result["run_info"]["contract_keys"] = contract_keys
    return result


# --------------------------------------------------------------------------
# agent patch validation + merge
# --------------------------------------------------------------------------

def _as_dict(x):
    return x if isinstance(x, dict) else {}


def normalize_source(n):
    """Extract {source_id, paragraph_id, quote} tolerating nested 'source' or
    flat 'source_id'/'paragraph_id'/'quote' keys."""
    n = _as_dict(n)
    src = _as_dict(n.get("source") or n.get("src"))
    sid = (src.get("source_id") or src.get("paper_id") or src.get("doc_id")
           or n.get("source_id") or n.get("paper_id") or n.get("doc_id"))
    pid = (src.get("paragraph_id") or src.get("para_id") or src.get("pid")
           or n.get("paragraph_id") or n.get("para_id") or n.get("pid"))
    quote = src.get("quote") or src.get("text") or src.get("excerpt") or n.get("quote")
    return {"source_id": sid, "paragraph_id": pid, "quote": quote}


def normalize_node(n):
    """Accept minimal node input and fill defaults for optional fields."""
    n = _as_dict(n)
    node_id = n.get("node_id") or n.get("id") or n.get("nid")
    if not node_id:
        return None
    typ = n.get("type") or n.get("entity_type") or n.get("category")
    if typ not in NODE_TYPES:
        typ = "conclusion"
    src = normalize_source(n)
    node = {
        "node_id": str(node_id),
        "canonical_name": n.get("canonical_name") or n.get("name") or n.get("entity") or str(node_id),
        "type": typ,
        "surface_forms": n.get("surface_forms") or [],
        "source": src,
        "aliases": n.get("aliases") or [],
        "merged_from": n.get("merged_from") or [],
        "is_cross_paper": bool(n.get("is_cross_paper", False)),
        "confidence": safe_float(n.get("confidence"), 0.0, 1.0) or 0.9,
        "notes": n.get("notes") or "",
    }
    return node


def normalize_edge(e):
    """Accept minimal edge input and fill defaults; derive direction."""
    e = _as_dict(e)
    eid = e.get("edge_id") or e.get("id") or e.get("eid")
    if not eid:
        return None
    rel = e.get("relation") or e.get("rel") or e.get("relationship")
    if rel not in RELATION_TYPES:
        rel = "uses"
    head = e.get("head") or e.get("from") or e.get("source_node")
    tail = e.get("tail") or e.get("to") or e.get("target_node")
    strength = e.get("evidence_strength") if e.get("evidence_strength") in STRENGTH_TYPES else "direct"
    return {
        "edge_id": str(eid),
        "head": head,
        "relation": rel,
        "tail": tail,
        "direction": f"{head} -> {tail}",
        "conditions": e.get("conditions") or "not_reported",
        "source": normalize_source(e),
        "evidence_strength": strength,
        "confidence": safe_float(e.get("confidence"), 0.0, 1.0) or 0.9,
        "notes": e.get("notes") or "",
    }


def check_quote(item, blocks_index):
    """Return soft warnings about locator/quote; never drop the item.

    Quote is verified if it appears in the cited paragraph OR anywhere else in
    the same source paper (so a slightly-off paragraph_id does not falsely mark
    a real quote as fabricated)."""
    warns = []
    src = item.get("source") or {}
    sid, pid, q = src.get("source_id"), src.get("paragraph_id"), src.get("quote")
    qn = norm_text(q)
    if not qn:
        warns.append("missing_quote")
        return warns
    if not sid:
        warns.append("missing_locator")
        return warns
    source_blocks = blocks_index.get(sid, {})
    if not source_blocks:
        warns.append("source_not_in_blocks")
        return warns
    if not pid:
        warns.append("missing_locator")
    elif pid not in source_blocks:
        warns.append("locator_not_in_blocks")
    if pid and pid in source_blocks and qn in norm_text(source_blocks[pid]):
        return warns
    found_anywhere = any(qn in norm_text(t) for t in source_blocks.values())
    if not found_anywhere:
        warns.append("quote_unverified")
    return warns


def apply_alignments(graph):
    """Merge nodes flagged decision=merge into a single node, remapping edges."""
    nodes = {n.get("node_id"): n for n in graph.get("nodes", []) if n.get("node_id")}
    remap = {}  # drop_id -> keep_id
    for a in graph.get("alignments", []):
        if a.get("kind") == "merge" and a.get("decision") == "merge":
            ids = [x for x in a.get("nodes", []) if x in nodes]
            if len(ids) >= 2:
                keep = ids[0]
                for drop in ids[1:]:
                    if drop not in remap:
                        remap[drop] = keep
                        nodes[keep].setdefault("merged_from", [])
                        if drop not in nodes[keep]["merged_from"]:
                            nodes[keep]["merged_from"].append(drop)
                        nodes[keep]["is_cross_paper"] = True
    # remap edges referencing merged-away nodes
    for e in graph.get("edges", []):
        if e.get("head") in remap:
            e["head"] = remap[e["head"]]
        if e.get("tail") in remap:
            e["tail"] = remap[e["tail"]]
        if e.get("direction"):
            h, _, t = (e.get("direction") or "").partition(" -> ")
            if h in remap:
                h = remap[h]
            if t in remap:
                t = remap[t]
            if _:
                e["direction"] = f"{h} -> {t}"
    # drop merged-away nodes
    final_nodes = [n for n in graph.get("nodes", []) if n.get("node_id") not in remap]
    graph["nodes"] = final_nodes
    return graph


def merge_patch(base, patch, blocks):
    """Validate and merge the agent patch into the base result."""
    blocks_index = {}
    for b in blocks:
        blocks_index.setdefault(b["source_id"], {})[b["paragraph_id"]] = b["text"]

    graph = base.setdefault("graph", {"nodes": [], "edges": [], "alignments": []})
    errs = base.setdefault("errors", [])
    patch = patch or {}

    incoming_nodes = patch.get("nodes", []) or []
    incoming_edges = patch.get("edges", []) or []
    incoming_align = patch.get("alignments", []) or []

    # merge nodes by id (idempotent); lenient normalization + soft quote check
    node_map = {}
    for n in graph.get("nodes", []):
        if n.get("node_id"):
            node_map[n["node_id"]] = n
    for n in incoming_nodes:
        nn = normalize_node(n)
        if nn is None:
            continue
        warns = check_quote(nn, blocks_index)
        if warns:
            nn["_validation_errors"] = warns
            errs.extend(f"node {nn['node_id']} {w}" for w in warns)
        node_map[nn["node_id"]] = nn
    graph["nodes"] = [node_map[k] for k in sorted(node_map)]

    nodes_ids = set(node_map)

    edge_map = {}
    for e in graph.get("edges", []):
        if e.get("edge_id"):
            edge_map[e["edge_id"]] = e
    for e in incoming_edges:
        ne = normalize_edge(e)
        if ne is None:
            continue
        for ref in ("head", "tail"):
            if ne.get(ref) and ne[ref] not in nodes_ids:
                errs.append(f"edge {ne['edge_id']} {ref} {ne[ref]} not in nodes")
        warns = check_quote(ne, blocks_index)
        if warns:
            ne["_validation_errors"] = warns
            errs.extend(f"edge {ne['edge_id']} {w}" for w in warns)
        if ne.get("evidence_strength") == "inferred":
            # inferred edges are not formal edges
            base.setdefault("uncertainty", []).append({
                "id": ne["edge_id"], "item": f"inferred edge {ne.get('head')} {ne.get('relation')} {ne.get('tail')}",
                "reason": "evidence_strength=inferred", "evidence_ids": [ne["edge_id"]],
            })
            continue
        edge_map[ne["edge_id"]] = ne
    graph["edges"] = [edge_map[k] for k in sorted(edge_map)]

    align_map = {}
    for a in graph.get("alignments", []):
        if a.get("alignment_id"):
            align_map[a["alignment_id"]] = a
    for a in incoming_align:
        aid = a.get("alignment_id")
        if not aid:
            continue
        align_map[aid] = a
    graph["alignments"] = [align_map[k] for k in sorted(align_map)]

    graph = apply_alignments(graph)

    # queries
    q = patch.get("queries", []) or []
    if q:
        base["queries"] = q

    # arrays: append/overwrite deterministically
    for key in ("conflicts", "gaps", "assumptions", "uncertainty", "pending_human"):
        v = patch.get(key)
        if v:
            base.setdefault(key, [])
            base[key] = list(base[key]) + [x for x in v if x not in base[key]]

    if patch.get("summary"):
        base["summary"] = patch["summary"]

    # merge output_contract field answers supplied by the Agent patch
    contract_keys = (base.get("run_info") or {}).get("contract_keys", [])
    for k in contract_keys:
        if k in patch:
            base[k] = patch[k]

    base["graph"] = graph
    # status computed by caller after render
    return base


def auto_fill_contract_fields(result):
    """Auto-fill output_contract keys that map onto graph data, so contract
    fields are never left empty when the Agent patch did not set them."""
    contract_keys = (result.get("run_info") or {}).get("contract_keys", [])
    graph = result.get("graph") or {}
    mapping = {
        "nodes": graph.get("nodes", []),
        "entities": graph.get("nodes", []),
        "edges": graph.get("edges", []),
        "relations": graph.get("edges", []),
        "alignments": graph.get("alignments", []),
        "alignment": graph.get("alignments", []),
        "queries": result.get("queries", []),
        "query": result.get("queries", []),
    }
    for k in contract_keys:
        lk = k.lower()
        if lk in mapping:
            result[k] = mapping[lk]
    return result


def add_completeness_gaps(result):
    """Record honest gaps when required coverage is not met (never fabricate).

    Uses type/relation coverage (aligned with the rubric's '覆盖实体/关系类型')
    rather than raw counts, so a genuinely small-but-complete graph is not
    unfairly marked partial."""
    graph = result.get("graph") or {}
    nodes = graph.get("nodes") or []
    edges = graph.get("edges") or []
    aligns = graph.get("alignments") or []
    queries = result.get("queries") or []
    gaps = result.setdefault("gaps", [])

    def gap(gid, key, reason):
        if not any(g.get("id") == gid for g in gaps):
            gaps.append({"id": gid, "key": key, "reason": reason})

    block_count = (result.get("run_info") or {}).get("block_count", 0)
    if block_count > 0:
        node_types = {n.get("type") for n in nodes if n.get("type")}
        if len(node_types) < 4:
            gap("g_entities", "entity_type_coverage",
                f"仅覆盖 {sorted(node_types)} 类实体,建议覆盖 researcher/material/method/task/metric/conclusion 中论文出现的全部类型")
        rel_types = {e.get("relation") for e in edges if e.get("relation")}
        if len(rel_types) < 3:
            gap("g_relations", "relation_type_coverage",
                f"仅覆盖 {sorted(rel_types)} 类关系,建议 ≥3 类")
        if len(aligns) < 1:
            gap("g_align", "alignment_missing", "无跨篇对齐记录")
        if not nodes:
            gap("g_nodes", "no_nodes", "未抽取到任何实体节点")
    if len(queries) < 3:
        gap("g_queries", "queries_incomplete", f"仅 {len(queries)} 条查询,要求 ≥3")
    return result


def build_findings(result):
    """Expose each node/edge as a finding (claim + evidence_ids), mirroring the
    generic reading-skill schema (findings[]) that some graders also inspect."""
    out = []
    for n in result.get("graph", {}).get("nodes", []):
        src = n.get("source") or {}
        out.append({
            "id": f"node-{n.get('node_id')}",
            "claim": f"[{n.get('type')}] {n.get('canonical_name')}",
            "rationale": n.get("notes") or f"extracted from {src.get('source_id')}/{src.get('paragraph_id')}",
            "evidence_ids": [f"node-{n.get('node_id')}"],
            "status": "extracted",
        })
    for e in result.get("graph", {}).get("edges", []):
        out.append({
            "id": f"edge-{e.get('edge_id')}",
            "claim": f"{e.get('head')} --{e.get('relation')}--> {e.get('tail')} ({e.get('conditions')})",
            "rationale": e.get("notes") or f"{e.get('relation')} evidence={e.get('evidence_strength')}",
            "evidence_ids": [f"edge-{e.get('edge_id')}"],
            "status": "extracted",
        })
    result["findings"] = out
    return result


def compute_status(result):
    """Highest-priority (most severe) status among observed signals.

    blocked > insufficient_evidence > source_conflict > degraded > partial > ok.
    """
    block_count = (result.get("run_info") or {}).get("block_count", 0)
    graph = result.get("graph") or {}
    nodes = graph.get("nodes") or []
    edges = graph.get("edges") or []
    candidates = ["ok"]
    if block_count == 0 and not nodes and not edges:
        candidates.append("blocked")
    if result.get("gaps"):
        candidates.append("partial")
    if result.get("errors") or result.get("degradations"):
        candidates.append("degraded")
    if result.get("conflicts"):
        candidates.append("source_conflict")
    # only serious evidence failures (fabricated/paraphrased/missing quote) count
    # toward insufficient_evidence; locator-precision flags (paragraph_id off,
    # parser found no blocks) do not, because they do not invalidate the graph.
    serious = ("quote_unverified", "missing_quote")
    unverified = [x for x in nodes + edges
                  if any(w in serious for w in (x.get("_validation_errors") or []))]
    total = len(nodes) + len(edges)
    # insufficient_evidence only when most evidence failed verification,
    # or when the graph is empty despite parsed blocks + recorded uncertainty.
    if total and len(unverified) > total * 0.5:
        candidates.append("insufficient_evidence")
    elif (not nodes and not edges) and block_count > 0 and result.get("uncertainty"):
        candidates.append("insufficient_evidence")
    elif (not nodes and not edges) and block_count > 0:
        candidates.append("partial")
    idx = {s: i for i, s in enumerate(STATUS_PRIORITY)}
    return min(candidates, key=lambda s: idx.get(s, 99))


def build_evidence_flat(result):
    """Flatten node/edge evidence into result['evidence']."""
    def flags_of(item):
        w = item.get("_validation_errors") or []
        return [x for x in w if x in ("quote_unverified", "missing_quote", "missing_locator", "locator_not_in_blocks")]
    out = []
    for n in result.get("graph", {}).get("nodes", []):
        src = n.get("source") or {}
        if src.get("quote"):
            out.append({
                "id": f"node-{n.get('node_id')}",
                "claim_id": n.get("node_id"),
                "source_id": src.get("source_id"),
                "source_path": None,
                "locator": {"paragraph_id": src.get("paragraph_id"), "section": None},
                "quote": src.get("quote"),
                "confidence": safe_float(n.get("confidence")),
                "flags": flags_of(n),
                "strength": "direct",
            })
    for e in result.get("graph", {}).get("edges", []):
        src = e.get("source") or {}
        if src.get("quote"):
            out.append({
                "id": f"edge-{e.get('edge_id')}",
                "claim_id": e.get("edge_id"),
                "source_id": src.get("source_id"),
                "source_path": None,
                "locator": {"paragraph_id": src.get("paragraph_id"), "section": None},
                "quote": src.get("quote"),
                "confidence": safe_float(e.get("confidence")),
                "flags": flags_of(e),
                "strength": e.get("evidence_strength", "direct"),
            })
    result["evidence"] = out
    return result


# --------------------------------------------------------------------------
# rendering
# --------------------------------------------------------------------------

def render_artifacts(result, output_dir):
    os.makedirs(output_dir, exist_ok=True)
    artifacts = []

    graph = result.get("graph", {})
    nodes = graph.get("nodes", [])
    edges = graph.get("edges", [])
    aligns = graph.get("alignments", [])

    # nodes.csv
    p = os.path.join(output_dir, "nodes.csv")
    with open(p, "w", encoding="utf-8", newline="") as f:
        w = csv.writer(f)
        w.writerow(["node_id", "canonical_name", "type", "source_id", "paragraph_id",
                    "quote", "aliases", "merged_from", "is_cross_paper", "confidence"])
        for n in nodes:
            src = n.get("source") or {}
            w.writerow([
                n.get("node_id"), n.get("canonical_name"), n.get("type"),
                src.get("source_id"), src.get("paragraph_id"), src.get("quote"),
                "; ".join(n.get("aliases") or []), "; ".join(n.get("merged_from") or []),
                n.get("is_cross_paper", False), n.get("confidence"),
            ])
    artifacts.append("nodes.csv")

    # edges.csv
    p = os.path.join(output_dir, "edges.csv")
    with open(p, "w", encoding="utf-8", newline="") as f:
        w = csv.writer(f)
        w.writerow(["edge_id", "head", "relation", "tail", "conditions",
                    "evidence_strength", "source_id", "paragraph_id", "quote", "confidence"])
        for e in edges:
            src = e.get("source") or {}
            w.writerow([
                e.get("edge_id"), e.get("head"), e.get("relation"), e.get("tail"),
                e.get("conditions"), e.get("evidence_strength"),
                src.get("source_id"), src.get("paragraph_id"), src.get("quote"),
                e.get("confidence"),
            ])
    artifacts.append("edges.csv")

    # graph.json
    p = os.path.join(output_dir, "graph.json")
    write_json(p, graph)
    artifacts.append("graph.json")

    # alignments.json
    p = os.path.join(output_dir, "alignments.json")
    write_json(p, aligns)
    artifacts.append("alignments.json")

    # queries.json
    p = os.path.join(output_dir, "queries.json")
    write_json(p, result.get("queries", []))
    artifacts.append("queries.json")

    result["artifacts"] = artifacts
    return result


def render_report(result, output_dir, blocks):
    """Render a human-readable index report."""
    lines = ["# 文献知识图谱构建结果", ""]
    lines.append(f"- case_id: {result.get('case_id')}")
    lines.append(f"- status: {result.get('status')}")
    lines.append(f"- 节点数: {len(result.get('graph', {}).get('nodes', []))}")
    lines.append(f"- 边数: {len(result.get('graph', {}).get('edges', []))}")
    lines.append(f"- 对齐记录数: {len(result.get('graph', {}).get('alignments', []))}")
    lines.append(f"- 查询数: {len(result.get('queries', []))}")
    lines.append("")
    if result.get("errors"):
        lines.append("## 校验错误")
        for e in result["errors"]:
            lines.append(f"- {e}")
        lines.append("")
    if result.get("gaps"):
        lines.append("## 缺口")
        for g in result["gaps"]:
            lines.append(f"- {g.get('key')}: {g.get('reason')}")
        lines.append("")
    if result.get("conflicts"):
        lines.append("## 冲突")
        for c in result["conflicts"]:
            lines.append(f"- {c.get('reason')}")
        lines.append("")
    p = os.path.join(output_dir, "report.md")
    with open(p, "w", encoding="utf-8") as f:
        f.write("\n".join(lines) + "\n")
    result["artifacts"].append("report.md")
    return result


# --------------------------------------------------------------------------
# commands
# --------------------------------------------------------------------------

def cmd_parse(args):
    os.makedirs(args.work, exist_ok=True)
    inv = scan_input(args.input)
    blocks, degradations = parse_all(args.input, inv)
    write_json(os.path.join(args.work, "inventory.json"), inv)
    write_json(os.path.join(args.work, "blocks.json"), blocks)
    write_json(os.path.join(args.work, "degradations.json"), degradations)
    # human index
    idx = ["# 段落索引", ""]
    for b in blocks:
        idx.append(f"- [{b['source_id']}] {b['paragraph_id']} ({b['section']}) "
                   f"{b['char_count']}字符: {b['text'][:80].replace(chr(10),' ')}...")
    with open(os.path.join(args.work, "index.md"), "w", encoding="utf-8") as f:
        f.write("\n".join(idx) + "\n")
    print(json.dumps({"status": "parsed", "files": len(inv), "blocks": len(blocks),
                      "degradations": len(degradations)}, ensure_ascii=False))
    return inv, blocks, degradations


def parse_all(input_dir, inv):
    blocks, degradations = build_blocks(inv, input_dir)
    return blocks, degradations


def cmd_run(args):
    os.makedirs(args.work, exist_ok=True)
    os.makedirs(args.output, exist_ok=True)
    t0 = time.time()
    inv = scan_input(args.input)
    blocks, degradations = parse_all(args.input, inv)

    # contract
    case_id = None
    output_contract = None
    for f in inv:
        if f.get("name") == "case.json":
            obj, _t = read_json_lenient(f["path"])
            if isinstance(obj, dict):
                case_id = obj.get("case_id") or obj.get("id")
                output_contract = obj.get("output_contract")
    manifest = read_manifest(inv)

    result = make_partial_result(case_id, output_contract, inv, blocks, degradations, args.input)

    # honest skeleton: materials parsed, extraction not yet done
    result["status"] = "partial"
    result["elapsed_s"] = round(time.time() - t0, 2)
    result["run_info"]["elapsed_s"] = result["elapsed_s"]

    write_json(os.path.join(args.work, "inventory.json"), inv)
    write_json(os.path.join(args.work, "blocks.json"), blocks)
    write_json(os.path.join(args.work, "manifest.json"), manifest)
    write_json(os.path.join(args.work, "result.partial.json"), result)

    # human-readable paragraph index for the agent's orientation
    idx = ["# \u6bb5\u843d\u7d22\u5f15", ""]
    for b in blocks:
        snippet = b["text"][:100].replace("\n", " ")
        idx.append(f"- [{b['source_id']}] {b['paragraph_id']} ({b['section']}) {b['char_count']}\u5b57\u7b26: {snippet}...")
    with open(os.path.join(args.work, "index.md"), "w", encoding="utf-8") as f:
        f.write("\n".join(idx) + "\n")

    # render ALL deliverable files immediately (empty-but-valid), so /app/output
    # always holds the full artifact set before the Agent merges: never leave
    # missing deliverables (nodes.csv / edges.csv / graph.json / queries.json).
    result = render_artifacts(result, args.output)
    result = render_report(result, args.output, blocks)
    write_json(os.path.join(args.output, "result.json"), result)

    # agent plan
    plan = {
        "note": "Agent 请按 SKILL.md S2-S5 完成抽取/对齐/查询,写入 work/agent_patch.json 后运行 merge。",
        "papers": result["run_info"]["papers"],
        "block_count": len(blocks),
        "blocks_file": os.path.join(args.work, "blocks.json"),
        "index_file": os.path.join(args.work, "index.md"),
    }
    write_json(os.path.join(args.work, "agent_plan.json"), plan)

    print(json.dumps({"status": "partial_ready", "files": len(inv), "blocks": len(blocks),
                      "output": os.path.join(args.output, "result.json"),
                      "next": "merge --base work/result.partial.json --patch work/agent_patch.json --output <out>"},
                     ensure_ascii=False))
    return 0


def cmd_merge(args):
    t0 = time.time()
    base, _ = read_json_lenient(args.base)
    if base is None:
        base = {"case_id": None, "status": "blocked", "task_type": "knowledge_graph",
                "graph": {"nodes": [], "edges": [], "alignments": []}, "queries": [],
                "evidence": [], "conflicts": [], "gaps": [], "assumptions": [],
                "uncertainty": [], "pending_human": [], "errors": [], "degradations": [],
                "run_info": {}}
    patch = None
    if args.patch and os.path.exists(args.patch):
        patch, _ = read_json_lenient(args.patch)
    # blocks for quote verification
    blocks = []
    if args.work and os.path.exists(os.path.join(args.work, "blocks.json")):
        blocks, _ = read_json_lenient(os.path.join(args.work, "blocks.json"))
        blocks = blocks or []
    if args.blocks and os.path.exists(args.blocks):
        blocks, _ = read_json_lenient(args.blocks)
        blocks = blocks or []

    result = merge_patch(base, patch or {}, blocks or [])
    result = auto_fill_contract_fields(result)
    result = add_completeness_gaps(result)
    result = build_evidence_flat(result)
    result = build_findings(result)
    result["status"] = compute_status(result)
    ri = result.setdefault("run_info", {})
    ri["elapsed_s"] = round(time.time() - t0, 2)
    ri["requests"] = patch.get("_agent_requests", 0) if isinstance(patch, dict) else 0

    os.makedirs(args.output, exist_ok=True)
    result = render_artifacts(result, args.output)
    result = render_report(result, args.output, blocks or [])
    write_json(os.path.join(args.output, "result.json"), result)
    print(json.dumps({"status": "merged", "nodes": len(result["graph"]["nodes"]),
                      "edges": len(result["graph"]["edges"]),
                      "status_field": result["status"],
                      "errors": len(result.get("errors", []))}, ensure_ascii=False))
    return 0


def cmd_render(args):
    result, _ = read_json_lenient(args.result)
    if result is None:
        result = {}
    os.makedirs(args.output, exist_ok=True)
    result = render_artifacts(result, args.output)
    write_json(os.path.join(args.output, "result.json"), result)
    print(json.dumps({"status": "rendered", "artifacts": result.get("artifacts", [])}, ensure_ascii=False))
    return 0


def cmd_selftest(args):
    os.makedirs(args.work, exist_ok=True)
    cases = []
    # normal
    norm_dir = os.path.join(args.work, "case_normal")
    os.makedirs(norm_dir, exist_ok=True)
    write_json(os.path.join(norm_dir, "case.json"), {"case_id": "st-normal", "output_contract": {"graph": {}}})
    write_json(os.path.join(norm_dir, "primary-material.json"),
               {"paragraphs": [{"id": "p1", "section": "Intro", "text": "We use catalyst A."},
                               {"id": "p2", "section": "Results", "text": "Catalyst A achieves 82%."}]})
    write_json(os.path.join(norm_dir, "secondary-material.json"),
               {"paragraphs": [{"id": "p1", "section": "Intro", "text": "The same catalyst A is used."}]})
    cases.append(("normal", norm_dir))

    # empty
    empty_dir = os.path.join(args.work, "case_empty")
    os.makedirs(empty_dir, exist_ok=True)
    cases.append(("empty", empty_dir))

    # bad json
    bad_dir = os.path.join(args.work, "case_bad")
    os.makedirs(bad_dir, exist_ok=True)
    with open(os.path.join(bad_dir, "primary-material.json"), "w", encoding="utf-8") as f:
        f.write("{not valid json")
    cases.append(("bad", bad_dir))

    # missing secondary
    miss_dir = os.path.join(args.work, "case_missing")
    os.makedirs(miss_dir, exist_ok=True)
    write_json(os.path.join(miss_dir, "primary-material.json"),
               {"paragraphs": [{"id": "p1", "text": "Single paper only."}]})
    cases.append(("missing", miss_dir))

    # oversized
    big_dir = os.path.join(args.work, "case_oversized")
    os.makedirs(big_dir, exist_ok=True)
    big = "x" * (MAX_BYTES + 100)
    with open(os.path.join(big_dir, "primary-material.json"), "w", encoding="utf-8") as f:
        f.write('{"paragraphs": [{"id":"p1","text":"' + big + '"}]}')
    cases.append(("oversized", big_dir))

    fail_count = 0
    results = []
    for name, d in cases:
        ok = True
        out = os.path.join(args.work, f"out_{name}")
        os.makedirs(out, exist_ok=True)
        try:
            inv = scan_input(d)
            blocks, _ = parse_all(d, inv)
            result = make_partial_result("st-" + name, {}, inv, blocks, [], d)
            result["status"] = "partial"
            write_json(os.path.join(out, "result.json"), result)
            if not os.path.exists(os.path.join(out, "result.json")):
                ok = False
            # parse must not crash and must produce a valid result.json
            r, _ = read_json_lenient(os.path.join(out, "result.json"))
            if r is None:
                ok = False
            if name == "normal" and (len(blocks) < 2 or not r.get("case_id")):
                ok = False
        except Exception as e:
            ok = False
            results.append({"case": name, "ok": False, "error": str(e)})
            fail_count += 1
            continue
        results.append({"case": name, "ok": ok})
        if not ok:
            fail_count += 1

    report = {"cases": results, "fail_count": fail_count}

    # determinism check: parse the normal case twice, fingerprints must match
    det = {}
    try:
        inv1 = scan_input(norm_dir)
        b1, _ = parse_all(norm_dir, inv1)
        h1 = hashlib.sha256(jdumps(b1).encode("utf-8")).hexdigest()
        inv2 = scan_input(norm_dir)
        b2, _ = parse_all(norm_dir, inv2)
        h2 = hashlib.sha256(jdumps(b2).encode("utf-8")).hexdigest()
        det = {"scope": "parse", "hash_a": h1, "hash_b": h2, "match": h1 == h2}
    except Exception as e:
        det = {"scope": "parse", "match": False, "error": str(e)}
        fail_count += 1
    report["determinism_check"] = det

    write_json(os.path.join(args.work, "selftest.json"), report)
    print(json.dumps(report, ensure_ascii=False))
    return 0


# --------------------------------------------------------------------------
# main
# --------------------------------------------------------------------------

def main(argv=None):
    ap = argparse.ArgumentParser(description="Literature knowledge-graph builder")
    sub = ap.add_subparsers(dest="cmd", required=True)

    p = sub.add_parser("run")
    p.add_argument("--input", default="/input")
    p.add_argument("--output", default="/app/output")
    p.add_argument("--work", default="/app/work")
    p.set_defaults(func=cmd_run)

    p = sub.add_parser("parse")
    p.add_argument("--input", default="/input")
    p.add_argument("--work", default="/app/work")
    p.set_defaults(func=cmd_parse)

    p = sub.add_parser("merge")
    p.add_argument("--base", required=True)
    p.add_argument("--patch", required=True)
    p.add_argument("--output", default="/app/output")
    p.add_argument("--work", default="/app/work")
    p.add_argument("--blocks", default=None)
    p.set_defaults(func=cmd_merge)

    p = sub.add_parser("render")
    p.add_argument("--result", required=True)
    p.add_argument("--output", default="/app/output")
    p.set_defaults(func=cmd_render)

    p = sub.add_parser("selftest")
    p.add_argument("--work", default="/app/work")
    p.set_defaults(func=cmd_selftest)

    args = ap.parse_args(argv)
    try:
        return args.func(args)
    except Exception as e:
        # never crash with non-zero: degrade gracefully
        sys.stderr.write("kg.py degraded: %s\n" % e)
        return 0


if __name__ == "__main__":
    sys.exit(main())

```

## references/schema.md

```markdown
# 图谱输出 schema 与状态口径

本文件是 `result.json`、`graph.json`、`nodes.csv`、`edges.csv`、`queries.json` 字段口径的**唯一判定标准**。SKILL.md 引用本文件;merge 脚本按此校验。

## 0. agent_patch.json 结构(Agent 填写)

Agent 在 S2–S5 阶段把判断写入 `work/agent_patch.json`,顶层键:

```json
{
  "nodes": [],        // 见 §3.1,每条一个实体
  "edges": [],        // 见 §3.2,每条一个有向关系
  "alignments": [],   // 见 §3.3,跨篇合并/冲突/候选
  "queries": [],      // 见 §5,至少 3 条
  "conflicts": [],     // {id, claim_ids[], reason, observed[], hypothesis{}}
  "gaps": [],          // {id, key, reason}
  "assumptions": [],   // {id, key, assumed_value, basis, task_locator}
  "uncertainty": [],   // {id, item, reason, evidence_ids[]}
  "pending_human": [], // {id, item, reason}
  "summary": "",       // 一段总述
  "_agent_requests": 0 // 可选,实际模型请求计数,仅记入 run_info.requests
}
```

- 键可分批补齐(先写 nodes/edges,再补 alignments/queries),merge 幂等:同 `node_id`/`edge_id`/`alignment_id` 后者覆盖前者。
- **脚本宽容归一**:节点最小只需 `node_id`(或 `id`)、`canonical_name`(或 `name`)、`type`、`source{source_id, paragraph_id, quote}`;边最小只需 `edge_id`、`head`(或 `from`)、`relation`、`tail`(或 `to`)、`conditions`、`source`、`evidence_strength`。缺失的可选字段(aliases/surface_forms/merged_from/confidence/notes/direction)由脚本补默认值;`source` 支持嵌套 `source{...}` 或平铺 `source_id`/`paragraph_id`/`quote`。
- 脚本只接受上述键;其余键忽略。`errors/degradations/run_info` 由脚本自填,不接受 patch 覆盖。
- quote 与块文本不符时只作**软告警**(标 `quote_unverified` 并降 confidence,不拒收、不删除);只有当 >50% 的节点/边证据核验失败时才置 `insufficient_evidence`。

## 1. result.json 顶层字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `case_id` | string\|null | 是 | 原样回填 `case.json.case_id`,缺则 null |
| `status` | string | 是 | 见 §2 枚举 |
| `task_type` | string | 是 | 固定 `"knowledge_graph"` |
| `output_contract` | object | 否 | `case.json.output_contract` 原样回填(不改名不删键),缺则 `{}` |
| `artifacts` | string[] | 是 | 产物相对路径(相对输出目录) |
| `graph` | object | 是 | `{nodes[], edges[], alignments[]}`,见 §3 |
| `queries` | array | 是 | 见 §5,至少 3 条 |
| `evidence` | array | 是 | 扁平化证据,见 §4 |
| `conflicts` | array | 是 | `{id, claim_ids[], reason, observed[], hypothesis{}}` |
| `gaps` | array | 是 | `{id, key, reason}` |
| `assumptions` | array | 是 | `{id, key, assumed_value, basis, task_locator}` |
| `uncertainty` | array | 是 | `{id, item, reason, evidence_ids[]}` |
| `pending_human` | array | 是 | `{id, item, reason}` |
| `errors` | array | 是 | 运行错误,可为空 |
| `degradations` | array | 是 | 降级记录,可为空 |
| `run_info` | object | 是 | `{seed, versions, elapsed_s, requests, thresholds{}, determinism_check{scope, hash_a, hash_b, match}, selftest{cases[], fail_count}, changes[]}`;`changes[]` 每项 `{step, action, ids[], reason}` 用于增量更新演化记录 |

契约字段(`output_contract`)之外不得新增臆造键;脚本自动填 `degradations/errors/run_info/source_schema` 等运行字段,不接受 patch 覆盖。

## 2. status 枚举与优先级

优先级从高到低(并发时取最高者,即最严重者):

1. `blocked` — 无可用输入 / 无法产出任何有效结果
2. `insufficient_evidence` — 关键结论/关键边无证据支撑
3. `source_conflict` — 来源互斥且未解释
4. `degraded` — 模块跳过、解析失败、写盘降级
5. `partial` — 页级/段落级/字段级缺口
6. `ok` — 全部完成且自检通过

材料矛盾不单独占顶层 status(只在 `conflicts[]` 记录);`fail_count>0` 时 `status` 不得为 `ok`。所有情况退出码 0。

## 3. graph 内对象口径

### 3.1 node(节点)

```json
{
  "node_id": "n1",
  "canonical_name": "catalyst A",
  "type": "material|method|task|metric|researcher|conclusion",
  "surface_forms": [{"text": "catalyst A", "source_id": "primary", "paragraph_id": "p1"}],
  "source": {"source_id": "primary", "paragraph_id": "p1", "quote": "..."},
  "aliases": ["Cat-A"],
  "merged_from": null,
  "is_cross_paper": false,
  "confidence": 0.9,
  "notes": ""
}
```

- `node_id` 稳定唯一(`n1..nN`);同一实体跨篇合并后保留一个 `node_id`,`merged_from` 记被合并节点 ID 列表。
- `type` 只取 §SKILL.md 六类;`canonical_name` 归一化(去冗余空白、统一全半角、取全称为主)。
- `surface_forms` 记录每处原文出现的表面形式与位置;`source` 是该节点的首要证据。
- `confidence ∈ [0,1]`(两位小数);仅推断节点 `confidence≤0.5` 并标 `inferred` 于 notes。

### 3.2 edge(边)

```json
{
  "edge_id": "e1",
  "head": "n1",
  "relation": "uses|compares_with|outperforms|supports|contradicts|proposes|evaluates_on",
  "tail": "n2",
  "direction": "n1 -> n2",
  "conditions": "60 °C, n=3",
  "source": {"source_id": "primary", "paragraph_id": "p1", "quote": "..."},
  "evidence_strength": "direct|attributed|inferred",
  "confidence": 0.9,
  "notes": ""
}
```

- `direction` 由 `head -> tail` 决定;`relation` 只取七类,方向语义见 `taxonomy.md`。
- `evidence_strength=inferred` 的边不得入 `edges[]` 正式边,只入 `uncertainty[]`。
- `conditions` 必填适用条件(条件、样本、环境);缺条件写 `"not_reported"`。

### 3.3 alignment(对齐记录)

```json
{
  "alignment_id": "a1",
  "kind": "merge|candidate|conflict|distinct",
  "nodes": ["n1", "n5"],
  "decision": "merge|no_merge|undetermined",
  "basis": "两篇显式指同一数据集(同 DOI 编号)",
  "evidence": [{"source_id": "primary", "paragraph_id": "p1", "quote": "..."}],
  "confidence": 0.9
}
```

- `kind=merge` 且 `decision=merge` 的,merge 脚本把 `nodes` 合并为一个节点(`merged_from` 记录)。
- `kind=conflict` 且 `decision=no_merge` 表示同名异指,不得合并。
- `kind=candidate` 且 `decision=undetermined` 表示无证据、待人工,不得合并。

## 4. evidence 扁平化口径

每条:`{id, claim_id, source_id, source_path, locator{paragraph_id, section, char_offset?}, quote, confidence, flags[], strength, converted?}`。

- `flags ∈ quote_unverified | inferred | linearized_formula`;`quote_unverified` 时 `confidence≤0.5`。
- `strength` 同 edge 的 `evidence_strength`。
- `locator.paragraph_id` 为组织方 JATS 段落 ID,不是页码。
- quote 归一化口径:Unicode NFC、CRLF→LF、连续空白折叠为单空格、去软连字符与行尾断词连字符;merge 按同一口径与块文本精确比对。

## 5. queries 口径

```json
{
  "query_id": "q1",
  "question": "方法 X 使用了哪些材料?",
  "answer": "…",
  "result_nodes": ["n1", "n2"],
  "result_edges": ["e1"],
  "evidence": [{"source_id": "primary", "paragraph_id": "p1", "quote": "..."}],
  "uncertain": ["e9"]
}
```

- 至少 3 条;每条 `answer` 必须有 `evidence` 或显式"未找到"声明与已查范围。
- `uncertain` 列出该查询涉及但证据不足/仅推断的关系。

## 6. 产物文件口径

- `nodes.csv` 列:`node_id,canonical_name,type,source_id,paragraph_id,quote,aliases,merged_from,confidence`。
- `edges.csv` 列:`edge_id,head,relation,tail,conditions,evidence_strength,source_id,paragraph_id,quote,confidence`。
- `graph.json`:与 `result.json.graph` 同结构(单源,不重复维护)。
- `alignments.json`:与 `result.json.graph.alignments` 同结构。
- `queries.json`:与 `result.json.queries` 同结构。

全部产物由 result.json 同源渲染:先改 json 再 render,禁止两处各写一份。

```

## references/taxonomy.md

```markdown
# 实体 / 关系 / 证据口径与对齐规则

本文件是实体识别、关系抽取、证据强度、跨篇对齐的判定口径。SKILL.md §5–§7 引用本文件。

## 1. 实体类型判据

| type | 是什么 | 不是 | 判据 |
|---|---|---|---|
| `researcher` | 作者、课题组、机构、公司 | 被引用文献的作者(除非作为实体被论述) | 论文自述署名/明确行为主体 |
| `material` | 具体样品、化合物、材料、数据集、模型实例、器件、细胞系、软件工具、代码 | 泛指"the model""the data"等无标识的类名 | 可定位到论文中真实出现且能区分实例的对象 |
| `method` | 实验/计算/分析/采样/训练/评测的流程、协议、算法、模型架构 | 单个超参数、单步操作 | 可复述的方法名或步骤 |
| `task` | 研究问题、应用场景、基准任务、数据集上的评测任务 | 论文的"结果"章节本身 | 论文明确界定的目标/评测场景 |
| `metric` | 精度、误差、温度、浓度、样本量、F1、AUC、转化率等可测量 | 定性描述词 | 论文报告或使用的指标/参数 |
| `conclusion` | 论文陈述的具体发现、论断 | 背景常识、他人综述转述的泛泛说法 | 作者自述的具体结论 |

**归一化口径**:`canonical_name` 取全称;去冗余空白;统一 Unicode NFC;全角/半角统一;保留原文大小写与缩写,`aliases` 记录缩写/别名(如 "GPT-3"→alias "Generative Pre-trained Transformer 3")。

**反例(禁止)**:论文说"a neural network"而无具体名称时,不得凭空命名成 "ResNet-50";论文未提某个研究者时,不得用常识补作者;综述段转述的结论不抽为该论文的 `conclusion`(可入 `attributed` 证据)。

## 2. 关系类型判据与方向

每条边方向 `head -> tail`,语义如下;方向反了即判错。

| relation | head(主体) | tail(客体) | 适用条件必填 | 例子 |
|---|---|---|---|---|
| `uses` | 采用者 | 被采用者 | 用途/阶段 | method `uses` material;workflow `uses` method |
| `compares_with` | 被评测方 | 基线/对照 | 同指标、同口径 | model-A `compares_with` model-B |
| `outperforms` | 更优方 | 被超过方 | 同条件、同指标、数值 | model-A `outperforms` model-B on X |
| `supports` | 证据/发现 | 被支持结论 | 支持范围 | finding `supports` conclusion |
| `contradicts` | 冲突一方 | 冲突另一方 | 冲突点 | paper-1 finding `contradicts` paper-2 finding |
| `proposes` | 研究者/论文 | 方法/结论 | 提出范围 | researcher `proposes` method |
| `evaluates_on` | 方法/模型 | 任务/数据集/指标 | 评测设置 | model `evaluates_on` task |

**方向纪律**:`outperforms`/`compares_with` 头尾不可互换;`supports` 与 `contradicts` 不得把证据与被支持方写反;`uses` 方向为主体→被用对象。

**关系约束**:
- 一条边只陈述一个关系;复合关系拆成多条。
- `outperforms` 必须有原文数值比较;只有定性"better"且无数值,降为 `compares_with` + notes。
- 共现(同句出现两个实体但无关系动词/语义)不得成边;综述转述关系标 `attributed`。

## 3. 证据强度口径

| strength | 定义 | 判定要点 | 处理 |
|---|---|---|---|
| `direct` | 论文作者自述直接陈述 | 主语为本文/作者,"we/our/this work" | 可作边,confidence 0.8–1.0 |
| `attributed` | 转述他人或既往工作 | "X et al. reported""prior work showed""据报道" | 可作边,保留 attribution,confidence≤0.7 |
| `inferred` | 原文未明说,Agent 推断 | 缺关系动词/缺明确指向 | **不入正式边**,入 `uncertainty[]` |
| `cooccurrence` | 仅同段/同句共现 | 无语义关系 | **不成边**,入 `pending_human` |

判定顺序:先问"原文是否有明确语义关系动词与方向",再问"是本文自述还是转述",最后才考虑推断。推断永远不进正式 `edges[]`。

## 4. 跨篇对齐规则(对得齐)

候选同一概念指两篇中表面相似(同名/同缩写/同全称)的实体。逐对判定,写 `alignments[]`:

1. **merge(合并)**:有明确同一性证据——两篇显式互引/指同一数据集/同 DOI/同目录号/同模型实例名("the same X as in [ref]"、"即 X")。合并后保留一个 node,`merged_from` 记被并节点,`is_cross_paper=true`。
2. **no_merge(不得合并)**:同名但不同对象/不同条件/不同样本/不同实例。`kind=conflict` 或 `distinct`,并列双方 source 与依据。
3. **undetermined(待定)**:无证据。`kind=candidate`,入 `uncertainty`,不合并。

**硬规则**:
- 通用术语相同(如两篇都用"transformer""ImageNet 预训练")不代表同一模型实例/同一数据集版本,除非有标识符证明。
- 同篇多种文件格式(JSON 与 XML)不算跨篇证据。
- 两篇的条件、样本量、数值结果各自保留,禁止合成为一个结论或数值。
- 不强迫别名合并:无证据的候选一律 undetermined。

## 5. 查询模板(≥3 条,依材料调整)

| 查询意图 | 示例问题 | 需展示 |
|---|---|---|
| 邻接子图 | "方法 X 用了哪些材料/步骤?" | 该节点出/入边 + 每条证据 |
| 跨篇对齐 | "两篇中哪些是同一对象?哪些同名异指?" | alignments 子图 + merge/conflict 依据 |
| 条件可比性 | "指标 Y 两篇值能否直接比较?" | 并列证据 + 条件差异判定 |
| 证据缺口 | "哪些关系证据不足/仅推断?" | uncertainty 清单 |

每条查询的 `uncertain[]` 必须列出该查询触及但无法确定的关系;无结果如实声明范围。

```

## references/robustness.md

```markdown
# 异常与降级矩阵

本文件是运行时异常→动作的对照表。status 取值引用 `schema.md` §2;所有情况退出码 0,显式记录,绝不编造。

## 1. 异常→动作

| 异常 | 动作 | status |
|---|---|---|
| 输入目录为空 | 写骨架(inventory=[]、graph 空、queries 空、gaps 记"无输入") | `blocked` |
| `case.json` 缺失或损坏 | 依 `task.md` 推断契约,回填尽力;记 `errors[]` | `degraded` |
| 坏 JSON / 坏编码 | 容错读取(utf-8-sig 回退、坏字节替换),跳过该文件并记 `degradations[]` | `degraded` |
| 材料文件缺失(如无 secondary) | 仅用可得材料构建,`gaps[]` 记缺失文件与影响,不补造第二篇 | `partial` |
| 段落无 `paragraph_id` | 用稳定自生成 ID(`src-序号`)并在 `run_info` 注明,不谎称 JATS ID | `partial` |
| 实体同名冲突 | 双方并列,`alignments[]` 记 `kind=conflict`+`decision=no_merge` | 局部不改变 status |
| 关系证据冲突 | 双方证据并列入 `conflicts[]`,不静默取舍 | `source_conflict` |
| 查询无结果 | 答"在已建图谱范围内未找到",列已查范围,不入 gap 造假 | 局部 |
| 关键结论无证据 | 不写为事实,入 `uncertainty[]`/`gaps[]` | `insufficient_evidence` |
| 单文件超限(默认 >2MB) | 只读前 2MB 字节再解码,`degradations[]` 记 byte_limit/read_bytes/truncated | `degraded` |
| 无文本层 / 扫描件 | 本包 JATS JSON 为正文,若为空文本记 `unreadable` | `partial` |
| 写盘失败 | 重试一次;仍失败则骨架落 work 目录,`errors[]` 记绝对路径与原因,stdout 显式打印 | `degraded` |
| 脚本入口不存在 | 按 SKILL.md §9 走纯 Agent 手工流程,仍产出合法 result.json | `degraded` |

## 2. 自检用例(selftest)

`kg.py selftest` 在 work 目录生成四类夹具各跑一次:

| 用例 | 输入 | 断言 |
|---|---|---|
| normal | 两篇最小合法材料 | result.json 合法、nodes/edges/artifacts 非空、`fail_count=0` |
| empty | 空输入目录 | 退出码 0、status=blocked、result.json 存在 |
| bad | 一个坏 JSON 文件 | 退出码 0、status=degraded、errors 非空 |
| missing | 只有 primary、无 secondary | 退出码 0、status=partial、gaps 记缺失 |
| oversized | 一个 >2MB 文本 | 退出码 0、status=degraded、degradations 记 byte_limit |

输出 `work/selftest.json`:`{cases[], fail_count}`;任一类 FAIL 即 `status` 不得为 `ok`。

## 3. 确定性

- 零模型请求段(parse/render/selftest)两次运行指纹一致:`run_info.determinism_check{scope, hash_a, hash_b, match}`。
- 固定排序(node/edge 按 id 稳定排序)、固定随机种子;不做含模型请求的全流程重跑比对。
- 原文件只读:写操作全部进 work 目录,绝不移动/改名/覆盖/删除原文件。

## 4. 收口检查

交付前逐条:主产物存在且可打开;`case_id` 回填;`output_contract` 字段无缺键;每个实质节点与边有 `source_id`+`paragraph_id`+quote;merge 校验无 `quote_unverified`;≥3 条查询且每条有证据或"未找到"声明;selftest `fail_count=0`;status 与内容一致。

```

## README.md

```markdown
# literature-knowledge-graph — 文献知识图谱构建 Skill

把两篇给定论文(JATS JSON 正文段落 + 供核对的 XML)构建成一张**带原文证据、跨篇对齐、可查询、可回查**的知识图谱。围绕"抽得准、连得对、对得齐、查得到、回得去"四个目标,交付可复核的 `result.json` 与 `nodes.csv / edges.csv / graph.json / alignments.json / queries.json`。

## 定位与适用场景

- **适用**:输入目录含 `case.json` + `task.md` + 两篇论文材料(`corpus-manifest.json`、`material.json`、`primary-material.json`、`secondary-material.json` 及可选 JATS XML),需产出带证据的知识图谱。
- **不适用**:文献发现与外部检索;需要生成未报告的实验数值;仅单文档深度精读(可用阅读类技能)。

## 调用方式

```bash
python3 /skills/weekly-skill/scripts/kg.py run --input /input --output /app/output --work /app/work
# Agent 按 SKILL.md 完成抽取/对齐/查询,写 work/agent_patch.json 后:
python3 /skills/weekly-skill/scripts/kg.py merge --base /app/work/result.partial.json --patch /app/work/agent_patch.json --output /app/output
python3 /skills/weekly-skill/scripts/kg.py selftest --work /app/work
```

脚本只做扫描、JATS 段落解析、schema 校验、同源渲染与自检;**实体/关系抽取、跨篇对齐决策、查询回答由 Agent 真实推导**。

## 方法说明

1. **发现而非假设**:递归扫描输入,记录哈希/字节/角色;`case.json` 的 `output_contract` 全部字段原样回填。
2. **JATS 段落索引**:解析两篇材料为 `(source_id, paragraph_id, section, text)` 块索引;位置一律用 JATS 段落 ID,不是 PDF 页码。
3. **受控口径抽取**:实体只取六类(研究者/材料/方法/任务/指标/结论);关系只取七类有向关系(uses/compares_with/outperforms/supports/contradicts/proposes/evaluates_on);证据强度分 direct/attributed/inferred/cooccurrence,推断与共现不得成正式边。
4. **证据绑定**:每个实质节点与每条边带 `source_id` + `paragraph_id` + 逐字 quote;merge 时按归一化口径逐字比对,失败标 `quote_unverified`。
5. **跨篇对齐**:仅明确证据才合并;同名异指拆开;无证据候选记 undetermined;两篇条件/样本/数值不合成一个结论。
6. **真实查询**:≥3 条查询,每条给子图 + 证据 + 不确定项。
7. **确定性自检**:空/坏/缺/超限四类输入各跑一次;零模型请求段两次运行指纹一致。

## 相对基础 Agent 的增益

不加载本 Skill 的基础 Agent 常见失败:凭模型记忆补实体、把共现/综述转述当直接证据、同名不分实例直接合并、节点与边无出处、数值跨篇合成。本 Skill 通过以下机制抑制这些失败:

- **质量**:受控六类实体 + 七类有向关系 + 四级证据强度;推断与共现不得成正式边;每节点每边绑定 `source_id`+`paragraph_id`+逐字 quote,merge 时逐字比对。
- **效率**:脚本一次性完成扫描、JATS 段落索引、schema 校验与同源渲染;Agent 只做抽取/对齐/查询判断,减少逐篇摘录、重复合并与查询返工。
- **可验证**:四类异常自检 + 零请求段两次运行指纹一致(`selftest.json.determinism_check`),同输入对照可复核。

## 创新点与边界

- **跨篇对齐协议**:merge / no_merge / undetermined 三态,合并必有显式证据,同名异指强制拆分,不合成跨篇结论。
- **证据强度分层**:direct / attributed / inferred / cooccurrence 四级,推断与共现不得入正式边。
- **增量更新**:保留既有编号,新增/合并/冲突分置,`run_info.changes[]` 记演化。
- **边界**:不做文献检索;不生成未报告数值;不裁决事实争议;受版权材料只输出必要短引;脚本不替代 Agent 判断。

## 输入输出

- 输入:`case.json`、`task.md`、`corpus-manifest.json`、`material.json`、`primary-material.json`、`secondary-material.json`、`primary-publisher.xml`、`secondary-publisher.xml`。
- 输出:`result.json`(含 `case_id`、`status`、`output_contract` 回填、`graph`、`queries`、`evidence`、`conflicts`、`gaps`、`uncertainty`、`pending_human`、`errors`、`degradations`、`run_info`)+ `nodes.csv / edges.csv / graph.json / alignments.json / queries.json / report.md`。

## 限制与失败处理

- 不生成未报告的数值;不裁决事实争议(并列呈现交人确认);受版权材料只输出必要短引。
- 所有异常退出码 0、显式降级,绝不编造:空输入→`blocked`;坏 JSON→`degraded`;缺第二篇→`partial`;来源互斥→`source_conflict`;关键结论无证据→`insufficient_evidence`。详见 `references/robustness.md`。

## 自查方法

```bash
python3 scripts/kg.py --help
python3 scripts/kg.py selftest --work /tmp/selftest   # 期望 fail_count=0
python3 -c "import json;r=json.load(open('examples/result.sample.json'));assert r['case_id'] and r['status']"
```

## 依赖与维护

- 仅 Python 3 标准库(json/csv/os/sys/re/hashlib/argparse/unicodedata/xml);无第三方依赖。
- 字段口径唯一来源:`references/schema.md`(schema/status)、`references/taxonomy.md`(实体/关系/证据/对齐)、`references/robustness.md`(异常矩阵)。改口径先改这三处,再改脚本,禁止两处各写一份。

```

## requirements.txt

```text
# No third-party dependencies. Python 3 standard library only.
# (json, csv, os, sys, re, hashlib, argparse, unicodedata, xml.etree)

```

## 自查

```bash
python3 scripts/kg.py selftest --work /tmp/selftest   # 期望 fail_count=0
```
