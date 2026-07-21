# 02 — LCEL & Runnables: The Pipe Operator and Composition Patterns

> **LCEL (LangChain Expression Language)** is the `|` pipe operator. It lets you compose LangChain components into pipelines that are lazy, streaming-native, parallel-by-default, and observable. Understanding it deeply is non-negotiable.

---

## 2.1 The Pipe Operator

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatAnthropic(model="claude-sonnet-4-6")

# Three components composed into one chain
chain = (
    ChatPromptTemplate.from_messages([("human", "Summarize: {text}")])
    | llm
    | StrOutputParser()
)

# The chain is itself a Runnable
result = chain.invoke({"text": "Long article text here..."})

# Streaming works automatically
for token in chain.stream({"text": "Long article text here..."}):
    print(token, end="", flush=True)

# Batch runs all in parallel
results = chain.batch([
    {"text": "Article 1..."},
    {"text": "Article 2..."},
    {"text": "Article 3..."},
])
```

---

## 2.2 RunnablePassthrough — Passing Data Through

`RunnablePassthrough` passes input unchanged. Critical for branching pipelines where you need to preserve original input while also transforming it.

```python
from langchain_core.runnables import RunnablePassthrough

# Problem: you need both the original question AND the retrieved context
# in your prompt, but the retriever only accepts the question as input

retriever = vector_store.as_retriever()

rag_chain = (
    {
        "context": retriever,          # Question → retrieved docs
        "question": RunnablePassthrough()  # Question → question (unchanged)
    }
    | prompt
    | llm
    | StrOutputParser()
)

# When you invoke:
# Input: "What is RAG?"
# "context" branch: retriever.invoke("What is RAG?") → [doc1, doc2, ...]
# "question" branch: RunnablePassthrough().invoke("What is RAG?") → "What is RAG?"
# Both go into the prompt

result = rag_chain.invoke("What is RAG?")
```

### RunnablePassthrough.assign — Add fields to a dict

```python
from langchain_core.runnables import RunnablePassthrough

# Add computed fields to a passing dict
chain = RunnablePassthrough.assign(
    word_count=lambda x: len(x["text"].split()),
    char_count=lambda x: len(x["text"]),
    uppercased=lambda x: x["text"].upper()
)

result = chain.invoke({"text": "Hello world from LangChain"})
print(result)
# {
#   "text": "Hello world from LangChain",  ← original preserved
#   "word_count": 5,                        ← added
#   "char_count": 26,                       ← added
#   "uppercased": "HELLO WORLD FROM LANGCHAIN"  ← added
# }
```

---

## 2.3 RunnableParallel — Run Multiple Chains Simultaneously

```python
from langchain_core.runnables import RunnableParallel

# Run two chains in parallel, combine outputs
parallel_chain = RunnableParallel(
    summary=summary_chain,          # Run this
    key_points=key_points_chain,    # AND this simultaneously
    sentiment=sentiment_chain       # AND this simultaneously
)

result = parallel_chain.invoke({"text": "Long article..."})
print(result)
# {
#   "summary": "...",
#   "key_points": ["...", "..."],
#   "sentiment": "positive"
# }
# All three ran in parallel — total time = slowest chain, not sum
```

### Dict syntax for parallel (preferred)

```python
# Dict syntax is sugar for RunnableParallel
chain = (
    {"summary": summary_chain, "sentiment": sentiment_chain}
    | combine_prompt
    | llm
    | StrOutputParser()
)
```

---

## 2.4 RunnableLambda — Wrap Any Function

```python
from langchain_core.runnables import RunnableLambda

# Wrap a regular Python function as a Runnable
def preprocess(text: str) -> str:
    return text.strip().lower()

runnable_preprocess = RunnableLambda(preprocess)

chain = runnable_preprocess | prompt | llm | StrOutputParser()

# Lambda syntax (shorter)
chain = (
    RunnableLambda(lambda x: {"text": x.strip().lower()})
    | prompt
    | llm
    | StrOutputParser()
)
```

---

## 2.5 RunnableBranch — Conditional Logic

```python
from langchain_core.runnables import RunnableBranch

# Route to different chains based on input
branch = RunnableBranch(
    # (condition, chain_if_true)
    (lambda x: "code" in x["question"].lower(), code_chain),
    (lambda x: "math" in x["question"].lower(), math_chain),
    # default (no condition)
    general_chain
)

result = branch.invoke({"question": "Write a Python function to sort a list"})
# Routes to code_chain because "code" is in the question
```

---

## 2.6 RunnableWithMessageHistory — Automatic History Management

```python
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.chat_history import InMemoryChatMessageHistory

# Base chain (no history awareness)
base_chain = prompt | llm | StrOutputParser()

# Store for conversation histories
store = {}

def get_history(session_id: str) -> InMemoryChatMessageHistory:
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

# Wrap to add automatic history management
chain_with_history = RunnableWithMessageHistory(
    base_chain,
    get_history,
    input_messages_key="input",           # Which key is the new message
    history_messages_key="chat_history",   # Where to inject history in prompt
)

# Multi-turn conversation
config = {"configurable": {"session_id": "user_123"}}

r1 = chain_with_history.invoke({"input": "My name is Alice"}, config=config)
r2 = chain_with_history.invoke({"input": "What's my name?"}, config=config)
# r2 correctly answers "Alice" because history was injected
```

---

## 2.7 Retries and Fallbacks

```python
# Retry on failure
chain_with_retry = llm.with_retry(
    retry_if_exception_type=(RateLimitError, ServiceUnavailableError),
    stop_after_attempt=3,
    wait_exponential_jitter=True
)

# Fallback to another model if primary fails
claude = ChatAnthropic(model="claude-sonnet-4-6")
gpt4 = ChatOpenAI(model="gpt-4o")

chain_with_fallback = (
    prompt 
    | claude.with_fallbacks([gpt4])  # Falls back to GPT-4 if Claude fails
    | StrOutputParser()
)
```

---

## 2.8 Inspecting Chains

```python
# See what a chain expects as input
print(chain.input_schema.schema())

# See what a chain outputs
print(chain.output_schema.schema())

# Pretty-print the chain structure
chain.get_graph().print_ascii()

# Run with verbose logging
result = chain.invoke(
    {"text": "hello"},
    config={"callbacks": [ConsoleCallbackHandler()]}
)
```

---

## 2.9 Full Pipeline Examples

### RAG pipeline (full example)

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

llm = ChatAnthropic(model="claude-sonnet-4-6")

prompt = ChatPromptTemplate.from_messages([
    ("system", """Answer the question using only the provided context.
If you can't answer from the context, say "I don't have that information."

Context:
{context}"""),
    ("human", "{question}")
])

def format_docs(docs):
    return "\n\n".join(doc.page_content for doc in docs)

# retriever = your_vector_store.as_retriever()

rag_chain = (
    {
        "context": retriever | format_docs,
        "question": RunnablePassthrough()
    }
    | prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("What is the company's refund policy?")
```

### Multi-step reasoning pipeline

```python
# Step 1: Identify the type of question
classify_prompt = ChatPromptTemplate.from_messages([
    ("system", "Classify: factual, opinion, or calculation. Reply with one word."),
    ("human", "{question}")
])

# Step 2: Different handlers per type
factual_chain = (
    ChatPromptTemplate.from_messages([("human", "Fact-check: {question}")]) 
    | llm | StrOutputParser()
)
opinion_chain = (
    ChatPromptTemplate.from_messages([("human", "Give balanced view: {question}")]) 
    | llm | StrOutputParser()
)
calc_chain = (
    ChatPromptTemplate.from_messages([("human", "Calculate step by step: {question}")]) 
    | llm | StrOutputParser()
)

# Route based on classification
def route(input):
    if "factual" in input["type"].lower():
        return factual_chain
    elif "opinion" in input["type"].lower():
        return opinion_chain
    else:
        return calc_chain

full_chain = (
    {"question": RunnablePassthrough(), 
     "type": classify_prompt | llm | StrOutputParser()}
    | RunnableLambda(route)
)

result = full_chain.invoke("Is the earth flat?")
```

---

## Key Insights

1. **`|` is just `.invoke()` chaining** — `A | B | C` means `C.invoke(B.invoke(A.invoke(input)))`. Understanding this removes all mystery.
2. **Dict syntax creates `RunnableParallel`** — `{"a": chain_a, "b": chain_b}` runs both in parallel and returns `{"a": result_a, "b": result_b}`.
3. **Every component can stream** — if you use `|`, you get streaming for free. Use `.stream()` at any point.
4. **`RunnablePassthrough` is required for RAG** — the retriever needs the raw question, not a formatted prompt. `RunnablePassthrough` keeps it raw while the dict syntax handles both branches.

---

*Prev: [[01_CORE_PRIMITIVES]] | Next: [[03_RETRIEVERS_AND_RAG]]*
