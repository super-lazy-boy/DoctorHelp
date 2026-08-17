# 学术检索源与策略

## 检索策略（两层）

1. **结构化检索（首选）**：用下面的公开 API 精确检索，拿到标题、作者、期刊、年份、DOI、摘要、引用数。
2. **补漏与扩展（补充）**：用内置 WebSearch / WebFetch 找 GitHub 仓库、期刊主页、全文、跨领域相似工作。

## 公开 API

### arXiv（物理 / 数学 / CS）
- 搜索：`http://export.arxiv.org/api/query?search_query=all:<关键词>&start=0&max_results=20&sortBy=relevance`
- 返回 Atom XML，`<entry>` 含 `id`、`title`、`author`、`published`、`summary`、`link`。
- 无需 key，建议每次请求间隔 ≥3 秒。

### Semantic Scholar（CS / 生物医学，含引用与被引）
- `https://api.semanticscholar.org/graph/v1/paper/search?query=<关键词>&fields=title,authors,year,venue,externalIds,abstract,citationCount,openAccessPdf&limit=20`
- 无需 key，限速约 1 req/s，返回 429 时退避重试。

### Crossref（DOI / 期刊元数据，跨学科）
- `https://api.crossref.org/works?query=<关键词>&rows=20&select=DOI,title,author,container-title,published,URL`
- 无需 key，适合拿正式出版信息与 DOI。

### OpenAlex（跨学科，覆盖广，无需 key）
- `https://api.openalex.org/works?search=<关键词>&per-page=20&mailto=<你的邮箱>`
- 返回 JSON，字段丰富（`title` / `authorships` / `publication_year` / `primary_location` / `doi` / `abstract_inverted_index`）。

### PubMed E-utilities（生物医学）
- 搜索：`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=<关键词>&retmax=20&retmode=json`
- 取摘要：`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=<PMID>&retmode=json`
- 无需 key，限速 3 req/s（无 key 时）。

### DBLP（计算机科学会议 / 期刊书目）
- `https://dblp.org/search/publ/api?q=<关键词>&format=json&h=20`

## 检索示例（curl）

```bash
curl -s "https://api.semanticscholar.org/graph/v1/paper/search?query=attention+mechanism&fields=title,authors,year,venue,externalIds,citationCount&limit=10"
```

## 找 GitHub 仓库

- WebSearch：`"<论文名>" github` 或 `<作者> github <方法名>`。
- 论文里出现的「Code / Implementation / GitHub」链接优先。
- 只在确认存在时写进报告；找不到就写「无」，不要猜测。

## 去重与筛选

- 按 DOI 或标题去重（跨源会重复）。
- 优先主流期刊 / 顶会（结合 venue 与引用数权衡）。
- 保留 1–3 篇跨领域相似工作（方法相近但领域不同）。

## 诚实

- 每次检索注明使用的源与局限；未找到的部分如实写出。
