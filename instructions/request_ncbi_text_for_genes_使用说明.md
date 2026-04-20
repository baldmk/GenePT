# request_ncbi_text_for_genes.ipynb 使用说明

## 1. 这个 Notebook 的目标

`request_ncbi_text_for_genes.ipynb` 的核心目标是：

1. 把基因符号（gene symbol，如 `CD24`）转换为 NCBI Gene 页面 ID。
2. 根据 NCBI Gene 页面 ID 抓取页面中的 `gene-summary` 内容。
3. 将抓取到的 HTML 摘要转换为较干净的纯文本，供后续构建基因文本知识库或嵌入使用。

简单说，它是一个“基因名 -> NCBI 页面 -> 摘要文本”的抓取与清洗示例。

---

## 2. Notebook 的执行流程（按单元解释）

### Cell 1: 导入依赖

导入了：

- `requests`：请求网页
- `BeautifulSoup`：解析 HTML
- `html2text`：将 HTML 转成文本
- `mygene`：把基因名映射到基因 ID
- `json`、`pickle`：读取词表文件

并创建：

- `mg = mygene.MyGeneInfo()`

用于调用 `mygene` 接口查询基因信息。

### Cell 2: 定义文本清洗配置和核心函数

- `parts_to_remove`：定义了一组要从摘要文本中删除的片段。
- 定义函数 `rough_text_from_gene_name(gene_number)`（该 Notebook 唯一自定义函数）。

### Cell 3: 示例查询（以 CD24 为例）

- `mg.querymany('CD24', scopes='symbol', species='human')`
- 将基因符号 `CD24` 在人类范围内查询对应信息（结果中一般包含 `_id`）。

### Cell 4: 构建 symbol -> NCBI page id 映射

遍历上一步查询结果，提取：

- 键：`result['symbol']`
- 值：`result['_id']`

得到 `gene_name_to_tax_id` 字典。

### Cell 5: 查看映射结果

直接输出 `gene_name_to_tax_id`，用于检查映射是否成功。

### Cell 6: 读取词表文件（示例）

从本地路径读取 `vocab.json`，再转成 `vocab_gene_list`。

作用是演示：可以对一批基因名统一做查询与抓取，不只处理单个 `CD24`。

### Cell 7: 初始化结果容器

- `gene_name_to_summary_page = {}`

用于存放：`基因名 -> 文本摘要`。

### Cell 8: 循环抓取摘要

遍历 `gene_name_to_tax_id`：

1. 调用 `rough_text_from_gene_name(page_id)`。
2. 返回 `(parsed_text, unparsed_html)`。
3. 把 `parsed_text` 保存到 `gene_name_to_summary_page`。

### Cell 9: 查看抓取结果

输出 `gene_name_to_summary_page`。

### Cell 10: Markdown 说明

说明可以针对不同基因集（如 scGPT、Geneformer）做同样流程。

### Cell 11: 批量查询示例（GenePT/Geneformer）

- 读取 GenePT 的 `vocab.json`
- 读取 Geneformer 的 `token_dictionary.pkl`
- 对基因列表批量调用 `mg.querymany(...)`

这个单元想表达的是：如何把“单基因流程”扩展到“大规模基因集流程”。

---

## 3. 函数详细解读

## `rough_text_from_gene_name(gene_number)`

### 功能

输入 NCBI Gene 页面 ID（例如 `100133941`），抓取 `https://www.ncbi.nlm.nih.gov/gene/{gene_number}` 页面中的摘要区块，并返回清洗后的纯文本。

### 输入

- `gene_number`：字符串或整数。会拼接到 NCBI URL。

### 关键步骤

1. 组装 URL：`https://www.ncbi.nlm.nih.gov/gene/{gene_number}`
2. `requests.get(..., timeout=30)` 请求页面
3. 若超时：打印 `time out`，返回空文本和 `None`
4. 若状态码 200：
- 用 `BeautifulSoup(..., 'html.parser')` 解析 HTML
- 查找 `div`：`class='rprt-section gene-summary'`
- 若找到摘要区块：
  - 用 `html2text` 转成纯文本
  - 删除 `parts_to_remove` 中定义的噪声片段
  - 替换换行为空格，合并多余空格
5. 若状态码非 200，打印错误码
6. 返回 `(summary_text, soup)`

### 输出

返回二元组：

- 第 1 项 `summary_text`：清洗后的摘要文本；失败时可能为空字符串
- 第 2 项 `soup`：页面解析对象；失败时可能为 `None`

### 异常和边界处理

- 只显式处理了网络超时 (`Timeout`)。
- 对其它网络错误（如连接中断）目前未捕获。
- 若页面结构变化导致找不到 `gene-summary`，会打印 `Summary tab not found on the page.`。

---

## 4. 依赖的外部函数（非自定义）

Notebook 中虽然只定义了一个自定义函数，但高频使用了两个关键外部接口：

- `mg.querymany(...)`（来自 `mygene`）
  - 用于把基因符号批量映射为标准 ID（含 NCBI `_id`）
- `html2text.HTML2Text().handle(...)`
  - 把 HTML 文本转为可读纯文本

---

## 5. 当前 Notebook 的注意事项与潜在问题

### 路径是硬编码的

例如：

- `/Users/yiquntchen/Downloads/human/vocab.json`

这是作者本机路径，在当前环境大概率不存在。运行前需要改成你本地可用路径。

### 最后一个代码单元有字符串引号错误

原始代码中这一行写成了：

```python
with open(f"{data_dir}/vocab.json', 'rb') as handle:
```

双引号和单引号不匹配，会导致语法错误。应修正为：

```python
with open(f"{data_dir}/vocab.json", "rb") as handle:
```

### `data_dir` 未定义

最后一个单元使用了 `data_dir`，但前面没有赋值。需要先定义：

```python
data_dir = "你的数据目录"
```

### 批量抓取代码和映射字典不完全衔接

Cell 8 只遍历了 `gene_name_to_tax_id`（来自 `CD24` 示例结果），并没有直接遍历 `vocab_gene_list` 的全量基因。若目标是全量抓取，需要先把全量基因列表转换成 symbol->id 映射再进入抓取循环。

---

## 6. 推荐用法（可复用模板）

```python
import json
import requests
from bs4 import BeautifulSoup
import html2text
import mygene

mg = mygene.MyGeneInfo()

parts_to_remove = [
    "##  Summary\n",
    "NEW",
    "Try the newGene table",
    "Try the newTranscript table",
    "**",
    "\nGo to the top of the page Help\n",
]


def rough_text_from_gene_name(gene_number):
    url = f"https://www.ncbi.nlm.nih.gov/gene/{gene_number}"
    summary_text = ""
    soup = None
    try:
        response = requests.get(url, timeout=30)
    except requests.exceptions.Timeout:
        return summary_text, soup

    if response.status_code == 200:
        soup = BeautifulSoup(response.content, "html.parser")
        summary_tab = soup.find("div", {"class": "rprt-section gene-summary"})
        if summary_tab:
            html_to_text = html2text.HTML2Text()
            html_to_text.ignore_links = True
            summary_text = html_to_text.handle(str(summary_tab))
            for part in parts_to_remove:
                summary_text = summary_text.replace(part, " ")
            summary_text = " ".join(summary_text.replace("\n", " ").split())
    return summary_text, soup


# 1) 读取基因列表
with open("/path/to/vocab.json", "r") as f:
    vocab_gene = json.load(f)
gene_symbols = sorted(vocab_gene.keys())

# 2) 批量映射 symbol -> ncbi id
results = mg.querymany(gene_symbols, scopes="symbol", species="human")
gene_name_to_id = {
    r["symbol"]: r["_id"]
    for r in results
    if "symbol" in r and "_id" in r
}

# 3) 批量抓取摘要
gene_name_to_summary_page = {}
for gene_name, page_id in gene_name_to_id.items():
    text, _ = rough_text_from_gene_name(page_id)
    gene_name_to_summary_page[gene_name] = text

# 4) 保存结果
with open("gene_name_to_summary_page.json", "w") as f:
    json.dump(gene_name_to_summary_page, f, ensure_ascii=False, indent=2)
```

---

## 7. 总结

这个 Notebook 本质上是一个最小可运行示例，展示了如何：

1. 用 `mygene` 把基因名映射到 NCBI ID。
2. 用 `requests + BeautifulSoup + html2text` 抽取 NCBI 的基因摘要。
3. 将摘要文本整理为结构化字典，供后续 GenePT/Geneformer 相关任务使用。

如果你希望把它变成生产级脚本，建议增加：

- 重试与限速
- 全异常捕获与日志
- 中间结果断点保存
- 更稳健的页面结构解析策略
