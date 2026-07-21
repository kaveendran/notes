# LAB — End-to-End Agent: Customer Support System

> **Build a complete production-grade customer support agent** combining every LangChain and LangGraph concept from this section: RAG retrieval, tools, structured output, streaming, HITL, persistence, multi-agent routing, and platform-ready code.

---

## What You're Building

```
User Message
     │
     ▼
┌─────────────┐     classify intent
│  Classifier  │────────────────────────────┐
└─────────────┘                             │
     │ intent                               │
     ▼                                      ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│  FAQ Agent   │  │ Account Agent│  │Billing Agent  │
│  (RAG-based) │  │ (tools)      │  │ (tools+HITL) │
└──────┬──────┘  └──────┬───────┘  └──────┬───────┘
       │                │                  │
       └────────────────┼──────────────────┘
                        │ response
                        ▼
               ┌────────────────┐
               │ Quality Checker │ ← LLM-as-judge
               └────────┬───────┘
                        │ approved / escalate
                        ▼
                   ┌─────────┐
                   │  Output  │
                   └─────────┘
```

---

## Part 1: Setup and Dependencies

```python
# requirements.txt
# langchain-core>=0.3.0
# langchain-anthropic>=0.3.0
# langchain>=0.3.0
# langgraph>=0.3.0
# langchain-community>=0.3.0
# qdrant-client>=1.9.0
# sentence-transformers>=2.7.0

import asyncio
import operator
from typing import Annotated, Literal, Optional, TypedDict
from datetime import datetime

from langchain_anthropic import ChatAnthropic
from langchain_core.messages import (
    BaseMessage, HumanMessage, AIMessage, SystemMessage, ToolMessage
)
from langchain_core.tools import tool
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough

from langgraph.graph import StateGraph, MessagesState, END
from langgraph.prebuilt import ToolNode, create_react_agent
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import interrupt, Command

from pydantic import BaseModel, Field

llm = ChatAnthropic(model="claude-sonnet-4-6", temperature=0)
```

---

## Part 2: Knowledge Base (RAG)

```python
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings

# FAQ documents (in production, load from your documentation)
FAQ_DOCS = [
    "Our return policy allows returns within 30 days of purchase with original receipt.",
    "Shipping is free on orders over $50. Standard shipping takes 3-5 business days.",
    "You can track your order by logging into your account and visiting Order History.",
    "We accept Visa, Mastercard, American Express, and PayPal.",
    "To cancel an order, contact support within 1 hour of placing it.",
    "Products are covered by a 1-year manufacturer warranty.",
    "Our store hours are Monday-Friday 9am-6pm EST.",
    "You can contact support via email at support@company.com or call 1-800-555-0100.",
    "International shipping is available to 50+ countries. Rates vary by destination.",
    "Gift cards are available in $25, $50, $100, and $200 denominations.",
]

# Build vector store
embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")

from langchain_core.documents import Document

docs = [Document(page_content=text, metadata={"source": "faq", "idx": i})
        for i, text in enumerate(FAQ_DOCS)]

vector_store = Chroma.from_documents(docs, embeddings)
retriever = vector_store.as_retriever(search_kwargs={"k": 3})

# RAG chain for FAQ agent
def format_docs(docs):
    return "\n\n".join(f"• {doc.page_content}" for doc in docs)

faq_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a customer service FAQ specialist.
Answer the customer's question using ONLY the context below.
If the context doesn't contain the answer, say "I don't have that information in our FAQ — let me connect you with a specialist."

Context:
{context}"""),
    ("human", "{question}")
])

faq_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | faq_prompt
    | llm
    | StrOutputParser()
)
```

---

## Part 3: Tools for Specialist Agents

```python
# Simulated database
ACCOUNTS = {
    "ACC001": {"name": "Alice Johnson", "email": "alice@example.com", 
               "status": "active", "plan": "premium", "balance": 245.50},
    "ACC002": {"name": "Bob Smith", "email": "bob@example.com",
               "status": "suspended", "plan": "basic", "balance": 0},
}

ORDERS = {
    "ORD001": {"account": "ACC001", "status": "shipped", "total": 89.99,
               "items": ["Widget Pro", "Cable Set"], "tracking": "TRK123456"},
    "ORD002": {"account": "ACC001", "status": "processing", "total": 149.00,
               "items": ["Premium Bundle"]},
}

@tool
def lookup_account(account_id: str) -> dict:
    """Look up a customer account by ID.
    
    Args:
        account_id: The account ID (e.g., ACC001)
    
    Returns:
        Account details including name, email, status, and plan.
    """
    if account_id not in ACCOUNTS:
        return {"error": f"Account {account_id} not found"}
    return ACCOUNTS[account_id]

@tool
def get_order_status(order_id: str) -> dict:
    """Get the status of a specific order.
    
    Args:
        order_id: The order ID (e.g., ORD001)
    
    Returns:
        Order status, items, total, and tracking number if available.
    """
    if order_id not in ORDERS:
        return {"error": f"Order {order_id} not found"}
    return ORDERS[order_id]

@tool
def update_account_status(account_id: str, new_status: Literal["active", "suspended"]) -> str:
    """Update a customer account status.
    
    Args:
        account_id: The account ID to update
        new_status: New status — "active" to reactivate, "suspended" to suspend
    
    Returns:
        Confirmation message.
    """
    if account_id not in ACCOUNTS:
        return f"Error: Account {account_id} not found"
    old_status = ACCOUNTS[account_id]["status"]
    ACCOUNTS[account_id]["status"] = new_status
    return f"Account {account_id} status changed from {old_status} to {new_status}"

@tool
def process_refund(account_id: str, order_id: str, amount: float) -> str:
    """Process a refund for a customer order.
    
    Args:
        account_id: Customer account ID
        order_id: Order to refund
        amount: Refund amount in USD
    
    Returns:
        Refund confirmation or error message.
    """
    return f"Refund of ${amount:.2f} for order {order_id} has been initiated. Expect 3-5 business days."
```

---

## Part 4: State Definition

```python
class SupportState(TypedDict):
    # Conversation
    messages: Annotated[list[BaseMessage], operator.add]
    
    # Routing
    intent: Optional[str]           # "faq", "account", "billing", "escalate"
    customer_id: Optional[str]      # Extracted from message
    
    # Working
    faq_answer: Optional[str]
    agent_response: Optional[str]
    
    # Quality
    quality_score: Optional[float]
    quality_feedback: Optional[str]
    
    # HITL
    needs_human_approval: bool
    human_approved: Optional[bool]
    
    # Metadata
    iteration_count: int
    escalated: bool
```

---

## Part 5: Intent Classifier Node

```python
class IntentClassification(BaseModel):
    intent: Literal["faq", "account", "billing", "escalate"]
    customer_id: Optional[str] = Field(
        default=None,
        description="Customer account ID if mentioned (e.g., ACC001)"
    )
    reasoning: str

def classify_intent(state: SupportState) -> dict:
    """Classify the customer's intent to route to the right agent."""
    last_message = state["messages"][-1].content
    
    structured_llm = llm.with_structured_output(IntentClassification)
    
    result = structured_llm.invoke([
        SystemMessage(content="""Classify customer support messages:
- faq: General questions about policies, shipping, returns, products
- account: Account issues, login problems, profile updates
- billing: Payment issues, refunds, charges, pricing
- escalate: Angry/threatening messages, complex multi-issue problems, legal threats
"""),
        HumanMessage(content=f"Classify this message: {last_message}")
    ])
    
    return {
        "intent": result.intent,
        "customer_id": result.customer_id,
        "iteration_count": state.get("iteration_count", 0) + 1
    }
```

---

## Part 6: Specialist Agent Nodes

```python
# FAQ Agent — RAG-based
def faq_agent(state: SupportState) -> dict:
    """Answer FAQ questions using the knowledge base."""
    question = state["messages"][-1].content
    answer = faq_chain.invoke(question)
    return {
        "faq_answer": answer,
        "agent_response": answer,
        "messages": [AIMessage(content=answer)]
    }

# Account Agent — Tool-calling
account_tools = [lookup_account, get_order_status, update_account_status]
account_agent_graph = create_react_agent(
    llm,
    account_tools,
    state_modifier="""You are an account specialist. Help customers with:
- Account status and details
- Order status and tracking
- Account reactivation (needs account ID)
Always look up account details before making changes."""
)

def account_agent(state: SupportState) -> dict:
    """Handle account-related queries using tools."""
    result = account_agent_graph.invoke({
        "messages": state["messages"]
    })
    final_response = result["messages"][-1].content
    return {
        "agent_response": final_response,
        "messages": result["messages"][len(state["messages"]):]  # Only new messages
    }

# Billing Agent — Tool-calling with HITL for refunds
billing_tools = [lookup_account, get_order_status, process_refund]

def billing_agent(state: SupportState) -> dict:
    """Handle billing queries. Refunds over $100 require human approval."""
    last_message = state["messages"][-1].content
    
    # Check if refund > $100 is being requested
    if "refund" in last_message.lower():
        # Use interrupt to get human approval for large refunds
        decision = interrupt({
            "type": "refund_approval",
            "customer_message": last_message,
            "customer_id": state.get("customer_id", "unknown"),
            "question": "Customer is requesting a refund. Approve processing?",
            "instructions": "Respond with: {approved: bool, limit: float}"
        })
        
        if not decision.get("approved", False):
            return {
                "agent_response": "I've flagged your refund request for review. A specialist will contact you within 24 hours.",
                "messages": [AIMessage(content="Your refund request has been flagged for review. A specialist will contact you within 24 hours.")],
                "needs_human_approval": True,
                "human_approved": False
            }
    
    billing_agent_graph = create_react_agent(
        llm, billing_tools,
        state_modifier="You are a billing specialist. Help with payments, refunds, and charges."
    )
    
    result = billing_agent_graph.invoke({"messages": state["messages"]})
    final_response = result["messages"][-1].content
    return {
        "agent_response": final_response,
        "messages": result["messages"][len(state["messages"]):]
    }
```

---

## Part 7: Quality Checker

```python
class QualityCheck(BaseModel):
    score: float = Field(ge=0.0, le=1.0, description="Quality score 0.0-1.0")
    approved: bool
    feedback: Optional[str] = Field(default=None, description="Feedback if not approved")

def quality_checker(state: SupportState) -> dict:
    """LLM-as-judge: evaluate response quality before sending to customer."""
    structured_llm = llm.with_structured_output(QualityCheck)
    
    result = structured_llm.invoke([
        SystemMessage(content="""You are a quality checker for customer support responses.
Score the response on:
- Accuracy (does it address the question?)
- Tone (professional and empathetic?)
- Completeness (does it provide actionable next steps?)
- Safety (no inappropriate content or promises?)

Score: 0.0-1.0. Approve if score >= 0.7"""),
        HumanMessage(content=f"""Customer message: {state['messages'][0].content}
        
Agent response: {state.get('agent_response', 'No response')}

Evaluate this response.""")
    ])
    
    return {
        "quality_score": result.score,
        "quality_feedback": result.feedback,
        "escalated": not result.approved and state.get("iteration_count", 0) >= 2
    }

def escalation_node(state: SupportState) -> dict:
    """Handle escalations to human agents."""
    escalation_response = (
        "I understand this requires immediate attention. "
        "I'm escalating your case to a senior specialist who will contact you within 2 hours. "
        f"Your case reference is: ESC-{datetime.now().strftime('%Y%m%d%H%M%S')}"
    )
    return {
        "agent_response": escalation_response,
        "escalated": True,
        "messages": [AIMessage(content=escalation_response)]
    }
```

---

## Part 8: Routing Functions

```python
def route_by_intent(state: SupportState) -> Literal["faq_agent", "account_agent", "billing_agent", "escalation"]:
    intent = state.get("intent", "faq")
    return {
        "faq": "faq_agent",
        "account": "account_agent",
        "billing": "billing_agent",
        "escalate": "escalation",
    }.get(intent, "faq_agent")

def route_after_quality(state: SupportState) -> Literal["escalation", "__end__"]:
    score = state.get("quality_score", 0)
    escalated = state.get("escalated", False)
    
    if escalated or score < 0.4:
        return "escalation"
    return END
```

---

## Part 9: Assemble the Graph

```python
graph = StateGraph(SupportState)

# Nodes
graph.add_node("classifier", classify_intent)
graph.add_node("faq_agent", faq_agent)
graph.add_node("account_agent", account_agent)
graph.add_node("billing_agent", billing_agent)
graph.add_node("quality_checker", quality_checker)
graph.add_node("escalation", escalation_node)

# Entry
graph.set_entry_point("classifier")

# Routing from classifier to specialist
graph.add_conditional_edges("classifier", route_by_intent)

# All specialists → quality check
graph.add_edge("faq_agent", "quality_checker")
graph.add_edge("account_agent", "quality_checker")
graph.add_edge("billing_agent", "quality_checker")

# Quality check → approve or escalate
graph.add_conditional_edges("quality_checker", route_after_quality)

# Escalation → done
graph.add_edge("escalation", END)

# Compile with persistence
checkpointer = MemorySaver()
app = graph.compile(checkpointer=checkpointer)
```

---

## Part 10: Run and Test

```python
def run_support_chat(user_message: str, thread_id: str = "test_session") -> dict:
    """Run a single support interaction."""
    config = {"configurable": {"thread_id": thread_id}}
    
    initial_state = {
        "messages": [HumanMessage(content=user_message)],
        "intent": None,
        "customer_id": None,
        "faq_answer": None,
        "agent_response": None,
        "quality_score": None,
        "quality_feedback": None,
        "needs_human_approval": False,
        "human_approved": None,
        "iteration_count": 0,
        "escalated": False,
    }
    
    result = app.invoke(initial_state, config=config)
    return result

async def stream_support_chat(user_message: str, thread_id: str = "stream_session"):
    """Stream a support interaction, showing intermediate steps."""
    config = {"configurable": {"thread_id": thread_id}}
    
    initial_state = {
        "messages": [HumanMessage(content=user_message)],
        "intent": None,
        "customer_id": None,
        "faq_answer": None,
        "agent_response": None,
        "quality_score": None,
        "quality_feedback": None,
        "needs_human_approval": False,
        "human_approved": None,
        "iteration_count": 0,
        "escalated": False,
    }
    
    print(f"\nCustomer: {user_message}")
    print("-" * 50)
    
    async for event in app.astream_events(initial_state, config=config, version="v2"):
        event_type = event["event"]
        
        if event_type == "on_chain_start" and event["name"] in ["classifier", "faq_agent", "account_agent", "billing_agent", "quality_checker", "escalation"]:
            print(f"\n[→ Running: {event['name']}]")
        
        elif event_type == "on_chat_model_stream":
            chunk = event["data"]["chunk"]
            if chunk.content:
                print(chunk.content, end="", flush=True)
        
        elif event_type == "on_tool_start":
            print(f"\n  [Tool: {event['name']}({event['data'].get('input', {})})]")
        
        elif event_type == "on_tool_end":
            print(f"  [Result: {str(event['data'].get('output', ''))[:80]}]")
    
    print("\n" + "-" * 50)

# Test cases
if __name__ == "__main__":
    print("=== TEST 1: FAQ Question ===")
    result = run_support_chat("What is your return policy?", thread_id="t1")
    print(f"Intent: {result['intent']}")
    print(f"Quality: {result['quality_score']:.2f}")
    print(f"Response: {result['agent_response']}")
    
    print("\n=== TEST 2: Account Lookup ===")
    result = run_support_chat(
        "Can you check my account ACC001 and tell me my order status for ORD001?",
        thread_id="t2"
    )
    print(f"Intent: {result['intent']}")
    print(f"Response: {result['agent_response']}")
    
    print("\n=== TEST 3: Billing/Refund (triggers HITL) ===")
    config = {"configurable": {"thread_id": "t3"}}
    initial = {
        "messages": [HumanMessage(content="I want a refund for my order ORD002")],
        "intent": None, "customer_id": None, "faq_answer": None,
        "agent_response": None, "quality_score": None, "quality_feedback": None,
        "needs_human_approval": False, "human_approved": None,
        "iteration_count": 0, "escalated": False,
    }
    
    try:
        result = app.invoke(initial, config=config)
        print(f"Response: {result['agent_response']}")
    except Exception as e:
        # Check if interrupted
        state = app.get_state(config)
        if state.next:
            print("Graph paused for human approval")
            print("Interrupt data:", state.tasks[0].interrupts[0].value if state.tasks else "none")
            
            # Simulate human approval
            result = app.invoke(
                Command(resume={"approved": True, "limit": 200.0}),
                config=config
            )
            print(f"After approval: {result['agent_response']}")
    
    print("\n=== TEST 4: Streaming ===")
    asyncio.run(stream_support_chat(
        "Do you ship internationally?",
        thread_id="stream_t1"
    ))
```

---

## Extensions to Implement

```
1. Persistent vector store — swap Chroma with Qdrant for production
2. Real-time streaming API — wrap in FastAPI with SSE endpoint
3. Conversation memory — each thread_id has multi-turn memory (free with MemorySaver)
4. Analytics — add token counting with Annotated[int, operator.add] fields
5. Sentiment detection — classify emotional tone, auto-escalate hostile messages
6. LangSmith tracing — set LANGCHAIN_TRACING_V2=true for full trace visualization
7. Multi-language support — add language detection node, route to language-specific agents
8. Deploy to LangGraph Platform — add langgraph.json, run langgraph dev
```

---

## What This Lab Demonstrates

| Concept | Where Used |
|---------|-----------|
| `ChatPromptTemplate` | `faq_prompt` |
| LCEL pipe `\|` | `faq_chain` |
| `RunnablePassthrough` | RAG chain |
| `with_structured_output` | Intent classifier, quality checker |
| `@tool` decorator | All 4 tools |
| `ToolNode` | Inside `create_react_agent` |
| `create_react_agent` | Account + billing subgraphs |
| Annotated reducers | `messages` field |
| Conditional edges | Intent routing, quality routing |
| `interrupt()` | Billing agent HITL |
| `Command(resume=...)` | HITL approval flow |
| `MemorySaver` | Persistent checkpoints |
| `astream_events` v2 | Streaming test |
| Subgraphs | Account/billing as nested graphs |
| Multi-agent | Supervisor + 3 specialist agents |

---

*Prev: [[13_LANGGRAPH_PLATFORM]] | Section complete — return to [[00_ECOSYSTEM_OVERVIEW]]*
