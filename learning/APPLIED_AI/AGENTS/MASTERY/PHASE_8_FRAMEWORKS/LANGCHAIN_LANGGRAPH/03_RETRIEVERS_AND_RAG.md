# 03 — Retrievers & RAG: Embeddings, Vector Stores, Retrieval Patterns

> **RAG (Retrieval-Augmented Generation)** is the most deployed LangChain pattern in production. This note covers everything from embeddings to advanced retrieval strategies that go beyond naive top-k cosine similarity.

---

## 3.1 The RAG Architecture

```
User Query
    │
    ▼
┌──────────────┐        ┌───────────────────────┐
│   Retriever  │◄───────│    Vector Store        │
│              │        │  (your documents,      │
│  embed query │        │   pre-embedded)        │
│  → similarity│        └───────────────────────┘
│  → top-k docs│
└──────┬───────┘
       │ retrieved docs
       ▼
┌──────────────┐
│ LLM + Prompt │  "Answer using this context: {docs} \n\n Question: {query}"
└──────┬───────┘
       │
       ▼
    Answer
```

---

## 3.2 Document Loading and Splitting

```python
from langchain_community.document_loaders import (
    TextLoader,           # .txt files
    PyPDFLoader,          # PDF files
    WebBaseLoader,        # Web pages
    DirectoryLoader,      # All files in a directory
    UnstructuredLoader,   # Any file type (needs unstructured library)
)
from langchain_text_splitters import (
    RecursiveCharacterTextSplitter,   # Best general purpose
    CharacterTextSplitter,
    TokenTextSplitter,                # Splits by token count (most accurate for LLMs)
    MarkdownHeaderTextSplitter,       # Splits on markdown headers
    SentenceTransformersTokenTextSplitter,
)

# Load a PDF
loader = PyPDFLoader("document.pdf")
pages = loader.load()
print(f"Loaded {len(pages)} pages")
print(pages[0].page_content[:200])
print(pages[0].metadata)   # {"source": "document.pdf", "page": 0}

# Load from web
web_loader = WebBaseLoader("https://docs.langchain.com/")
docs = web_loader.load()

# Split into chunks
# RecursiveCharacterTextSplitter tries to split on: \n\n, \n, " ", ""
# It preserves as much semantic meaning as possible
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,          # Max characters per chunk
    chunk_overlap=200,        # Overlap to preserve context across chunks
    length_function=len,
    add_start_index=True,     # Add position metadata
)

chunks = splitter.split_documents(pages)
print(f"Split into {len(chunks)} chunks")

# Token-based splitting (better for LLM context windows)
token_splitter = TokenTextSplitter(
    chunk_size=500,           # Max TOKENS per chunk
    chunk_overlap=50,
)
```

---

## 3.3 Embeddings and Vector Stores

```python
from langchain_openai import OpenAIEmbeddings       # Most common
from langchain_community.embeddings import HuggingFaceEmbeddings  # Free, local

# OpenAI embeddings (best quality, costs money)
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")  # 1536 dims
# embeddings = OpenAIEmbeddings(model="text-embedding-3-large")  # Better quality

# HuggingFace (free, runs locally)
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

# Generate an embedding
vector = embeddings.embed_query("What is RAG?")
print(len(vector))  # 384 or 1536 depending on model
```

### Qdrant (recommended for production)

```python
from langchain_community.vectorstores import Qdrant
from qdrant_client import QdrantClient

# In-memory (for testing)
qdrant_client = QdrantClient(":memory:")

# Persistent local
qdrant_client = QdrantClient(path="./qdrant_data")

# Remote (production)
qdrant_client = QdrantClient(
    url="https://your-cluster.qdrant.io",
    api_key="your-api-key"
)

# Create vector store from documents
vector_store = Qdrant.from_documents(
    documents=chunks,
    embedding=embeddings,
    collection_name="my_docs",
    url="http://localhost:6333",
)

# OR load existing collection
vector_store = Qdrant(
    client=qdrant_client,
    collection_name="my_docs",
    embeddings=embeddings,
)

# Add more documents
vector_store.add_documents(new_chunks)
```

### Chroma (simplest, great for development)

```python
from langchain_community.vectorstores import Chroma

# Create and persist
vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"
)
vector_store.persist()

# Load existing
vector_store = Chroma(
    persist_directory="./chroma_db",
    embedding_function=embeddings
)
```

---

## 3.4 Retriever Patterns

A retriever is anything with a `.get_relevant_documents(query)` method. Vector stores can be converted to retrievers.

```python
# Basic retriever — top k by cosine similarity
retriever = vector_store.as_retriever(
    search_type="similarity",    # default
    search_kwargs={"k": 5}       # return top 5
)

docs = retriever.invoke("What is the refund policy?")

# MMR (Maximal Marginal Relevance) — reduces redundancy
# Returns diverse results rather than the 5 most similar (which may all be duplicates)
mmr_retriever = vector_store.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 5, "fetch_k": 20, "lambda_mult": 0.5}
    # fetch_k: candidate pool size; lambda_mult: 0=max diversity, 1=max relevance
)

# Similarity score threshold — only return if above threshold
threshold_retriever = vector_store.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"score_threshold": 0.75, "k": 5}
)

# Metadata filtering — filter by document attributes
filtered_retriever = vector_store.as_retriever(
    search_kwargs={
        "k": 5,
        "filter": {"source": "legal_doc", "year": 2024}  # Only legal docs from 2024
    }
)
```

---

## 3.5 Advanced Retrieval Strategies

### Multi-Query Retriever
Generates multiple query variations, retrieves for each, deduplicates.

```python
from langchain.retrievers import MultiQueryRetriever

multi_retriever = MultiQueryRetriever.from_llm(
    retriever=vector_store.as_retriever(),
    llm=llm,
    # Internally generates 3-5 paraphrases of the query
)

docs = multi_retriever.invoke("How do I cancel my subscription?")
# Internally generates variations like:
# - "subscription cancellation process"
# - "how to end subscription"
# - "unsubscribe steps"
# Retrieves for all, deduplicates, returns union
```

### Contextual Compression Retriever
Extracts only the relevant part of each retrieved chunk.

```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import LLMChainExtractor

compressor = LLMChainExtractor.from_llm(llm)

compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=vector_store.as_retriever()
)

# Retrieved chunks are compressed to only the relevant portion
docs = compression_retriever.invoke("What is the return policy for electronics?")
```

### Ensemble Retriever (Hybrid Search — BM25 + Semantic)
Combines keyword search (BM25) with semantic search.

```python
from langchain_community.retrievers import BM25Retriever
from langchain.retrievers import EnsembleRetriever

# Keyword retriever
bm25_retriever = BM25Retriever.from_documents(chunks)
bm25_retriever.k = 5

# Semantic retriever
semantic_retriever = vector_store.as_retriever(search_kwargs={"k": 5})

# Ensemble: weighted combination (Reciprocal Rank Fusion by default)
ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, semantic_retriever],
    weights=[0.4, 0.6]  # 40% keyword, 60% semantic
)

docs = ensemble_retriever.invoke("invoice payment options")
# Better for precise queries than semantic alone
```

### Self-Query Retriever (Natural Language → Metadata Filters)
Lets users query with natural language, automatically extracts filters.

```python
from langchain.retrievers.self_query.base import SelfQueryRetriever
from langchain.chains.query_constructor.base import AttributeInfo

metadata_field_info = [
    AttributeInfo(name="year", description="Publication year", type="integer"),
    AttributeInfo(name="category", description="Document category", type="string"),
    AttributeInfo(name="author", description="Document author", type="string"),
]

self_query_retriever = SelfQueryRetriever.from_llm(
    llm=llm,
    vectorstore=vector_store,
    document_contents="Technical documentation for our product",
    metadata_field_info=metadata_field_info,
)

# LLM automatically converts this to a metadata filter
docs = self_query_retriever.invoke(
    "Show me all security documents from 2024 written by Alice"
)
# Automatically generates: filter={"year": 2024, "author": "Alice", "category": "security"}
```

---

## 3.6 Complete RAG Chain Patterns

### Pattern 1: Simple RAG (Production Baseline)

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

llm = ChatAnthropic(model="claude-sonnet-4-6")
retriever = vector_store.as_retriever(search_kwargs={"k": 5})

def format_docs(docs):
    return "\n\n---\n\n".join(
        f"Source: {doc.metadata.get('source', 'unknown')}\n{doc.page_content}"
        for doc in docs
    )

rag_prompt = ChatPromptTemplate.from_messages([
    ("system", """Answer the question using ONLY the information in the context below.
If the context doesn't contain the answer, say "I don't have that information."
Do not use prior knowledge.

Context:
{context}"""),
    ("human", "{question}")
])

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("What is the company's SLA for enterprise customers?")
```

### Pattern 2: RAG with Citations

```python
from pydantic import BaseModel

class AnswerWithSources(BaseModel):
    answer: str
    sources: list[str]  # List of source document names
    confidence: str     # "high", "medium", "low"

structured_llm = llm.with_structured_output(AnswerWithSources)

rag_with_citations = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt
    | structured_llm
)

result = rag_with_citations.invoke("What are the payment terms?")
print(result.answer)    # The answer
print(result.sources)   # ["contract_2024.pdf", "faq.pdf"]
```

### Pattern 3: Conversational RAG (with history)

```python
from langchain.chains import create_history_aware_retriever
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain

# Step 1: Reformulate question with history context
contextualize_prompt = ChatPromptTemplate.from_messages([
    ("system", """Given a chat history and latest question, reformulate the question 
as a standalone question that doesn't need the chat history. 
Return the question unchanged if no reformulation is needed."""),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])

history_aware_retriever = create_history_aware_retriever(
    llm, retriever, contextualize_prompt
)

# Step 2: Answer with retrieved context
qa_prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer using the context below.\n\n{context}"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])

question_answer_chain = create_stuff_documents_chain(llm, qa_prompt)
rag_chain = create_retrieval_chain(history_aware_retriever, question_answer_chain)

# Conversational usage
history = []
while True:
    question = input("You: ")
    result = rag_chain.invoke({"input": question, "chat_history": history})
    print(f"AI: {result['answer']}")
    history.extend([
        HumanMessage(content=question),
        AIMessage(content=result['answer'])
    ])
```

---

## Key Insights

1. **Chunk size is the most important RAG hyperparameter** — chunks too small lose context, too large include irrelevant content. 500-1000 tokens usually works. Always test on your data.
2. **MMR > top-k for most queries** — when you return the 5 most similar chunks, they're often near-duplicates. MMR trades a bit of relevance for diversity.
3. **Hybrid search (BM25 + semantic) beats semantic alone** — especially for exact matches like product names, error codes, or proper nouns. Enable it in production.
4. **Metadata filtering is free performance** — if you know the user is asking about 2024 contracts, filter before semantic search. Orders of magnitude faster.
5. **Contextual compression reduces hallucination** — raw chunks contain lots of irrelevant text. Compressing to relevant sentence reduces the chance the LLM is distracted by irrelevant context.

---

*Prev: [[02_LCEL_AND_RUNNABLES]] | Next: [[04_TOOLS_AND_TOOLKITS]]*
