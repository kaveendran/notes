# 01 — Core Primitives: Messages, Models, Prompts, OutputParsers

> **Everything in LangChain is built on four primitives.** Master these and every chain, agent, and graph becomes readable.

---

## 1.1 Messages — The Currency of LLM Communication

LangChain standardises all LLM communication through `BaseMessage` subclasses. Every model speaks this language regardless of provider.

```python
from langchain_core.messages import (
    HumanMessage,
    AIMessage,
    SystemMessage,
    ToolMessage,
    AIMessageChunk,   # for streaming
)

# HumanMessage — user input
msg = HumanMessage(content="What is the capital of France?")

# SystemMessage — system prompt / instructions
sys = SystemMessage(content="You are a geography expert.")

# AIMessage — model response
ai = AIMessage(
    content="Paris is the capital of France.",
    usage_metadata={"input_tokens": 15, "output_tokens": 8}
)

# AIMessage with tool calls
ai_with_tools = AIMessage(
    content="",
    tool_calls=[{
        "name": "web_search",
        "args": {"query": "capital of France"},
        "id": "call_abc123",
        "type": "tool_call"
    }]
)

# ToolMessage — result of a tool call
tool_result = ToolMessage(
    content="Paris",
    tool_call_id="call_abc123"  # Must match the AIMessage tool_call id
)
```

### Message content formats

```python
# Simple string content
HumanMessage(content="Hello")

# Multi-modal content (list of content parts)
HumanMessage(content=[
    {"type": "text", "text": "What's in this image?"},
    {"type": "image_url", "image_url": {"url": "https://example.com/img.jpg"}},
])

# Image from base64
import base64
with open("image.png", "rb") as f:
    image_b64 = base64.b64encode(f.read()).decode()

HumanMessage(content=[
    {"type": "text", "text": "Describe this"},
    {"type": "image_url", "image_url": {
        "url": f"data:image/png;base64,{image_b64}"
    }}
])
```

---

## 1.2 Chat Models — Calling LLMs

```python
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    temperature=0,          # 0 = deterministic
    timeout=60,             # Request timeout
    max_retries=2,          # Auto-retry on rate limits
)

# Basic invoke
response = llm.invoke([
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="Hello, who are you?")
])

print(type(response))          # <class 'AIMessage'>
print(response.content)        # "I'm Claude..."
print(response.usage_metadata) # {input_tokens: X, output_tokens: Y}

# Batch invoke (runs in parallel)
responses = llm.batch([
    [HumanMessage(content="What is 2+2?")],
    [HumanMessage(content="What is 3+3?")],
])

# Async invoke
import asyncio
response = asyncio.run(llm.ainvoke([HumanMessage(content="Hello")]))

# Stream
for chunk in llm.stream([HumanMessage(content="Count to 5")]):
    print(chunk.content, end="", flush=True)
```

### Model configuration and overrides

```python
# Configuration at call time (overrides defaults)
response = llm.invoke(
    [HumanMessage(content="Be creative")],
    config={"configurable": {"temperature": 0.9}}  # Override for this call
)

# Bind permanent configuration
creative_llm = llm.with_config({"run_name": "creative-response"})

# Bind stop sequences
stopping_llm = llm.bind(stop=["\n\n", "END"])
```

---

## 1.3 Prompt Templates

Prompt templates are reusable, parameterised prompts. They separate the prompt structure from the data.

```python
from langchain_core.prompts import (
    ChatPromptTemplate,
    SystemMessagePromptTemplate,
    HumanMessagePromptTemplate,
    MessagesPlaceholder,
    PromptTemplate,        # For completion models
)

# Simple chat prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} expert. Answer questions about {domain}."),
    ("human", "{question}"),
])

# Format it
formatted = prompt.invoke({
    "role": "cybersecurity",
    "domain": "network security",
    "question": "What is SQL injection?"
})
print(formatted.messages)
# [SystemMessage(content="You are a cybersecurity expert..."), 
#  HumanMessage(content="What is SQL injection?")]

# MessagesPlaceholder — for dynamic message lists (conversation history)
prompt_with_history = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder(variable_name="chat_history"),  # Insert list here
    ("human", "{input}"),
])

formatted = prompt_with_history.invoke({
    "chat_history": [
        HumanMessage(content="My name is Alice"),
        AIMessage(content="Nice to meet you Alice!"),
    ],
    "input": "What's my name?"
})

# Few-shot prompts
from langchain_core.prompts import FewShotChatMessagePromptTemplate

examples = [
    {"input": "2+2", "output": "4"},
    {"input": "10/2", "output": "5"},
]

example_prompt = ChatPromptTemplate.from_messages([
    ("human", "{input}"),
    ("ai", "{output}"),
])

few_shot = FewShotChatMessagePromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
)

final_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a calculator."),
    few_shot,
    ("human", "{input}"),
])
```

---

## 1.4 Output Parsers — Structuring LLM Output

Raw LLM output is a string. Output parsers transform it into structured data.

```python
from langchain_core.output_parsers import (
    StrOutputParser,       # Pass through as string
    JsonOutputParser,      # Parse JSON
    PydanticOutputParser,  # Parse into Pydantic model
    CommaSeparatedListOutputParser,
)

# StrOutputParser — simplest, just returns the string
parser = StrOutputParser()
result = parser.invoke(AIMessage(content="Hello world"))
print(result)  # "Hello world"

# JsonOutputParser — parses JSON from response
from langchain_core.output_parsers import JsonOutputParser

json_parser = JsonOutputParser()

prompt = ChatPromptTemplate.from_messages([
    ("system", "Always respond with valid JSON."),
    ("human", "Give me a person with name and age. {format_instructions}"),
]).partial(format_instructions=json_parser.get_format_instructions())

chain = prompt | llm | json_parser
result = chain.invoke({})
print(result)  # {"name": "Alice", "age": 30}
```

### Pydantic Output Parser (most useful in production)

```python
from pydantic import BaseModel, Field
from langchain_core.output_parsers import PydanticOutputParser
from typing import Optional

class PersonInfo(BaseModel):
    name: str = Field(description="The person's full name")
    age: int = Field(description="Age in years", ge=0, le=150)
    occupation: str = Field(description="Their job or role")
    key_skills: list[str] = Field(description="Top 3-5 skills")
    summary: Optional[str] = Field(default=None, description="One sentence summary")

parser = PydanticOutputParser(pydantic_object=PersonInfo)

prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract structured information from the text.\n{format_instructions}"),
    ("human", "{text}"),
]).partial(format_instructions=parser.get_format_instructions())

chain = prompt | llm | parser

result = chain.invoke({
    "text": "John Smith is a 35-year-old software engineer who specializes in Python, "
            "distributed systems, and machine learning infrastructure."
})

print(type(result))              # <class 'PersonInfo'>
print(result.name)               # "John Smith"
print(result.age)                # 35
print(result.key_skills)         # ["Python", "distributed systems", ...]
```

### Structured Output (recommended — uses model's native JSON mode)

```python
# Better than output parsers for most use cases
# Uses the model's native structured output, not post-processing

class CompanyAnalysis(BaseModel):
    company_name: str
    industry: str
    main_products: list[str]
    founded_year: Optional[int]
    competitive_advantage: str

# structured_llm will ALWAYS return a CompanyAnalysis object
structured_llm = llm.with_structured_output(CompanyAnalysis)

result = structured_llm.invoke(
    "Tell me about Anthropic, the AI safety company."
)
print(result.company_name)          # "Anthropic"
print(result.competitive_advantage) # "Constitutional AI..."
```

---

## 1.5 The Runnable Interface — How Everything Connects

Every LangChain object (prompts, models, parsers, retrievers) implements `Runnable`. This means they all have the same interface:

```python
# These methods work on EVERYTHING
component.invoke(input)          # Synchronous call
component.ainvoke(input)         # Async call
component.batch([i1, i2, i3])   # Parallel batch
component.abatch([i1, i2, i3])  # Async batch
component.stream(input)          # Streaming
component.astream(input)         # Async streaming
```

Because everything is `Runnable`, you can compose them with `|`:

```python
chain = prompt | llm | parser

# This is equivalent to:
# output = parser.invoke(llm.invoke(prompt.invoke(input)))
```

---

## Quick Reference Card

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage, ToolMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser, JsonOutputParser, PydanticOutputParser
from pydantic import BaseModel, Field

# 1. Create model
llm = ChatAnthropic(model="claude-sonnet-4-6")

# 2. Create prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are an expert in {domain}."),
    MessagesPlaceholder("history"),
    ("human", "{question}")
])

# 3. Create parser
parser = StrOutputParser()

# 4. Chain them
chain = prompt | llm | parser

# 5. Invoke
result = chain.invoke({
    "domain": "machine learning",
    "history": [],
    "question": "Explain gradient descent"
})
```

---

*Prev: [[00_ECOSYSTEM_OVERVIEW]] | Next: [[02_LCEL_AND_RUNNABLES]]*
