<div align="center">

**English** · [简体中文](README.zh-CN.md)

# SuoxieAI Abbreviation Dataset

Chinese meanings for internet abbreviations, pinyin initials, and community slang. Each record maps one abbreviation or lookup term to its list of meanings.

[Browse JSONL](data/suoxieai_sample.jsonl) ·
[Download the sample](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl) ·
[Sample statistics (JSON)](docs/sample-profile.json)

[Dataset Overview](#dataset-overview) · [Dataset Composition](#dataset-composition) · [Field Definitions](#field-definitions) · [Data Examples](#data-examples) · [Loading and Verification](#loading-and-verification) · [Usage and Scope](#usage-and-scope)

</div>

<a href="docs/images/dataset-atlas-en.webp"><img src="docs/images/dataset-atlas-en.webp" alt="SuoxieAI sample atlas: 65,222 abbreviation records, 81,556 abbreviation–meaning pairs, 81,426 distinct meaning strings, 7,291 records with multiple meanings, 121 shared meaning strings, and a 10% sampling fraction. Side panels show real sample rows and lookup examples." width="100%"></a>

## Dataset Overview

| Item | Public sample |
| --- | --- |
| Data file | [`data/suoxieai_sample.jsonl`](data/suoxieai_sample.jsonl) |
| File format | JSON Lines (UTF-8), one object per line |
| Sample size | 65,222 abbreviation records and 81,556 abbreviation–meaning pairs |
| Unit of observation | One abbreviation and its list of Chinese meanings |
| Release scope | A deterministic 10% sample of the full lexicon |

## Dataset Composition

<img src="docs/images/meaning-distribution-en.png" alt="Two panels show meanings per record. For all records: 88.82% have one meaning, 7.70% have two, 2.43% have three to five, and 1.05% have six or more. Among records with multiple meanings: 68.85% have two, 21.73% have three to five, and 9.42% have six or more." width="100%">

Records are grouped by the length of their `meanings` array. The table uses all **65,222 records** as its denominator. The right panel of the figure uses only the **7,291 records** that have multiple meanings.

| Meanings per record | Abbreviation records | Share of sample |
| :--- | ---: | ---: |
| 1 | 57,931 | 88.82% |
| 2 | 5,020 | 7.70% |
| 3–5 | 1,584 | 2.43% |
| 6 or more | 687 | 1.05% |
| **Total** | **65,222** | **100.00%** |

**7,291 records (11.18%)** contain multiple meanings. The **81,556 abbreviation–meaning pairs** are counted by summing the lengths of the `meanings` arrays. A meaning listed under two different abbreviations contributes one pair to each. The number of listed meanings does not measure how often an abbreviation or meaning is used.

### Additional sample metrics

| Metric | Value | Counting rule |
| --- | ---: | --- |
| Distinct meaning strings | 81,426 | Exact string equality across the entire sample |
| Meaning strings shared by multiple abbreviations | 121 | The same string occurs under at least two different `abbr` values |
| Meanings per record | 1.25 mean · 1 median · 2 at the 95th percentile · 101 maximum | Statistics over array lengths, with the nearest-rank percentile |

The [machine-readable profile](docs/sample-profile.json) contains aggregate counts, distribution bins, and the file checksum.

## Field Definitions

| Field | Type | Constraints | Description |
| --- | --- | --- | --- |
| `abbr` | `string` | Nonempty and unique within the sample | Abbreviation or lookup term |
| `meanings` | `string[]` | At least one item, with no exact duplicates within the array | Chinese meanings associated with the abbreviation |

The public sample contains these two fields. A meaning may appear under several abbreviations. Array order does not indicate frequency or confidence.

<p align="center"><img src="docs/images/meaning-branches.webp" alt="Conceptual artwork showing multiple paper strips branching from a single blank letterpress tile" width="65%"><br><em>Concept illustration of one abbreviation branching into several meanings.</em></p>

## Data Examples

These three records come directly from the public JSONL file. They show how one term can have several meanings and how the same meaning string can appear under different abbreviations.

```jsonl
{"abbr":"cute","meanings":["可爱"]}
{"abbr":"json","meanings":["JS 对象简谱（JavaScript Object Notation）","轻量级的数据交换格式"]}
{"abbr":"kawai","meanings":["可爱"]}
```

<img src="docs/images/lookup-relationships-en.png" alt="Actual sample records: json maps to two Chinese meanings, while cute and kawai both map to 可爱." width="100%">

## Loading and Verification

[Download the sample](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl) and place it in your current directory. This example uses the Python standard library to read the file line by line and reproduce the record count, pair count, and exact-string overlap.

```python
import json
from collections import defaultdict
from pathlib import Path

path = Path("suoxieai_sample.jsonl")
records = pairs = 0
terms_by_meaning = defaultdict(set)

with path.open(encoding="utf-8") as rows:
    for line in rows:
        row = json.loads(line)
        records += 1
        pairs += len(row["meanings"])
        for meaning in row["meanings"]:
            terms_by_meaning[meaning].add(row["abbr"])

shared_meanings = sum(len(terms) > 1 for terms in terms_by_meaning.values())
print(records, pairs, len(terms_by_meaning), shared_meanings)
# 65222 81556 81426 121
```

Use `data/suoxieai_sample.jsonl` when running from the repository root. The original download is **3,543,579 bytes**.

<details>
<summary>Show the SHA-256 checksum</summary>

```text
df9542e7dd13f7f2fc9049e8328711c85a78c20b5424786e91c6474ead7e8f65
```

</details>

To report a data issue, include the relevant `abbr`, meaning, and usage context in [GitHub Issues](https://github.com/shnhlg/suoxieai/issues).

## Usage and Scope

| Analysis | Starting point |
| --- | --- |
| Examine entries with multiple meanings | Group records by `len(meanings)` and inspect the underlying Chinese text. |
| Explore reverse lookup | Group by the exact meaning string and keep the set of matching abbreviations. |
| Inspect retrieval examples | Use an `abbr` and its list of meanings as a lookup example. Use context to check individual interpretations. |

The published sample contains two fields. It describes the structure of this release and includes no usage frequencies, context examples, or confidence labels. Exact string matching does not combine paraphrases, spelling variants, or semantically related meanings.

## Product Links

Search by abbreviation or Chinese meaning in the [online dictionary](https://suoxieai.paulkoishi.com/). The [Edge extension](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj) looks up text you select on a webpage.

<details>
<summary>Show the dictionary and Edge extension screenshots</summary>

<strong>Online dictionary</strong>

<img src="docs/images/web-lookup.webp" alt="SuoxieAI online dictionary showing the Chinese meanings for xswl" width="100%">

<strong>Edge extension</strong>

<img src="docs/images/edge-lookup.webp" alt="SuoxieAI Edge extension showing meanings for the selected term yyds" width="100%">

</details>
