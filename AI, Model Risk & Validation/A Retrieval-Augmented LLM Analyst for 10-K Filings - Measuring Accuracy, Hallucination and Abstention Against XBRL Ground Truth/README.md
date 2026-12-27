# A Retrieval-Augmented LLM Analyst for 10-K Filings: Measuring Accuracy, Hallucination and Abstention Against XBRL Ground Truth

Banks are starting to hand the first read of annual reports to language models. The question a model-risk team has to answer is simple to ask and hard to measure: when the assistant gives a number, how often is it right, and how often does it make one up?

This notebook builds a small question-answering "analyst" over the latest annual reports (Form 10-K) of 25 large U.S. companies and audits it the way a validator would. Every answer is checked against the figure the company itself tagged in XBRL.

**What it does.** The model is an open LLM, Qwen2.5-0.5B-Instruct, small enough to run on a laptop CPU. It is tested in four set-ups:

- **closed book**: the LLM answers from memory alone;
- **RAG with keyword search**: BM25 retrieves the passages;
- **RAG with hybrid search and re-ranking**: BM25 plus BGE sentence embeddings, fused and then re-ranked by a cross-encoder;
- the same hybrid set-up plus a **grounding guardrail** that rejects any number not present in the retrieved text.

The questions cover current-year and prior-year figures, plus one deliberately **unanswerable** question about a year the filing does not cover.

**Data.** SEC EDGAR (10-K documents and XBRL company facts).

**Methods.** Document chunking, BM25, dense retrieval with BGE-small, reciprocal-rank fusion and cross-encoder re-ranking (BGE-reranker). Generation is constrained by the prompt and the answers are parsed into numbers.

The evaluation uses retrieval recall@k and accuracy, hallucination and abstention rates with bootstrap confidence intervals.

---

## Why it matters

An open LLM (Qwen2.5-0.5B) answers 144 questions on 24 recent 10-K filings and every answer is graded against XBRL. Closed book it abstains on everything; BM25 retrieval reaches 29% accuracy and hybrid search with a cross-encoder re-ranker 41% [32–50%]. When the right figure is retrieved the model is correct 52% of the time; when it is not, it hallucinates 67% of the time. A grounding guardrail cuts hallucinations from 45% to 40% without losing accuracy, but column confusion and ×1000 unit errors remain — a validation template for LLM tools under model risk management.

## How to run

1. `conda activate quant-risk`. `.env` needs `SEC_USER_AGENT`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 60 minutes on CPU (cached after the first run)).

## Data sources

| Data | Source |
|---|---|
| 10-K filings (SEC EDGAR) | https://www.sec.gov/edgar/search/ |
| XBRL company facts (SEC API) | https://www.sec.gov/edgar/sec-api-documentation |
| Qwen2.5-0.5B-Instruct, BGE-small, BGE re-ranker (Hugging Face) | https://huggingface.co |

## Outputs (`outputs/`)

- `01_rag_analyst_audit.png`
- `accuracy_by_question_type.csv`
- `audit_summary.csv`
- `dashboard.html`
- `dashboard.png`
- `outcome_by_retrieval_success.csv`
- `questions_answers.csv`

## Key assumptions

- Latest 10-K per company; passages of 150 words; top 3 passages per question.
- Greedy decoding, answers in USD millions; correct if within 1% of the XBRL value.
- Unanswerable questions ask for revenue six years earlier; 95% intervals by bootstrap over questions.

## Suggested commit plan

1. `rag-10k-analyst: add 10-K download, passage chunking and XBRL question set`
2. `rag-10k-analyst: add BM25 and hybrid retrieval with re-ranking and recall`
3. `rag-10k-analyst: add closed-book and RAG answers with a grounding guardrail`
4. `rag-10k-analyst: add audit metrics, error analysis and dashboard`

## References

### Finance and regulation

- Board of Governors of the Federal Reserve System. (2011). *Supervisory guidance on model risk management* (SR 11-7). https://www.federalreserve.gov/boarddocs/srletters/2011/sr1107.htm
- European Parliament & Council of the European Union. (2024). *Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)*. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Loukas, L., Fergadiotis, M., Chalkidis, I., Spyropoulou, E., Malakasiotis, P., Androutsopoulos, I., & Paliouras, G. (2022). FiNER: Financial numeric entity recognition for XBRL tagging. In *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics*. https://doi.org/10.18653/v1/2022.acl-long.303

### Machine learning and deep learning

- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., … Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33*. https://arxiv.org/abs/2005.11401
- Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval, 3*(4), 333–389. https://doi.org/10.1561/1500000019
- Cormack, G. V., Clarke, C. L. A., & Buettcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. In *Proceedings of the 32nd International ACM SIGIR Conference*. https://doi.org/10.1145/1571941.1572114
- Xiao, S., Liu, Z., Zhang, P., & Muennighoff, N. (2023). C-Pack: Packed resources for general Chinese embeddings. *arXiv*. https://arxiv.org/abs/2309.07597
- Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., … Fung, P. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys, 55*(12), 1–38. https://doi.org/10.1145/3571730
- Islam, P., Kannappan, A., Kiela, D., Qian, R., Scherrer, N., & Vidgen, B. (2023). FinanceBench: A new benchmark for financial question answering. *arXiv*. https://arxiv.org/abs/2311.11944
- Qwen Team. (2024). Qwen2.5 technical report. *arXiv*. https://arxiv.org/abs/2412.15115
