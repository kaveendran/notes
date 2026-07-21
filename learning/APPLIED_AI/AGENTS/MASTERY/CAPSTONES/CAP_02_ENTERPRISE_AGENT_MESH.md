# Capstone 2 — Enterprise Agent Mesh

> **Project**: A production-grade multi-agent system that can be deployed to a real company. It has: an input router that classifies requests, specialist agents for different tasks, HITL for sensitive operations, full observability with cost tracking, and a REST API for integration.

**Skills applied from**: Phase 2 (A2A protocol), Phase 3 (hierarchical orchestration), Phase 4 (memory), Phase 6 (evaluation), Phase 7 (full production stack — observability, cost, security), Phase 8 (LangGraph)

---

## What You're Building

```
External Request (Slack/Email/API)
         │
         ▼
┌────────────────────┐
│   INPUT ROUTER     │  ← Classifies: billing|technical|research|drafting|unknown
└─────────┬──────────┘
          │
   ┌──────┼──────┬──────────┬───────────┐
   ▼      ▼      ▼          ▼           ▼
[BILLING] [TECH] [RESEARCH] [DRAFTING]  [ESCALATE TO HUMAN]
   │      │        │           │
   └──────┴────────┴───────────┘
                │
       ┌────────▼────────────┐
       │  QUALITY CHECKER    │  ← LLM-as-judge before delivering
       └────────┬────────────┘
                │
         HITL (if needed)
                │
                ▼
        Output (API response, email, Slack)
```

---

## Project Structure

```
enterprise_mesh/
├── main.py              ← FastAPI app (REST API)
├── router.py            ← Input classification router
├── agents/
│   ├── billing.py       ← Billing specialist agent
│   ├── technical.py     ← Technical support agent
│   ├── research.py      ← Research agent (from Capstone 1)
│   └── drafting.py      ← Document drafting agent
├── memory.py            ← Shared memory store
├── observability.py     ← Metrics, logging, tracing
├── hitl.py              ← Human-in-the-loop controller
└── quality.py           ← Quality evaluator
```

---

## Full Implementation

### router.py — Input Classification
```python
from anthropic import Anthropic
from enum import Enum

client = Anthropic()

class RequestType(str, Enum):
    BILLING = "billing"
    TECHNICAL = "technical"
    RESEARCH = "research"
    DRAFTING = "drafting"
    ESCALATE = "escalate"
    UNKNOWN = "unknown"

def classify_request(request: str, context: dict = None) -> dict:
    """Classify incoming request and extract metadata."""
    
    context_str = ""
    if context:
        context_str = f"\nContext: {json.dumps(context)}"
    
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # Cheap for classification
        max_tokens=256,
        messages=[{
            "role": "user",
            "content": f"""Classify this request into exactly one category.

Request: {request}{context_str}

Categories:
- BILLING: questions about invoices, payments, pricing, subscriptions
- TECHNICAL: bug reports, how-to questions, feature troubleshooting
- RESEARCH: "research X", "find information about", "summarize"
- DRAFTING: "write", "draft", "create a document", "help me write"
- ESCALATE: complaints, legal threats, account closures, VIP customers
- UNKNOWN: doesn't fit any category

Respond with ONLY:
CATEGORY: [category]
CONFIDENCE: [1-10]
URGENCY: [low|medium|high]
SUMMARY: [10 word summary of the request]"""
        }]
    )
    
    text = response.content[0].text
    import re
    
    category_match = re.search(r'CATEGORY:\s*(\w+)', text, re.IGNORECASE)
    confidence_match = re.search(r'CONFIDENCE:\s*(\d+)', text)
    urgency_match = re.search(r'URGENCY:\s*(\w+)', text)
    summary_match = re.search(r'SUMMARY:\s*(.+)', text)
    
    category_str = (category_match.group(1).upper() if category_match else "UNKNOWN")
    
    # Map to enum
    try:
        category = RequestType(category_str.lower())
    except ValueError:
        category = RequestType.UNKNOWN
    
    return {
        "category": category,
        "confidence": int(confidence_match.group(1)) if confidence_match else 5,
        "urgency": urgency_match.group(1).lower() if urgency_match else "medium",
        "summary": summary_match.group(1).strip() if summary_match else request[:50],
        "raw_request": request
    }
```

### agents/billing.py — Specialist Agent
```python
from anthropic import Anthropic

client = Anthropic()

BILLING_SYSTEM = """You are a billing support specialist for a SaaS company.

You can:
- Look up subscription plans and pricing
- Explain invoice line items
- Process refund requests (up to $100 — higher amounts need HITL approval)
- Update payment methods (never store actual card numbers — only last 4 digits)
- Answer questions about pricing tiers

You cannot:
- Access customer databases directly (use provided context)
- Process refunds over $100 without manager approval
- Make changes to active contracts

Always be professional, concise, and empathetic."""

def billing_agent(request: str, customer_context: dict = None) -> dict:
    """Handle billing-related requests."""
    
    context_str = ""
    if customer_context:
        context_str = f"\n\nCustomer context:\n{json.dumps(customer_context, indent=2)}"
    
    needs_hitl = False
    hitl_reason = ""
    
    # Pre-check: does this request involve amounts > $100?
    if any(word in request.lower() for word in ["refund", "credit", "charge back"]):
        import re
        amount_match = re.search(r'\$(\d+)', request)
        if amount_match and int(amount_match.group(1)) > 100:
            needs_hitl = True
            hitl_reason = f"Refund request over $100 detected"
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system=BILLING_SYSTEM,
        messages=[{
            "role": "user",
            "content": f"Request: {request}{context_str}"
        }]
    )
    
    return {
        "response": response.content[0].text,
        "agent": "billing",
        "needs_hitl": needs_hitl,
        "hitl_reason": hitl_reason,
        "tokens_used": {
            "input": response.usage.input_tokens,
            "output": response.usage.output_tokens
        }
    }
```

### observability.py — Full Observability Stack
```python
import time
import uuid
import json
import logging
from datetime import datetime
from dataclasses import dataclass, field, asdict

# Structured logger
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s %(levelname)s %(message)s'
)
logger = logging.getLogger("enterprise_mesh")

@dataclass
class RequestTrace:
    trace_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    request_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    timestamp: str = field(default_factory=lambda: datetime.now().isoformat())
    user_id: str = ""
    category: str = ""
    agent_used: str = ""
    duration_ms: float = 0.0
    input_tokens: int = 0
    output_tokens: int = 0
    cost_usd: float = 0.0
    success: bool = True
    hitl_triggered: bool = False
    quality_score: float = 0.0
    error: str = ""

class Observability:
    def __init__(self):
        self.traces: list[RequestTrace] = []
        self.daily_cost: float = 0.0
        self.daily_requests: int = 0
    
    def start_trace(self, user_id: str = "") -> RequestTrace:
        trace = RequestTrace(user_id=user_id)
        logger.info("request_started", extra={"trace_id": trace.trace_id, 
                                               "user_id": user_id})
        return trace
    
    def end_trace(self, trace: RequestTrace):
        self.traces.append(trace)
        self.daily_cost += trace.cost_usd
        self.daily_requests += 1
        
        logger.info("request_completed", extra=asdict(trace))
        
        # Alert if cost spike
        if trace.cost_usd > 0.50:
            logger.warning("HIGH_COST_REQUEST", extra={
                "trace_id": trace.trace_id,
                "cost": trace.cost_usd,
                "agent": trace.agent_used
            })
    
    def calculate_cost(self, input_tokens: int, output_tokens: int, 
                       model: str = "claude-sonnet-4-6") -> float:
        prices = {
            "claude-haiku-4-5-20251001": (0.25, 1.25),
            "claude-sonnet-4-6": (3.0, 15.0),
            "claude-opus-4-7": (15.0, 75.0)
        }
        in_price, out_price = prices.get(model, (3.0, 15.0))
        return (input_tokens / 1e6 * in_price) + (output_tokens / 1e6 * out_price)
    
    def get_summary(self) -> dict:
        if not self.traces:
            return {"message": "No traces yet"}
        
        successful = [t for t in self.traces if t.success]
        
        return {
            "total_requests": len(self.traces),
            "success_rate": len(successful) / len(self.traces),
            "total_cost_usd": self.daily_cost,
            "avg_cost_per_request": self.daily_cost / len(self.traces),
            "avg_duration_ms": sum(t.duration_ms for t in self.traces) / len(self.traces),
            "hitl_rate": sum(t.hitl_triggered for t in self.traces) / len(self.traces),
            "by_agent": self._breakdown_by_agent()
        }
    
    def _breakdown_by_agent(self) -> dict:
        breakdown = {}
        for trace in self.traces:
            if trace.agent_used not in breakdown:
                breakdown[trace.agent_used] = {"count": 0, "cost": 0.0}
            breakdown[trace.agent_used]["count"] += 1
            breakdown[trace.agent_used]["cost"] += trace.cost_usd
        return breakdown

obs = Observability()
```

### main.py — FastAPI REST API
```python
from fastapi import FastAPI, HTTPException, BackgroundTasks
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from typing import Optional
import asyncio
import time
import json

from router import classify_request, RequestType
from agents.billing import billing_agent
from observability import obs

app = FastAPI(title="Enterprise Agent Mesh", version="1.0.0")

# In-memory HITL queue (use Redis in production)
hitl_queue: dict[str, dict] = {}

class RequestInput(BaseModel):
    message: str
    user_id: Optional[str] = "anonymous"
    context: Optional[dict] = None

class HITLDecision(BaseModel):
    request_id: str
    approved: bool
    reason: Optional[str] = ""

@app.post("/process")
async def process_request(request: RequestInput):
    """Main endpoint: classify and route any request."""
    
    trace = obs.start_trace(request.user_id)
    start_time = time.time()
    
    try:
        # Step 1: Classify
        classification = classify_request(request.message, request.context)
        trace.category = classification["category"].value
        
        print(f"Classified as: {classification['category']} "
              f"(confidence: {classification['confidence']})")
        
        # Step 2: Route to specialist agent
        agent_result = await route_to_agent(
            classification, 
            request.message, 
            request.context
        )
        
        trace.agent_used = agent_result.get("agent", "unknown")
        trace.input_tokens = agent_result.get("tokens_used", {}).get("input", 0)
        trace.output_tokens = agent_result.get("tokens_used", {}).get("output", 0)
        trace.cost_usd = obs.calculate_cost(trace.input_tokens, trace.output_tokens)
        
        # Step 3: Check if HITL needed
        if agent_result.get("needs_hitl"):
            request_id = trace.request_id
            hitl_queue[request_id] = {
                "request": request.message,
                "agent_response": agent_result["response"],
                "reason": agent_result.get("hitl_reason"),
                "status": "pending"
            }
            trace.hitl_triggered = True
            
            return {
                "status": "pending_approval",
                "request_id": request_id,
                "message": f"This request requires human approval: {agent_result['hitl_reason']}",
                "trace_id": trace.trace_id
            }
        
        # Step 4: Return result
        trace.duration_ms = (time.time() - start_time) * 1000
        trace.success = True
        
        return {
            "status": "complete",
            "category": classification["category"].value,
            "response": agent_result["response"],
            "cost_usd": round(trace.cost_usd, 6),
            "trace_id": trace.trace_id
        }
    
    except Exception as e:
        trace.success = False
        trace.error = str(e)
        raise HTTPException(status_code=500, detail=str(e))
    
    finally:
        trace.duration_ms = (time.time() - start_time) * 1000
        obs.end_trace(trace)

async def route_to_agent(classification: dict, message: str, context: dict) -> dict:
    """Route to the appropriate specialist agent."""
    
    category = classification["category"]
    
    if category == RequestType.BILLING:
        return billing_agent(message, context)
    
    elif category == RequestType.TECHNICAL:
        from agents.technical import technical_agent
        return technical_agent(message, context)
    
    elif category == RequestType.RESEARCH:
        # Use the Capstone 1 research platform
        from research_platform import run_research_platform
        report = await run_research_platform(message)
        return {
            "response": report.executive_summary,
            "agent": "research",
            "tokens_used": {"input": 5000, "output": 1000}  # Estimate
        }
    
    elif category == RequestType.DRAFTING:
        from agents.drafting import drafting_agent
        return drafting_agent(message, context)
    
    elif category == RequestType.ESCALATE:
        return {
            "response": "This request has been escalated to a human team member. "
                       "You will receive a response within 1 business hour.",
            "agent": "escalation",
            "needs_hitl": True,
            "hitl_reason": "Request flagged for human escalation",
            "tokens_used": {"input": 0, "output": 0}
        }
    
    else:
        # Unknown — try with general agent
        from anthropic import Anthropic
        client = Anthropic()
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{"role": "user", "content": message}]
        )
        return {
            "response": response.content[0].text,
            "agent": "general",
            "tokens_used": {
                "input": response.usage.input_tokens,
                "output": response.usage.output_tokens
            }
        }

@app.post("/hitl/decide")
async def hitl_decide(decision: HITLDecision):
    """Human-in-the-loop approval endpoint."""
    
    if decision.request_id not in hitl_queue:
        raise HTTPException(status_code=404, detail="Request not found in HITL queue")
    
    item = hitl_queue[decision.request_id]
    
    if decision.approved:
        item["status"] = "approved"
        return {
            "status": "approved",
            "response": item["agent_response"],
            "message": "Request approved and processed"
        }
    else:
        item["status"] = "rejected"
        return {
            "status": "rejected",
            "message": f"Request rejected: {decision.reason}"
        }

@app.get("/hitl/pending")
async def get_pending_hitl():
    """Get all requests pending human approval."""
    pending = {rid: item for rid, item in hitl_queue.items() 
               if item["status"] == "pending"}
    return {"pending_count": len(pending), "requests": pending}

@app.get("/observability/summary")
async def get_summary():
    """Get system health and usage summary."""
    return obs.get_summary()

@app.get("/health")
async def health():
    return {"status": "healthy", "version": "1.0.0"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

## Testing the API

```bash
# Start the server
python main.py

# Test billing request
curl -X POST http://localhost:8000/process \
  -H "Content-Type: application/json" \
  -d '{"message": "I was charged twice for my subscription last month", "user_id": "user_123"}'

# Test research request
curl -X POST http://localhost:8000/process \
  -H "Content-Type: application/json" \
  -d '{"message": "Research the best practices for database indexing in PostgreSQL"}'

# Check pending HITL requests
curl http://localhost:8000/hitl/pending

# Approve a HITL request
curl -X POST http://localhost:8000/hitl/decide \
  -H "Content-Type: application/json" \
  -d '{"request_id": "xxx", "approved": true}'

# Get system metrics
curl http://localhost:8000/observability/summary
```

---

## Extension Challenges

1. **Add Slack integration**: POST to Slack when HITL approval is needed, accept approval via slash command
2. **Add a SLA monitor**: Alert if any request takes > 10 seconds
3. **Add agent performance tracking**: Track which agent has the highest quality scores over time
4. **Add multi-tenancy**: Each company/user has isolated memory and different HITL contacts
5. **Deploy with Docker**: Containerize the whole mesh with docker-compose (use your Docker curriculum)
6. **Add LangGraph**: Rewrite the orchestration layer in LangGraph for better state management

---

*Next Capstone: [[CAP_03_SELF_HEALING_CODEBASE_AGENT]]*
