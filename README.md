![Awesome Hybrid Vector & Keyword Search Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Hybrid Vector & Keyword Search

## 🌐 Top Hybrid Vector & Keyword Search Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dense/Sparse Fusion, Reciprocal Rank Fusion & Self-Hosted Hybrid Search Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Hybrid Vector & Keyword Search**. These tools combine dense vector retrieval (semantic similarity) with sparse keyword retrieval (BM25/lexical matching) in a single query—then fuse the ranked lists—so a search for "bathroom vanity knobs" finds both the right category and the exact product code, without maintaining two separate search systems [citation:3][citation:5].

**Examples** include Elasticsearch, Vespa, Weaviate, Qdrant, Pinecone, Algolia, Typesense, Meilisearch, Marqo, Zilliz Cloud (Milvus), and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine layer**. **Elasticsearch** provides native hybrid search with dense vectors (`dense_vector` field) and sparse vectors (ELSER), plus a `retriever` API for Reciprocal Rank Fusion (RRF) [citation:1]. **Vespa** runs lexical, vector, and structured filters in one query over one index—no merging of separate result lists [citation:15]. **Weaviate** offers `relativeScoreFusion` and `rankedFusion` strategies with configurable `alpha` weighting [citation:13]. **Qdrant** supports named dense and sparse vectors with `FusionQuery` and RRF [citation:3]. **Typesense** and **Meilisearch** provide hybrid search with auto-embedding and rank fusion [citation:7][citation:8]. The gap versus SaaS is **managed operations and managed embedding pipelines**—Algolia's NeuralSearch handles embedding generation, tie-breaking, and fusion automatically [citation:6], while self-hosted engines require you to manage embedding models, index configuration, and fusion tuning.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global enterprise and vector search market is estimated at **$6.5B–$8B+ in 2026**, driven by surging enterprise adoption of Retrieval-Augmented Generation (RAG) and AI-powered discovery. The sector is **moderately fragmented**, with established search incumbents (Elasticsearch, Algolia) competing alongside specialized vector-native and unified retrieval platforms (Pinecone, Qdrant, Weaviate, Zilliz, Vespa) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Hybrid Search Capabilities | Starting Tier Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Algolia NeuralSearch](https://www.algolia.com/)** | **Keyword + semantic search merged and ranked automatically**—normalizes scores and blends via presets (`conservative`, `expanded_reach`, `default`, `custom` `semanticBlendWeight`). Zero embedding pipeline management. | `$0.50/1k searches` + `$0.40/1k records` (Grow) | `10,000 searches/mo, 50,000 records, 1 GB index` | `$2.25B valuation (~$240M ARR)` |
| **[Pinecone](https://www.pinecone.io/)** | **Hybrid search via full-text + dense/sparse vectors in one index**—supports BM25 with fuzzy/typo tolerance, server-side RRF fusion, and integrated embedding via Documents API. | `$50/mo` min spend (Standard) | `2 GB storage (~100k vectors), 1M reads/mo, 2M writes/mo` | `$750M valuation (~$25M est. ARR)` |
| **[Zilliz Cloud (Milvus)](https://zilliz.com/cloud)** | **Multi-vector hybrid search across dense and sparse fields**—simultaneously searches dense text embeddings, auto-generated BM25 sparse vectors, and image embeddings. | `$0.41/CU/hr` (Standard) | `Up to 1M vectors (5 GB), 2 collections` | `~$200M valuation (~$27M est. ARR)` |
| **[Vespa Cloud](https://vespa.ai/)** | **Unified retrieval engine**—lexical (`weakAnd`), vector (`nearestNeighbor`), sparse (`wand`), and structured filters in one YQL query over one index, plus RAG Blueprint profiles. | `$0.05/vCPU/hr` (Startup) | `$300 free trial credits, no CC required` | `$124M valuation (~$10M est. ARR)` |

## 🛠️ Open-Source GitHub Projects

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Native hybrid search with dense and sparse vectors**—`dense_vector` fields queried with approximate k-NN (HNSW), and `sparse_vector` fields using ELSER for learned sparse retrieval [citation:1]. **Hybrid query patterns**: mix a lexical `query` with a `knn` clause, or use the `retriever` API (GA in 8.16) with an `rrf` retriever that combines lexical (`standard`) and vector (`knn`) retrievers using Reciprocal Rank Fusion [citation:1]. **Three-way hybrid**: combine BM25F (`match`), kNN (`image_vector`), and sparse vectors in one `rrf` retriever—`rank_window_size` controls fusion count, `rank_constant` balances list contributions [citation:12]. **Best for**: teams already on Elasticsearch wanting hybrid search with the broadest query DSL—accepting that advanced features may require Platinum/Enterprise subscriptions.

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  **Hybrid search with automatic embedding generation**—uses embedding models (not LLMs) for semantic search—small, fast, inexpensive [citation:8]. **Smart scoring**: determines per-query whether full-text or semantic results are more relevant—precise queries ("iPhone 15 Pro Max 256GB") favor keyword; descriptive queries ("lightweight laptop for travel") favor semantic; ambiguous queries get balanced mix [citation:8]. **`semanticRatio` parameter**: default 0.5 works well for most use cases because Meilisearch's scoring handles blending intelligently [citation:8]. **Embedding pipeline**: batching, caching (only regenerated when content changes), rate limit handling, document templates via Liquid [citation:8]. **Critical caveat**: changing embedder configuration (model, provider, document template, dimensions, pooling) triggers full re-embedding of all documents—may incur significant API costs for large indexes [citation:8]. **Best for**: teams wanting automatic embedding generation and smart blending—accepting that changing embedder settings triggers full reindex.

- **[Milvus](https://github.com/milvus-io/milvus)** [![GitHub stars](https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white)](https://github.com/milvus-io/milvus/stargazers)  
  **Cloud-native distributed vector database with multi-vector hybrid search**—supports searching dense text embeddings, built-in BM25 sparse vectors, and multi-modal embeddings simultaneously with RRF and weighted rankers [citation:10]. **Best for**: teams needing high-scale, open-source multi-vector hybrid search with Kubernetes-native deployment.

- **[Qdrant](https://github.com/qdrant/qdrant)** [![GitHub stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  **Hybrid search with named dense and sparse vectors**—runs dense and sparse retrieval over the same query, then merges result lists with `FusionQuery` [citation:3]. **Sparse vectors**: BM25 with `Modifier.IDF` gives rare terms more weight than common ones [citation:3]. **Prefetch pattern**: one `Prefetch` for dense retrieval (`using="dense"`), another for sparse (`using="bm25"`), both `limit=100`, then `FusionQuery(fusion=Fusion.RRF)` merges them [citation:3]. **Server-side BM25**: `models.Document(text=query_text, model="Qdrant/bm25")` makes Qdrant compute the BM25 vector itself—no client library needed (requires v1.15.3+) [citation:14]. **Adding sparse to existing dense collection**: since v1.18, `create_vector_name` adds sparse vector without recreating collection—but existing points need re-upserting [citation:14]. **Cost of second retriever**: median query latency increased by **0.60 to 1.47 ms** in one single-request benchmark [citation:14]. **Best for**: teams wanting Rust-based vector search with explicit dense+sparse fusion—accepting the extra index and per-query cost of a second retriever.

- **[Typesense](https://github.com/typesense/typesense)** [![GitHub stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  **Hybrid search via `query_by` combining regular and auto-embedding fields**—keyword search on regular fields, semantic search on auto-embedding field, combined via rank fusion [citation:7]. **Rank fusion formula**: `0.7 * K + 0.3 * S` where K = keyword rank, S = semantic rank—adjustable via `alpha` parameter [citation:7]. **Default weights**: 0.3 for vector search rank, 0.7 for keyword search rank; `alpha: 0.8` sets 0.8 weight to vector [citation:7]. **`rerank_hybrid_matches: true`**: computes both text match and vector distance scores for all matches—more comprehensive ranking at additional computation cost [citation:7]. **`distance_threshold`**: maximum vector distance for semantic and hybrid results [citation:7]. **Best for**: teams wanting Algolia-like typo tolerance with hybrid search and transparent rank fusion—accepting no federated search.

- **[Weaviate](https://github.com/weaviate/weaviate)** [![GitHub stars](https://img.shields.io/github/stars/weaviate/weaviate?style=social&color=white)](https://github.com/weaviate/weaviate/stargazers)  
  **Hybrid search with two fusion strategies**—`relativeScoreFusion` (default from v1.24) normalizes vector and BM25 scores to a common scale (highest=1, lowest=0) and sums them; `rankedFusion` (default for v1.23 and lower) scores by position in each result list [citation:13]. **Why relativeScoreFusion**: retains more information from original searches—nuances captured in vector and keyword metrics are more likely reflected in rankings [citation:13]. **`alpha` parameter**: 0–1, controls weight of vector search results in final hybrid ranking [citation:13]. **`vectorDistance` threshold**: filters out results too dissimilar in vector space regardless of keyword score [citation:13]. **BM25F**: extended BM25 scoring across multiple weighted fields—`k1` and `b` configurable; property boosting via `title^3` [citation:2]. **Best for**: teams wanting configurable fusion strategies with transparent scoring—accepting that `relativeScoreFusion` can be sensitive to `limit` with small result sets (Weaviate mitigates by oversearching with limit 100) [citation:2].

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache-2.0 search suite**—supports hybrid search with BM25 and k-NN, plus neural search plugins. **Best for**: teams requiring permissive licensing with Elasticsearch-compatible query DSL.

- **[Vespa (open source)](https://github.com/vespa-engine/vespa)** [![GitHub stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  **Unified retrieval engine**—runs lexical search, vector nearest-neighbor, sparse retrieval, and structured filters together in a single YQL query over one distributed index [citation:15]. **Retrieval operators**: `nearestNeighbor`, `weakAnd`, `wand`, `contains`, boolean operators—each optimized for a specific strategy, all combinable in one query [citation:15]. **Hybrid retrieval in one pass**: keyword search matches exact terms and identifiers; vector search captures meaning and paraphrase—both improve quality over either alone [citation:15]. **Best for**: teams wanting the most unified retrieval architecture without maintaining separate search and vector systems—accepting operational complexity.

- **[Marqo](https://github.com/marqo-ai/marqo)** [![GitHub stars](https://img.shields.io/github/stars/marqo-ai/marqo?style=social&color=white)](https://github.com/marqo-ai/marqo/stargazers)  
  **Tensor search with hybrid RRF**—`searchMethod: HYBRID` combines semantic and keyword relevance with `hybridParameters` [citation:9]. **Default hybrid parameters**: `retrievalMethod: disjunction`, `rankingMethod: rrf`, `alpha: 0.5`, `rrfK: 60` [citation:9]. **Explicit parameters for debugging**: `alpha: 0.6`, `rrfK: 60`, `searchableAttributesTensor` vs `searchableAttributesLexical`, `rerankDepthTensor: 50`, `rerankDepthLexical: 50` [citation:9]. **Critical requirement**: top-level `searchableAttributes` must move into hybrid sub-fields (`searchableAttributesTensor` and `searchableAttributesLexical`) when using hybrid [citation:9]. **Best for**: teams wanting tensor-based hybrid search with explicit RRF tuning—accepting that Marqo is a newer project with a smaller ecosystem.

- **[Loci Search](https://crates.io/crates/loci-search)**  
  **Self-hosted search engine in Rust with SQLite storage**—keeps documents in SQLite, searches with keyword index and vector graph, returns each hit with document, revision, and source span [citation:11]. **Hybrid search default**: BM25 over in-memory postings (MaxScore pruning, top 60) + HNSW graph (150 nearest) → RRF keeps 200 candidates → reranking (92% cosine similarity + 8% IDF-weighted term coverage; identifier-like queries scored 65% term coverage) [citation:11]. **Benchmark vs Elasticsearch**: **same quality** (HotpotQA nDCG@10 0.824 vs 0.823; FiQA 0.424 vs 0.425—no statistically significant difference), **faster** (HotpotQA p95 19.2ms vs 34.3ms; FiQA 3.9ms vs 15.7ms), **smaller index** (2.69 GB vs 3.62 GB) [citation:11]. **Against Elasticsearch's own hybrid ranking** (BM25 + tuned kNN boost, no shared reranker): Loci leads HotpotQA quality too (0.824 vs 0.806 nDCG@10, 91.1% vs 88.1% Recall@100) at 20.3ms vs 35.0ms p95 [citation:11]. **Best for**: teams wanting a lightweight, self-contained Rust hybrid search engine with measured Elasticsearch parity—accepting that it is a newer project (v0.4.x) with a smaller community.

### ✨ Additional Strong Open-Source Options

- **Vespa RAG Blueprint** — Out-of-the-box hybrid retrieval + ranking profiles (hybrid, hybrid-with-gbdt, deepresearch, deepresearch-with-gbdt)—combines BM25, vector, and LightGBM ranking [citation:4]. **Best for**: teams wanting a ready-made hybrid RAG architecture on Vespa—accepting Vespa's operational complexity.

**Frameworks for building custom systems**: For **native hybrid search with the broadest query DSL**, **Elasticsearch** provides dense/sparse vector support and the `retriever` API with RRF [citation:1]. For **unified retrieval without merging separate result lists**, **Vespa** runs lexical, vector, sparse, and structured filters in one YQL query over one index [citation:15]. For **configurable fusion strategies with transparent scoring**, **Weaviate** offers `relativeScoreFusion` and `rankedFusion` with `alpha` weighting and BM25F property boosting [citation:13][citation:2]. For **explicit dense+sparse fusion with server-side BM25**, **Qdrant** provides named vectors and `FusionQuery`—accepting a second index and per-query latency cost [citation:3][citation:14]. For **automatic embedding generation and smart blending**, **Meilisearch** determines per-query whether keyword or semantic results are more relevant [citation:8]. For **measured Elasticsearch parity in a lightweight Rust engine**, **Loci Search** delivers same quality at lower latency and smaller index size [citation:11]. **No open-source project matches Algolia's zero-embedding-pipeline NeuralSearch**—Algolia handles embedding generation, tie-breaking, and fusion automatically [citation:6].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Fusion strategies are not interchangeable**: **Elasticsearch** uses `rrf` retriever for Reciprocal Rank Fusion [citation:1]. **Weaviate** defaults to `relativeScoreFusion` (normalizes scores, retains more information) but offers `rankedFusion` (rank-only) [citation:13]. **Typesense** uses `0.7 * K + 0.3 * S` rank fusion [citation:7]. **Qdrant** uses `FusionQuery(fusion=Fusion.RRF)` [citation:3]. **Marqo** uses `rankingMethod: rrf` with `alpha: 0.5`, `rrfK: 60` [citation:9]. Choose based on whether you want score-based fusion (retains metric nuances) or rank-based fusion (simpler, more stable).
- **Qdrant's second retriever has a measurable cost**: Adding BM25 as a second retriever means adding a sparse vector per point, a second index, and another search on every query—**median query latency increased by 0.60 to 1.47 ms** in one single-request benchmark [citation:14]. Measure under your own concurrency and shard layout.
- **Meilisearch's embedder changes trigger full reindex**: Changing model, provider, document template, dimensions, or pooling may reindex all documents and regenerate embeddings—**for large indexes this can take a long time and incur significant API costs** [citation:8]. `distribution` is the notable exception—changing it does not trigger reindex.
- **Marqo requires moving `searchableAttributes` into hybrid sub-fields**: Top-level `searchableAttributes` must move into `searchableAttributesTensor` and `searchableAttributesLexical` when using `searchMethod: HYBRID` [citation:9]. Failing to do so may cause unexpected search behavior.
- **Weaviate's `relativeScoreFusion` can be sensitive to `limit`**: With a small search `limit`, results can be very sensitive to the limit parameter due to score normalization—Weaviate mitigates by oversearching with limit 100 then trimming to requested limit [citation:2].
- **Loci Search's benchmark claims are paired and reproducible**: Same quality as Elasticsearch on HotpotQA and FiQA—no statistically significant difference—at lower latency and smaller index size [citation:11]. Against Elasticsearch's own hybrid ranking (BM25 + tuned kNN boost), Loci leads on HotpotQA quality too—but FiQA is a tie [citation:11]. Verify against your own corpus and query patterns.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Hybrid-Vector-Keyword-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Hybrid-Vector-Keyword-Search&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Hybrid Vector & Keyword Search**! If you found this curated list helpful for evaluating hybrid search engines, please consider **starring, forking, and sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

**Made for search engineers, ML practitioners, and platform teams evaluating hybrid vector and keyword search infrastructure.**  
Let's make hybrid search choices more open, fusion-aware, and honestly scoped.
