<div align="center">

[English](https://github.com/shnhlg/suoxieai#readme) · **简体中文**

# SuoxieAI 缩写数据集

网络缩写、拼音首字母与社区用语的中文释义。每条记录对应一个缩写和它的释义列表。

[浏览 JSONL](data/suoxieai_sample.jsonl) ·
[下载原始样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)

[数据概览](#数据概览) · [数据构成](#数据构成) · [字段定义](#字段定义) · [数据样例](#数据样例) · [读取与校验](#读取与校验)

</div>

## 数据概览

<img src="docs/images/suoxieai-cover.png" alt="公开样本包含 65,222 条缩写记录、81,556 条缩写与释义关系，抽样比例为 10%" width="100%">

| 数据项 | 公开样本 |
| --- | --- |
| 数据文件 | [`data/suoxieai_sample.jsonl`](data/suoxieai_sample.jsonl) |
| 文件格式 | JSON Lines（UTF-8），每行一个对象 |
| 记录单位 | 一个缩写及其中文释义列表 |
| 发布范围 | 从完整词库中确定性抽取的 10% 样本 |

## 数据构成

按每条记录的 `meanings` 数组长度分组。占比的分母为公开样本中的 **65,222 条缩写记录**。

| 每条记录的释义数 | 缩写记录数 | 样本占比 |
| :--- | ---: | ---: |
| 1 条 | 57,931 | 88.82% |
| 2 条 | 5,020 | 7.70% |
| 3–5 条 | 1,584 | 2.43% |
| 6 条及以上 | 687 | 1.05% |
| **合计** | **65,222** | **100.00%** |

共有 **7,291 条（11.18%）**记录包含多个释义。**81,556 条缩写与释义关系**来自逐条累加 `meanings` 的长度，同一释义出现在不同缩写下时分别计数。这张表反映公开样本的结构，释义数量本身无法说明实际使用频率。

## 字段定义

| 字段 | 数据类型 | 约束 | 说明 |
| --- | --- | --- | --- |
| `abbr` | `string` | 非空，在样本中唯一 | 缩写或查询词 |
| `meanings` | `string[]` | 至少一项，同一数组内无完全相同的释义 | 该缩写对应的中文释义 |

公开样本包含以上两个字段。相同释义可以对应不同的缩写，数组顺序也不提供释义频次或置信度。

## 数据样例

以下记录直接取自公开 JSONL，分别展示单释义和多释义。

```jsonl
{"abbr":"cute","meanings":["可爱"]}
{"abbr":"json","meanings":["JS 对象简谱（JavaScript Object Notation）","轻量级的数据交换格式"]}
```

## 读取与校验

[下载原始样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)后，将文件放在当前目录。下面的 Python 示例逐行读取并复算记录数与关系数，只使用标准库。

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

从仓库根目录运行时，使用 `data/suoxieai_sample.jsonl`。原始下载文件大小为 **3,543,579 字节**。

<details>
<summary>查看原始文件的 SHA-256</summary>

```text
df9542e7dd13f7f2fc9049e8328711c85a78c20b5424786e91c6474ead7e8f65
```

</details>

词条或释义有问题时，可以通过 [GitHub Issues](https://github.com/shnhlg/suoxieai/issues) 提交对应的 `abbr`、释义和使用语境。

## 产品入口

[在线查询库](https://suoxieai.paulkoishi.com/)支持按缩写或中文释义搜索。[Edge 划词扩展](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj)可以在当前网页选中文字并查看释义。

<details>
<summary>查看网页查询和 Edge 划词截图</summary>

<strong>网页查询</strong>

<img src="docs/images/web-lookup.webp" alt="SuoxieAI 在线查询页面，搜索 xswl 后显示笑死我了等多项释义" width="100%">

<strong>Edge 划词</strong>

<img src="docs/images/edge-lookup.webp" alt="SuoxieAI Edge 扩展演示，选中 yyds 后在当前网页显示释义" width="100%">

</details>
