<div align="center">

[English](https://github.com/shnhlg/suoxieai#readme) · **简体中文**

# SuoxieAI 缩写数据集

网络缩写、拼音首字母与社区用语的中文释义。每条记录对应一个缩写和它的释义列表。

[浏览 JSONL](data/suoxieai_sample.jsonl) ·
[下载原始样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl) ·
[数据统计（JSON）](docs/sample-profile.json)

[数据概览](#数据概览) · [数据构成](#数据构成) · [字段定义](#字段定义) · [数据样例](#数据样例) · [读取与校验](#读取与校验) · [用途与范围](#用途与范围)

</div>

<a href="docs/images/dataset-atlas-zh.webp"><img src="docs/images/dataset-atlas-zh.webp" alt="SuoxieAI 样本总览：65,222 条缩写记录、81,556 条缩写与释义关系、81,426 个不同释义字符串、7,291 条多释义记录、121 个被多个缩写共享的释义字符串，抽样比例为 10%。两侧为真实样例和释义对应关系。" width="100%"></a>

## 数据概览

| 数据项 | 公开样本 |
| --- | --- |
| 数据文件 | [`data/suoxieai_sample.jsonl`](data/suoxieai_sample.jsonl) |
| 文件格式 | JSON Lines（UTF-8），每行一个对象 |
| 样本规模 | 65,222 条缩写记录、81,556 条缩写与释义关系 |
| 记录单位 | 一个缩写及其中文释义列表 |
| 发布范围 | 从完整词库中确定性抽取的 10% 样本 |

## 数据构成

<img src="docs/images/meaning-distribution-zh.png" alt="释义数量分布：全部样本中单释义占 88.82%，两条占 7.70%，三至五条占 2.43%，六条及以上占 1.05%。在拥有多个释义的词条中，后面三组分别占 68.85%、21.73% 和 9.42%。" width="100%">

按每条记录的 `meanings` 数组长度分组。下表使用全部 **65,222 条记录**作为分母。图的右侧使用 **7,291 条多释义记录**作为分母。

| 每条记录的释义数 | 缩写记录数 | 样本占比 |
| :--- | ---: | ---: |
| 1 条 | 57,931 | 88.82% |
| 2 条 | 5,020 | 7.70% |
| 3–5 条 | 1,584 | 2.43% |
| 6 条及以上 | 687 | 1.05% |
| **合计** | **65,222** | **100.00%** |

共有 **7,291 条（11.18%）**记录包含多个释义。**81,556 条缩写与释义关系**来自逐条累加 `meanings` 的长度，同一释义出现在不同缩写下时分别计数。这张表反映公开样本的结构，释义数量本身无法说明实际使用频率。

### 补充统计

| 指标 | 数值 | 统计口径 |
| --- | ---: | --- |
| 不同释义字符串 | 81,426 | 对公开样本中所有释义按字符串精确去重 |
| 被多个缩写共享的释义字符串 | 121 | 同一个原始释义字符串出现在至少两个不同的 `abbr` 下 |
| 每条记录的释义数 | 均值 1.25 · 中位数 1 · 第 95 百分位 2 · 最大值 101 | 对数组长度统计，第 95 百分位采用最近秩法 |

[机器可读统计](docs/sample-profile.json)提供聚合计数、释义数量分组和文件校验值。

## 字段定义

| 字段 | 数据类型 | 约束 | 说明 |
| --- | --- | --- | --- |
| `abbr` | `string` | 非空，在样本中唯一 | 缩写或查询词 |
| `meanings` | `string[]` | 至少一项，同一数组内无完全相同的释义 | 该缩写对应的中文释义 |

公开样本包含以上两个字段。相同释义可以对应不同的缩写，数组顺序也不提供释义频次或置信度。

<p align="center"><img src="docs/images/meaning-branches.webp" alt="概念插画：几张半透明纸条从同一枚活字向外延展" width="65%"><br><em>概念插画，表现一个缩写对应多个释义。</em></p>

## 数据样例

以下三条记录直接取自公开 JSONL，展示一个缩写如何对应多个释义，以及两个不同缩写如何共享同一个释义字符串。

```jsonl
{"abbr":"cute","meanings":["可爱"]}
{"abbr":"json","meanings":["JS 对象简谱（JavaScript Object Notation）","轻量级的数据交换格式"]}
{"abbr":"kawai","meanings":["可爱"]}
```

<img src="docs/images/lookup-relationships-zh.png" alt="公开样本实例：json 对应两项中文释义，cute 和 kawai 共同对应可爱。" width="100%">

## 读取与校验

[下载原始样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)后，将文件放在当前目录。下面的 Python 示例只使用标准库，逐行复算记录数、关系数，再按字符串检查释义重合。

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

从仓库根目录运行时，使用 `data/suoxieai_sample.jsonl`。原始下载文件大小为 **3,543,579 字节**。

<details>
<summary>查看原始文件的 SHA-256</summary>

```text
df9542e7dd13f7f2fc9049e8328711c85a78c20b5424786e91c6474ead7e8f65
```

</details>

词条或释义有问题时，可以通过 [GitHub Issues](https://github.com/shnhlg/suoxieai/issues) 提交对应的 `abbr`、释义和使用语境。

## 用途与范围

| 分析方向 | 入手方式 |
| --- | --- |
| 观察多释义词条 | 按 `len(meanings)` 分组，再查看各条中文释义。 |
| 探索释义反查 | 按释义字符串精确分组，保留每条释义对应的所有缩写。 |
| 检查查询样例 | 使用 `abbr` 和释义列表构造检索样例，再结合语境核对具体释义。 |

统计描述的是当前公开样本。样本包含两个字段，未提供使用频次、上下文样例和置信度。精确字符串匹配不会合并同义改写、拼写变体或其他语义相近的释义。

## 产品入口

[在线查询库](https://suoxieai.paulkoishi.com/)支持按缩写或中文释义搜索。[Edge 划词扩展](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj)可以在当前网页选中文字并查看释义。

<details>
<summary>查看网页查询和 Edge 划词截图</summary>

<strong>网页查询</strong>

<img src="docs/images/web-lookup.webp" alt="SuoxieAI 在线查询页面，搜索 xswl 后显示笑死我了等多项释义" width="100%">

<strong>Edge 划词</strong>

<img src="docs/images/edge-lookup.webp" alt="SuoxieAI Edge 扩展演示，选中 yyds 后在当前网页显示释义" width="100%">

</details>
