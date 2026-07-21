# Month 7 — LLM Engineering: Transformers + RAG + Fine-Tuning

**Why:** LLM-specific demand jumped 340% since 2023. Agentic AI postings rose ~1,000% in one year. This is the highest-value sub-skill in ML right now.

---

## Week 1 — Transformer Architecture (You Must Understand This)

### Why It Matters
You cannot fine-tune or debug LLMs effectively if you treat them as black boxes. Every production issue (hallucinations, attention limits, context window costs) traces back to architecture choices.

### What to Learn
- **Self-attention mechanism:** Query, Key, Value matrices. `Attention(Q,K,V) = softmax(QK^T / sqrt(d_k))V`
- **Multi-head attention:** Why multiple heads, what each head can learn
- **Positional encoding:** Absolute vs rotary (RoPE) vs ALiBi — how the model knows token order
- **Feed-forward layers:** Two linear layers with GELU activation between attention layers
- **Layer normalization:** Pre-norm (GPT) vs post-norm (original BERT) — why pre-norm trains more stably
- **Residual connections:** Why they prevent vanishing gradients in deep models
- **Tokenization:** BPE (GPT), WordPiece (BERT), SentencePiece — how text becomes numbers
- **Context window:** What it actually is (KV cache size), why it costs memory
- **KV cache:** How inference reuses previous attention computations for generation efficiency

### Resource
- Andrej Karpathy — "Let's build GPT from scratch" (YouTube, free, 2 hours): WATCH THIS TWICE
- Attention Is All You Need (the original paper): https://arxiv.org/abs/1706.03762

### Practice Tasks
- [ ] Watch Karpathy's video end to end. Build the character-level GPT.
- [ ] Implement multi-head attention from scratch in PyTorch (no nn.TransformerEncoder)
- [ ] Explain in your own words: what does the KV cache do and why does it matter for inference cost?
- [ ] Tokenize a sentence manually using a Hugging Face tokenizer. Count the tokens.

### Done When
- [ ] Can draw the transformer block architecture from memory
- [ ] Can explain why long contexts cost more memory and compute

---

## Week 2 — Hugging Face Ecosystem + RAG Pipelines

### Hugging Face Essentials
- `transformers` library: `AutoTokenizer`, `AutoModel`, `AutoModelForCausalLM`, `pipeline`
- `datasets` library: loading, processing, streaming large datasets
- `PEFT` library (Parameter-Efficient Fine-Tuning): LoRA, IA3, adapter methods
- `accelerate` library: distributed training, mixed precision
- Hugging Face Hub: downloading models, pushing fine-tuned models

### RAG (Retrieval-Augmented Generation)
**Why RAG:** LLMs have static knowledge (training cutoff) and limited context windows. RAG injects relevant external knowledge at inference time.

**RAG Pipeline Architecture:**
```
User Query
  → Embedding model → Query vector
      → Vector database search (ANN: Approximate Nearest Neighbor)
          → Top-K relevant chunks retrieved
              → Prompt construction: [System] + [Context chunks] + [User query]
                  → LLM generates response grounded in retrieved context
```

**What to Learn:**
- Chunking strategies: fixed-size, sentence, semantic chunking. Why chunking strategy matters.
- Embedding models: `sentence-transformers`, `text-embedding-ada-002`, `bge-m3`
- Vector databases: Chroma (local), Weaviate, Pinecone, pgvector (Postgres extension)
- ANN algorithms: HNSW (Hierarchical Navigable Small World) — how it finds nearest neighbors fast
- Re-ranking: using a cross-encoder to re-rank retrieved results for better relevance
- Hybrid search: combining vector similarity + BM25 keyword search

### Tools
- LangChain: https://python.langchain.com/
- LangGraph: for agentic, multi-step RAG workflows
- Chroma: https://www.trychroma.com/ (easy local vector DB)
- Weaviate: https://weaviate.io/ (production-grade)

### Practice Tasks
- [ ] Build a basic RAG pipeline: ingest a PDF, chunk it, embed with sentence-transformers, store in Chroma, query it
- [ ] Compare chunking strategies: fixed-size vs semantic. Which gives better retrieval?
- [ ] Add re-ranking: use a cross-encoder to re-rank top-20 → top-5 results
- [ ] Build a LangGraph pipeline: multi-step RAG with query rewriting and self-critique

### Done When
- [ ] Can explain the difference between a dense retriever and a cross-encoder re-ranker
- [ ] Have a working RAG system that answers questions over a custom document set

---

## Week 3 — Fine-Tuning: LoRA and QLoRA

### Why Fine-Tuning (Not Just Prompting)
- Domain-specific terminology and formats that prompting can't teach
- Consistent output format (JSON schemas, specific structures)
- Reduced hallucinations on domain knowledge
- Smaller models can outperform larger ones on specific tasks when fine-tuned

### What to Learn
**Full fine-tuning:** Update all model weights. Requires massive GPU memory. Not practical for most.

**LoRA (Low-Rank Adaptation):**
- Concept: Instead of updating all weights W, learn low-rank matrices A and B such that ΔW = A×B
- Only A and B are trained (tiny compared to W). Original weights frozen.
- `r` (rank): higher rank = more parameters = more capacity but more memory
- `alpha`: scaling factor for LoRA updates
- `target_modules`: which layers to apply LoRA to (typically attention projections: q_proj, v_proj)

**QLoRA:**
- Quantize the base model to 4-bit (NF4 quantization) to fit in GPU memory
- Apply LoRA on top of the quantized model
- Enables fine-tuning 7B-13B models on a single consumer GPU (24GB VRAM)

**Training considerations:**
- Dataset format: instruction tuning format (system + user + assistant turns)
- `DataCollatorForSeq2Seq` for batching variable-length sequences
- Gradient checkpointing: trades compute for memory
- `bf16` training: better numerical range than `fp16` for large models

### Resources
- Hugging Face PEFT docs: https://huggingface.co/docs/peft
- QLoRA paper: https://arxiv.org/abs/2305.14314
- Axolotl (fine-tuning framework): https://github.com/axolotl-ai-cloud/axolotl

### Practice Tasks
- [ ] Fine-tune Llama 3.2 3B with QLoRA on a custom instruction dataset (use Colab T4 or Vast.ai A100)
- [ ] Choose a specific task: e.g., structured data extraction, domain Q&A
- [ ] Create a training dataset of 500-1000 examples in instruction format
- [ ] Train for 3 epochs. Log training loss with MLflow.
- [ ] Evaluate: compare base model vs fine-tuned model on 50 held-out examples

### Done When
- [ ] Have a fine-tuned model that measurably outperforms the base model on your chosen task
- [ ] Understand what rank and alpha do in LoRA

---

## Week 4 — LLM Evaluation + Agentic Systems

### LLM Evaluation
Vibe-checking is not evaluation. You need quantitative frameworks.

**What to Learn:**
- RAGAS: framework for evaluating RAG pipelines (faithfulness, answer relevance, context precision)
- LLM-as-judge: using a stronger model to evaluate a weaker model's outputs
- Task-specific metrics: ROUGE, BLEU (for summarization), exact match, F1 (for extraction)
- Human eval: when you need it and how to design it efficiently
- Benchmark datasets: MMLU, HumanEval, MT-Bench — what they measure and their limitations

### Agentic AI Systems
- **ReAct pattern:** Reason + Act. LLM reasons about what tool to call, calls it, observes result, reasons again.
- **Tool use:** Defining tools (function schemas), how the LLM decides which tool to call
- **LangGraph:** State machines for multi-step agent workflows. Much more controllable than simple chains.
- **Memory in agents:** Short-term (conversation), long-term (vector store), episodic (summary)
- **Multi-agent patterns:** Supervisor → Worker, hierarchical agents, debate patterns

### Practice Tasks
- [ ] Add RAGAS evaluation to your RAG pipeline from Week 2. Get baseline scores.
- [ ] Improve your pipeline (better chunking or re-ranking). Show score improvement.
- [ ] Build a LangGraph agent with 3+ tools: web search, calculator, document retrieval
- [ ] Implement basic long-term memory: agent stores summaries in a vector store between sessions

### Done When
- [ ] RAG pipeline has quantitative eval scores (not just "it seems to work")
- [ ] LangGraph agent can complete a multi-step task using multiple tools

---

## Month 7 Milestone

**A fine-tuned LLM powering a RAG agent:**
- Fine-tuned Llama model (QLoRA, specific domain)
- RAG pipeline with Weaviate, re-ranking, hybrid search
- LangGraph agent with tool use and long-term memory
- RAGAS evaluation suite with tracked metrics (MLflow)
- Everything Dockerized

This demonstrates you can go from raw data to a domain-specific AI assistant. That is worth $180K+.
