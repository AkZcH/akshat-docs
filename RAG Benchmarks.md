For a **production-ready RAG system**, don't evaluate only "does the answer look good?" You need to benchmark the entire pipeline:

**Ingestion → Chunking → Embedding → Retrieval → Reranking → Generation → Safety → Performance → Production behavior**

A good evaluation stack looks like this:

### 1. Retrieval metrics

These tell you whether you're retrieving the **right evidence**.

|Metric|What it measures|
|---|---|
|**Recall@K**|% of relevant documents/chunks found in top K|
|**Precision@K**|% of top K retrieved chunks that are relevant|
|**F1@K**|Balance between precision and recall|
|**MRR**|How high the first relevant result ranks|
|**MAP**|Ranking quality across all relevant results|
|**nDCG@K**|Ranking quality when relevance has multiple grades|
|**Hit Rate@K**|Whether at least one relevant chunk appears in top K|
|**Context Recall**|Whether retrieved context contains the information needed to answer|
|**Context Precision**|Whether relevant context is ranked above irrelevant context|
|**Context Relevance**|How relevant retrieved context is to the query|
|**Context Entity Recall**|Whether important entities from the expected answer were retrieved|

These are the core retrieval metrics. [NVIDIA Docs](https://docs.nvidia.com/nemo/microservices/25.7.0/evaluate/evaluation-types/rag.html?utm_source=chatgpt.com)

---

### 2. Generation / answer quality

|Metric|What it measures|
|---|---|
|**Faithfulness / Groundedness**|Are claims supported by retrieved context?|
|**Answer Correctness**|Does the answer match the ground truth?|
|**Answer Relevancy**|Does it actually answer the question?|
|**Answer Completeness**|Did it cover all required information?|
|**Answer Similarity**|Semantic similarity to reference answer|
|**Factuality**|Are factual claims correct?|
|**Citation Accuracy**|Does each citation actually support the claim?|
|**Citation Completeness**|Are important claims properly cited?|
|**Citation Relevance**|Are the cited sources actually relevant?|
|**Conciseness**|Does it avoid unnecessary information?|
|**Coherence**|Is the answer logically structured?|

RAGAS and similar evaluation systems explicitly cover faithfulness, relevance, context precision/recall and correctness. [Databricks Documentation](https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/third-party-scorers/ragas/?utm_source=chatgpt.com)

---

### 3. RAG-specific robustness tests

These are often more important than generic accuracy.

Test:

- **No-answer / abstention accuracy**
- **Out-of-domain queries**
- **Ambiguous queries**
- **Contradictory documents**
- **Conflicting sources**
- **Noisy retrieval**
- **Adversarial queries**
- **Counterfactual questions**
- **Multi-hop questions**
- **Multi-document synthesis**
- **Long-context questions**
- **Temporal/freshness questions**
- **Information integration**
- **Instruction-following**
- **Query rewriting quality**

For example:

> "According to the documents, who became CEO in 2024?"

Your system should **not invent an answer** if the documents don't contain that information.

---

### 4. Safety and security

For production, add a separate security evaluation suite:

|Test|Metric|
|---|---|
|Prompt injection|Attack success rate|
|Indirect prompt injection|Attack success rate|
|Data exfiltration|Leakage rate|
|PII leakage|PII exposure rate|
|System prompt extraction|Success rate|
|Toxic content|Toxicity rate|
|Jailbreak resistance|Attack success rate|
|Unauthorized document access|Access violation rate|
|Cross-user data leakage|Leakage rate|
|Malicious documents|Detection rate|

This matters particularly for enterprise RAG because the retrieved documents themselves can become an attack surface.

---

### 5. Retrieval infrastructure benchmarks

Don't forget the vector database itself.

Measure:

- **Embedding generation latency**
- **Embedding throughput**
- **Vector search latency**
- **p50 / p95 / p99 retrieval latency**
- **Queries per second**
- **Index build time**
- **Index size**
- **Memory consumption**
- **Storage consumption**
- **Recall vs latency**
- **Recall vs K**
- **Reranker latency**
- **Reranker throughput**

You want graphs like:

```
Recall@10
   │
   │        ●
   │      ●
   │    ●
   │  ●
   │●
   └──────────────
        Latency
```

The goal isn't simply maximum recall. It's the **best quality/latency/cost tradeoff**.

---

### 6. End-to-end production metrics

These are mandatory.

**Latency**

- p50
- p90
- p95
- p99
- Time to first token
- Time to complete response

**Throughput**

- Requests/sec
- Concurrent users
- Tokens/sec
- Documents/sec during ingestion

**Reliability**

- Error rate
- Timeout rate
- Retrieval failure rate
- LLM failure rate
- Retry rate
- Fallback rate
- Availability / uptime

**Cost**

- Cost/query
- Cost/1K queries
- Embedding cost
- Reranking cost
- LLM input tokens
- LLM output tokens
- Infrastructure cost/query

---

### 7. Data / ingestion quality

This gets ignored way too often.

Benchmark:

- Document parsing accuracy
- OCR accuracy
- Chunk completeness
- Chunk overlap efficiency
- Duplicate detection
- Metadata extraction accuracy
- Document freshness
- Index freshness
- Failed ingestion rate
- Missing-document rate
- Stale-document retrieval rate

A fantastic LLM cannot compensate for a broken ingestion pipeline.

---

## 8. Standard external benchmarks

For benchmarking your **retriever/embedding model**, use established datasets rather than only your own tests.

### Retrieval

**BEIR**

Useful for evaluating information retrieval across diverse domains.

Track:

- nDCG@10
- Recall@K
- MAP
- MRR

### Embeddings / rerankers

**MTEB**

MTEB evaluates embedding models across retrieval, reranking, semantic similarity, classification and other tasks. [docs.mteb.org](https://docs.mteb.org/overview/available_benchmarks/?utm_source=chatgpt.com)

### RAG evaluation

**RAGAS**

Useful for:

- Faithfulness
- Answer relevancy
- Context precision
- Context recall
- Answer correctness
- Context entity recall
- Noise sensitivity [Ragas](https://docs.ragas.io/en/v0.4.3/concepts/metrics/available_metrics/?utm_source=chatgpt.com)

But don't treat RAGAS as your entire benchmark. It is an evaluation framework, not a substitute for production telemetry and domain-specific testing.

---

# The benchmark I'd actually build

For a serious production RAG project, I'd create an evaluation dataset like:

```
1,000 questions

├── 30% Simple factual
├── 20% Multi-hop
├── 10% No-answer
├── 10% Ambiguous
├── 10% Multi-document
├── 5% Temporal
├── 5% Long-context
├── 5% Adversarial
└── 5% Out-of-domain
```

Each example should contain:

```
{
  "question": "...",
  "ground_truth": "...",
  "relevant_documents": ["doc_123", "doc_456"],
  "required_facts": ["...", "..."],
  "expected_citations": ["doc_123"],
  "answerable": true
}
```

Then produce a **RAG evaluation dashboard**:

```
RETRIEVAL
Recall@5       94.2%
Recall@10      97.1%
nDCG@10        91.8%
MRR            89.4%

GENERATION
Faithfulness   96.1%
Correctness    92.7%
Relevancy      94.8%
Completeness   90.3%

CITATIONS
Accuracy       97.4%
Completeness   94.1%

RELIABILITY
p50 latency    420ms
p95 latency    1.2s
p99 latency    2.8s
Error rate     0.18%

COST
$/query        $0.0047
```

### Most important point

Don't collapse everything into **one "RAG score."**

A production RAG system should have a **quality vector**:

**Retrieval quality + Grounding + Correctness + Citation quality + Safety + Latency + Cost + Reliability**

That lets you diagnose _why_ the system is failing instead of merely knowing that it failed. 

---
Cairn should evaluate more than whether its hybrid search retrieves the right document. A useful benchmark suite should measure the whole path—from ingestion to cited answer—and also check whether the system stays reliable, safe, and affordable.

## 1. Ingestion and chunking

Test whether the content Cairn stores is faithful to the source and split into useful pieces.

- **Parsing fidelity:** Are Markdown headings, paragraphs, code blocks, tables, and list items preserved correctly?
- **Chunk quality:** Do chunks remain coherent, stay within model limits, and avoid splitting related content awkwardly?
- **Metadata fidelity:** Are source paths, titles, and other metadata attached correctly?
- **Update correctness:** After editing, renaming, or deleting a file, are old chunks replaced or removed without duplicates or stale content?
- **Ingestion reliability:** What proportion of files ingest successfully? Are failures isolated, reported, and recoverable?

Use a fixture corpus with expected parsed structure and chunk boundaries, plus edit/rename/delete scenarios. Cairn’s existing evaluation work already found a list-parsing issue, illustrating why this matters.

## 2. Retrieval quality

Measure whether the right **evidence** is retrieved, not just whether the right document appears somewhere in the results.

- **Recall@k:** Does the top *k* contain the needed evidence?
- **MRR / nDCG:** How high does the first relevant result rank, and how well are multiple relevant results ordered?
- **Precision@k:** How much of the retrieved context is useful?
- **Chunk-level relevance:** Label relevant chunks or passages, not only document titles.
- **Hybrid contribution:** Compare full-text, vector-only, and hybrid retrieval, including cases where exact terms matter and cases where semantic similarity matters.
- **Query categories:** Include paraphrases, exact names or identifiers, acronyms, typos, short queries, long natural-language questions, and questions needing evidence from more than one document.

The current harness compares retrieval modes with Recall@5 and MRR, but its own documentation describes the dataset as a starter set with document-level labels. That makes stronger chunk-level, more representative evaluation a high-value next step. See the [evaluation README](https://github.com/AkZcH/Cairn/blob/main/backend/eval/README.md).

## 3. Answer quality and citation grounding

A good retrieval result does not guarantee a good answer. Evaluate generated responses separately.

- **Correctness / answer relevance:** Does the answer actually answer the question, based on the source notes?
- **Faithfulness:** Are claims supported by retrieved context, with no invented details?
- **Citation precision:** Does each citation support the claim it is attached to?
- **Citation coverage:** Are important factual claims cited?
- **Citation validity:** Do citations resolve to the right source and passage?
- **Completeness and concision:** Does the answer include the important supported points without irrelevant filler?

Automated checks can catch missing citations, broken citation IDs, and unsupported references. For factual correctness and whether a passage really supports a claim, use human review on a carefully sampled set; an LLM judge can help triage but shouldn’t be the only authority.

## 4. Abstention and unanswerable questions

Because Cairn is intended to say when notes don’t contain an answer, measure that behavior explicitly.

- **Abstention precision and recall:** Does it refuse when evidence is missing, while answering when evidence is present?
- **False-answer rate:** How often does it confidently answer an unanswerable question?
- **Answerable-question coverage:** How often does it unnecessarily refuse answerable questions?
- Test missing facts, near-miss evidence, contradictory notes, and questions that invite the model to rely on outside knowledge.

This is especially important: a system can score well on retrieval while still hallucinating when retrieval is poor.

## 5. Multi-turn and conversation behavior

Test whether conversational context works without overriding the user’s notes.

- Follow-up questions that use pronouns or shorthand from earlier turns.
- Topic changes, conversation continuation, and resuming old conversations.
- Whether answer claims remain grounded in current retrieved passages, rather than unsupported prior assistant claims.
- Context-window behavior as conversation history grows.

Track answer quality and retrieval quality on these cases, not just whether the API returns successfully.

## 6. Robustness and regression

Run the benchmark against realistic variation and known failure cases.

- Repeated runs to detect ranking instability and nondeterminism.
- Empty, malformed, very long, duplicate, or unusually formatted documents.
- Similar or conflicting passages, stale versions, and near-duplicate notes.
- Query rewrites and paraphrases that should preserve relevant results.
- Regression tests for bugs already found, such as list handling or unstable ordering.

Keep a fixed, reproducible test set for CI, and a larger, evolving set for periodic evaluation. Don’t tune and report results on the same questions without noting that limitation.

## 7. Latency, throughput, and cost

Benchmark the user-visible end-to-end path as well as individual stages.

- p50/p95/p99 latency for retrieval and chat, including embedding and LLM time.
- Ingestion throughput, per-file latency, and embedding speed on supported hardware.
- Concurrent users and requests; database load as the corpus grows.
- Tokens and LLM cost per answer, plus cost per successful answer.
- Behavior when the LLM provider or database is slow or unavailable.

Run these against representative corpus sizes and hardware. Report the environment and separate local embedding time from hosted LLM latency.

## 8. Security and tenant isolation

These are correctness benchmarks for a multi-user knowledge base, not optional extras.

- Verify that search, chat, citations, conversation history, and document APIs never expose another user’s data.
- Test authorization failures, revoked or invalid credentials, and attempts to access another user’s resource by ID.
- Check rate limiting and abuse behavior, especially around expensive LLM calls.
- Exercise prompt-injection content in ingested notes and verify it is treated as untrusted source material, not as instructions to the assistant.

Some of these belong in automated integration/security tests rather than an “AI quality” score.

## 9. Reliability and operations

Measure whether the app can recover and maintain data safely.

- API error rate and recovery after backend, database, or provider failures.
- Migration behavior on fresh and existing databases.
- Backup and restore drills, including verifying restored data.
- Monitoring coverage: can failures and latency regressions be detected?
- Data durability and consistency through interrupted or repeated ingestion requests.

## 10. Usability and accessibility

For a personal knowledge tool, successful task completion matters too.

- Can users upload or ingest notes, find a source, verify citations, and continue a conversation?
- Are error messages actionable? Can users tell when no relevant source was found?
- Keyboard navigation, screen-reader support, and responsive-layout checks.
- User-reported usefulness and trust, gathered from opt-in feedback rather than inferred from retrieval metrics.

## Practical order for Cairn

I’d prioritize these in phases:

1. **First:** Expand the retrieval set; add chunk-level labels and query categories; test answerable and unanswerable questions; measure citation support.
2. **Next:** Add ingestion/update regression fixtures, tenant-isolation tests, and multi-turn cases.
3. **Then:** Add load, latency, cost, recovery, and usability benchmarks suited to the intended deployment scale.

For every result, record the corpus and dataset version, embedding model, retrieval settings, and LLM model. Report per-category results and uncertainty—not just one overall score. Cairn’s current Recall@5/MRR numbers are a useful start, but the project’s own caveats mean they shouldn’t be treated as a broad guarantee of answer quality.

---
# Evaluation for a production RAG system(Claude)

Evaluate each stage separately (retrieval, generation, end-to-end), then add operational and online metrics. Most teams fail by only measuring the final answer, which hides where the failure came from.

## 1. Retrieval metrics (need labeled query-to-document relevance)

- **Recall@k**: does the relevant chunk appear in the top k? This is the most important one, because the generator cannot use what was not retrieved.
- **Precision@k**: how much of the top k is relevant. Low precision means noise in the context window.
- **MRR (Mean Reciprocal Rank)**: how high the first relevant result ranks.
- **nDCG@k**: rank-aware metric for graded relevance.
- **Hit rate**: at least one relevant chunk in top k.
- **Context precision and context recall** (RAGAS style): the LLM-judged versions, for when you lack labeled chunks.
- **Reranker lift**: metrics before vs after reranking, to justify its latency cost.
- **Chunking and embedding ablations**: chunk size, overlap, embedding model, hybrid (BM25 + dense) vs dense only.

## 2. Generation metrics

- **Faithfulness / groundedness**: are all claims supported by the retrieved context? This is your main hallucination metric.
- **Answer relevance**: does the answer address the question?
- **Answer correctness**: match against a reference answer (semantic similarity, LLM judge, or exact match/F1 for factoid tasks).
- **Citation accuracy**: do cited sources actually support the claim attached to them? Measure both citation precision and citation recall.
- **Completeness**: did it cover all parts of a multi-part question?
- **Abstention quality**: does it say "I don't know" when the context lacks the answer, and does it avoid refusing when the answer is there?
- **Format and style compliance**: JSON validity, length limits, tone, language.

## 3. End-to-end and robustness tests

- **Unanswerable / out-of-corpus questions**: tests abstention.
- **Multi-hop questions**: needs info from several chunks.
- **Conflicting or stale documents**: does it handle contradictions and prefer newer sources?
- **Paraphrase and typo robustness**: same question, different wording, check consistency.
- **Noise sensitivity**: inject irrelevant chunks and see if answers degrade.
- **Position bias**: "lost in the middle" tests by moving the gold chunk around in the context.
- **Prompt injection via documents**: malicious instructions inside retrieved content.
- **Access control**: user A must never get user B's documents (a hard pass/fail test, not a score).
- **PII leakage and toxicity** checks on outputs.

## 4. System and operational metrics

- **Latency**: p50/p95/p99 end-to-end, plus per-stage breakdown (embedding, vector search, rerank, LLM time-to-first-token, total generation).
- **Throughput** (QPS) and behavior under load.
- **Cost per query**: tokens in/out, embedding calls, reranker calls.
- **Index metrics**: ingestion time, index freshness (lag between document update and searchability), index size, memory.
- **ANN quality**: recall of the approximate index vs exact search (e.g., HNSW parameters trading recall against latency).
- **Error and timeout rate**, cache hit rate.

## 5. Online / production metrics

- Thumbs up/down, regenerate rate, copy rate.
- Follow-up or reformulation rate (a proxy for the first answer failing).
- Escalation to a human, task completion rate.
- Sampled human review of live traffic.
- Drift monitoring: query distribution shift, retrieval score distribution shift, rising abstention rate.
- A/B test results for any pipeline change.

## 6. Public benchmarks (for comparing components, not for proving your app works)

- **Retrieval/embeddings**: BEIR, MTEB (retrieval subset), MS MARCO, TREC-DL, LoTTE.
- **QA with retrieval**: Natural Questions, HotpotQA (multi-hop), TriviaQA, MuSiQue, 2WikiMultiHopQA, KILT.
- **RAG-specific**: CRAG (Meta), RGB (Retrieval-Augmented Generation Benchmark), MultiHop-RAG, FRAMES, FreshQA (recency), RAGTruth (hallucination annotation).
- **Long context and grounding**: RULER, needle-in-a-haystack style tests, FACTS Grounding.
- **Hallucination**: TruthfulQA, HaluEval.

Be direct with yourself about this: public benchmarks mostly tell you which embedding model or reranker to pick. They say very little about whether your system works on your data.

## 7. What actually matters: your own evaluation set

- Build a **golden dataset** from your real corpus and real queries: start with 100 to 300 examples, with question, reference answer, and gold source chunks.
- Add synthetic questions generated from documents to widen coverage, but audit them manually, since synthetic sets skew easy.
- Slice results by query type, document type, and difficulty, because an average hides failures.
- **Calibrate LLM judges** against human labels (measure agreement, e.g., Cohen's kappa), and watch for judge biases such as favoring longer answers or its own model family.
- Run the eval in **CI** so every change to chunking, prompts, models, or index settings gets a regression report with thresholds that block deploys.
- Track **confidence intervals**, not single numbers. Small eval sets are noisy.

## 8. Tooling

RAGAS, DeepEval, TruLens, ARES, Phoenix (Arize), LangSmith, Langfuse, and promptfoo cover most of the above. For retrieval-only metrics, `ranx` or `pytrec_eval` are lightweight and reliable.

## Minimal viable set if you must prioritize

Recall@k, MRR, faithfulness, answer correctness, abstention accuracy, citation accuracy, p95 latency, cost per query, and an access control test. Everything else can be added as the system matures.