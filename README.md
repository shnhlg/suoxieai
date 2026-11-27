<div align="center">

**English** · [简体中文](README.zh-CN.md)

# SuoxieAI Abbreviation Dataset

Chinese meanings for internet abbreviations, pinyin initials, and community slang. Each record maps one abbreviation or lookup term to its list of meanings.

[Browse JSONL](data/suoxieai_sample.jsonl) ·
[Download the sample](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)

[Dataset Overview](#dataset-overview) · [Dataset Composition](#dataset-composition) · [Field Definitions](#field-definitions) · [Data Examples](#data-examples) · [Loading and Verification](#loading-and-verification)

</div>

## Dataset Overview

<img src="docs/images/suoxieai-cover-en.png" alt="The public sample contains 65,222 abbreviation records and 81,556 abbreviation–meaning pairs, representing 10% of the full lexicon." width="100%">

| Item | Public sample |
| --- | --- |
| Data file | [`data/suoxieai_sample.jsonl`](data/suoxieai_sample.jsonl) |
| File format | JSON Lines (UTF-8), one object per line |
| Unit of observation | One abbreviation and its list of Chinese meanings |
| Release scope | A deterministic 10% sample of the full lexicon |

## Dataset Composition

Records are grouped by the length of their `meanings` array. Percentages use all **65,222 abbreviation records** in the public sample as the denominator.

| Meanings per record | Abbreviation records | Share of sample |
| :--- | ---: | ---: |
| 1 | 57,931 | 88.82% |
| 2 | 5,020 | 7.70% |
| 3–5 | 1,584 | 2.43% |
| 6 or more | 687 | 1.05% |
| **Total** | **65,222** | **100.00%** |

**7,291 records (11.18%)** contain multiple meanings. The **81,556 abbreviation–meaning pairs** are counted by summing the lengths of the `meanings` arrays. A meaning listed under two different abbreviations contributes one pair to each. The number of listed meanings does not measure how often an abbreviation or meaning is used.

## Field Definitions

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| `abbr` | `string` | Nonempty and unique within the sample | Abbreviation or lookup term |
| `meanings` | `string[]` | At least one item, with no exact duplicates within the array | Chinese meanings associated with the abbreviation |

The public sample contains these two fields. A meaning may appear under several abbreviations. Array order does not indicate frequency or confidence.

## Data Examples

These records come directly from the public JSONL file. They show an entry with one meaning and an entry with multiple meanings.

```jsonl
{"abbr":"cute","meanings":["可爱"]}
{"abbr":"json","meanings":["JS 对象简谱（JavaScript Object Notation）","轻量级的数据交换格式"]}
```

## Loading and Verification

[Download the sample](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl) and place it in your current directory. This example uses the Python standard library to read the file line by line and reproduce the record and pair counts.

```python
import json
from pathlib import Path

path = Path("suoxieai_sample.jsonl")
records = relations = 0
with path.open(encoding="utf-8") as rows:
    for line in rows:
        row = json.loads(line)
        records += 1
        relations += len(row["meanings"])

print(records, relations)  # 65222 81556
```

Use `data/suoxieai_sample.jsonl` when running from the repository root. The original download is **3,543,579 bytes**.

<details>
<summary>Show the SHA-256 checksum</summary>

```text
df9542e7dd13f7f2fc9049e8328711c85a78c20b5424786e91c6474ead7e8f65
```

</details>

To report a data issue, include the relevant `abbr`, meaning, and usage context in [GitHub Issues](https://github.com/shnhlg/suoxieai/issues).

## Product Links

Search by abbreviation or Chinese meaning in the [online dictionary](https://suoxieai.paulkoishi.com/). The [Edge extension](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj) looks up text you select on a webpage.

<details>
<summary>Show the dictionary and Edge extension screenshots</summary>

<strong>Online dictionary</strong>

<img src="docs/images/web-lookup.webp" alt="SuoxieAI online dictionary showing the Chinese meanings for xswl" width="100%">

<strong>Edge extension</strong>

<img src="docs/images/edge-lookup.webp" alt="SuoxieAI Edge extension showing meanings for the selected term yyds" width="100%">

</details>
