<div align="center">

<img src="docs/images/suoxieai-cover.png" alt="SuoxieAI 缩写查询库：中文释义与公开样本" width="100%">

# SuoxieAI 缩写查询库

**搜缩写，查中文释义，也可以从中文反查缩写。**

[在线查询](https://suoxieai.paulkoishi.com/) ·
[安装 Edge 扩展](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj) ·
[下载 JSONL 样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)

[数据概览](#数据概览) · [数据示例](#数据示例) · [产品预览](#产品预览) · [快速开始](#快速开始)

</div>

## 数据概览

SuoxieAI 收录网络缩写、拼音首字母和社区用语。同一串字母在不同语境里可能有不同解释，样本将同一缩写的中文释义放在一个数组中，便于查看、检索和分析。

| **65,222** | **7,291** | **10%** |
| :---: | :---: | :---: |
| 样本中的不同缩写 | 含两种以上释义的缩写 | 从完整词库确定性抽取的样本比例 |

> 本仓库提供词库样本和使用文档。完整词库可通过[在线查询服务](https://suoxieai.paulkoishi.com/)检索。

## 数据示例

[浏览样本文件](data/suoxieai_sample.jsonl) · UTF-8 · JSON Lines

每行是一个 JSON 对象。以下两行直接取自公开样本：

```jsonl
{"abbr":"cute","meanings":["可爱"]}
{"abbr":"json","meanings":["JS 对象简谱（JavaScript Object Notation）","轻量级的数据交换格式"]}
```

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `abbr` | `string` | 缩写或查询词，每个词在样本中出现一次 |
| `meanings` | `string[]` | 同一缩写对应的中文释义，可以有多项 |

## 产品预览

| 在线查词 | Edge 划词 | AI 辅助 |
| --- | --- | --- |
| 输入缩写或中文释义，查看词条与候选解释。 | 在网页上选中文字，右键查看释义。 | 字典无法直接匹配时，可请求 AI 给出可能的解释，供参考。 |

### 网页查询

在[在线查询库](https://suoxieai.paulkoishi.com/)搜索 `xswl`，可以看到「笑死我了」等多项释义。网页还支持标签搜索、分页，以及用常用或自定义搜索引擎继续查释义。

<img src="docs/images/web-lookup.webp" alt="SuoxieAI 在线查询页面，搜索 xswl 后显示笑死我了等多项释义" width="100%">

### Edge 划词

在网页上遇到 `yyds`，可以用 [SuoxieAI · 划词解释](https://microsoftedge.microsoft.com/addons/detail/suoxieai-%C2%B7-%E5%88%92%E8%AF%8D%E8%A7%A3%E9%87%8A/mogbfhiggpkhpekfoeoefkfkikdhmafj)直接查看释义，再复制或继续搜索。下图为扩展界面演示。

<img src="docs/images/edge-lookup.webp" alt="SuoxieAI Edge 扩展演示，选中 yyds 后在当前网页显示释义" width="100%">

## 快速开始

[下载样本](https://raw.githubusercontent.com/shnhlg/suoxieai/main/data/suoxieai_sample.jsonl)后，把 JSONL 文件放在当前目录。以下 Python 示例无需安装第三方依赖，可逐行读取并查询一条记录：

```python
import json
from pathlib import Path

sample = Path("suoxieai_sample.jsonl")
with sample.open(encoding="utf-8") as rows:
    for row in rows:
        entry = json.loads(row)
        if entry["abbr"] == "json":
            print(entry["meanings"])
            break
```

从仓库根目录运行时，将路径改为 `data/suoxieai_sample.jsonl`。

发现词条问题或有使用建议，可以在 [GitHub Issues](https://github.com/shnhlg/suoxieai/issues) 反馈。若含多种含义，附上使用场景有助于判断。
