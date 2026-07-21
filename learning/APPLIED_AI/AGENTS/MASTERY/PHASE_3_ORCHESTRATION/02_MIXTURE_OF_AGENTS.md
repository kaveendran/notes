# Phase 3 — Orchestration: Mixture of Agents (MoA)

> **The breakthrough**: What if instead of one agent doing a task, you run the task through N different agents simultaneously, then use another agent to synthesize the best elements of each response? This is Mixture of Agents — it consistently outperforms any single model.

---

## The Core Idea

**Paper**: "Mixture-of-Agents Enhances Large Language Model Capabilities" — Wang et al., Together AI, 2024

The insight comes from **collaboration**: LLMs are better at critiquing and improving answers than generating them from scratch. If you give a model several draft answers and ask it to synthesize the best, the result is better than any single draft.

```
LAYER 1 (Proposers):  [Agent A]  [Agent B]  [Agent C]
                          ↓          ↓          ↓
                       Draft 1    Draft 2    Draft 3
                          ↓          ↓          ↓
LAYER 2 (Aggregator):        [Synthesizer Agent]
                                    ↓
                             Final Answer
```

You can stack multiple layers (the paper uses 3):

```
Layer 1: 3 proposers → 3 drafts
Layer 2: 3 aggregators (each sees all 3 drafts) → 3 improved drafts
Layer 3: 1 final aggregator → final answer
```

---

## Why It Works

1. **Diversity of reasoning paths**: Different models (or the same model with different temperatures) find different solutions. The aggregator picks the best elements.
2. **Error correction**: Mistakes in one draft are unlikely to appear in all drafts. The aggregator can spot outliers.
3. **Coverage**: Different agents cover different aspects of a problem. A weak response on dimension X from Agent A is supplemented by Agent B's strong coverage.

---

## Implementation

```python
# mixture_of_agents.py
import asyncio
from anthropic import Anthropic
from typing import Optional

client = Anthropic()

async def run_proposer(task: str, agent_id: int, 
                       context_drafts: Optional[list[str]] = None,
                       temperature: float = 0.7) -> str:
    """Run one proposer agent. Optionally receives prior-layer drafts as context."""
    
    context_section = ""
    if context_drafts:
        drafts_text = "\n\n".join([f"Draft {i+1}:\n{d}" for i, d in enumerate(context_drafts)])
        context_section = f"""
You have these previous attempts at this task. Study them carefully.
Use the best parts of each to produce a superior answer.

{drafts_text}

Now produce your best answer, incorporating the strongest elements from above:
"""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system=f"You are Agent {agent_id}. Think independently and provide your best answer.",
        messages=[{
            "role": "user",
            "content": f"Task: {task}{context_section}"
        }],
        # Note: Anthropic API doesn't expose temperature directly on all endpoints
        # In practice, different system prompts create diversity
    )
    
    return response.content[0].text

async def run_layer(task: str, n_agents: int, 
                   prior_drafts: Optional[list[str]] = None) -> list[str]:
    """Run one layer of MoA: all agents in parallel."""
    
    tasks = [
        run_proposer(task, i, prior_drafts)
        for i in range(n_agents)
    ]
    
    # Run all agents in parallel
    drafts = await asyncio.gather(*tasks)
    return list(drafts)

async def run_final_aggregator(task: str, all_drafts: list[str]) -> str:
    """Final aggregation: synthesize the absolute best answer."""
    
    drafts_text = "\n\n".join([f"Candidate Answer {i+1}:\n{d}" 
                               for i, d in enumerate(all_drafts)])
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2048,
        system="""You are an expert synthesizer. You have received multiple candidate answers 
to a task. Your job is to:
1. Identify the strongest elements of each answer
2. Identify errors or weaknesses in each answer
3. Synthesize a final answer that combines the best elements
4. Fill any gaps that none of the candidates addressed

Do not simply pick the best answer — actively synthesize.""",
        messages=[{
            "role": "user",
            "content": f"""Task: {task}

{drafts_text}

Now synthesize the final, best answer:"""
        }]
    )
    
    return response.content[0].text

class MixtureOfAgents:
    def __init__(self, n_proposers: int = 3, n_layers: int = 2):
        self.n_proposers = n_proposers
        self.n_layers = n_layers
    
    async def solve(self, task: str, verbose: bool = False) -> str:
        """Run full MoA pipeline."""
        
        current_drafts = None
        
        # Run n_layers of proposers
        for layer_idx in range(self.n_layers):
            if verbose:
                print(f"Layer {layer_idx + 1}: Running {self.n_proposers} proposers...")
            
            current_drafts = await run_layer(
                task, 
                self.n_proposers, 
                prior_drafts=current_drafts if layer_idx > 0 else None
            )
            
            if verbose:
                for i, draft in enumerate(current_drafts):
                    print(f"  Agent {i+1}: {draft[:100]}...")
        
        # Final aggregation
        if verbose:
            print("Final aggregation...")
        
        final = await run_final_aggregator(task, current_drafts)
        return final

# ─── Comparing MoA vs Single Agent ──────────────────────────────────────────

async def compare_approaches(task: str):
    """Compare MoA vs single agent on the same task."""
    
    print("Running comparison...")
    print("="*60)
    
    # Single agent
    single = await run_proposer(task, 0)
    print("SINGLE AGENT:")
    print(single[:300])
    print()
    
    # MoA
    moa = MixtureOfAgents(n_proposers=3, n_layers=2)
    mixture = await moa.solve(task, verbose=True)
    print("MIXTURE OF AGENTS:")
    print(mixture[:300])
    
    # Compare token costs
    print("\n--- Cost Analysis ---")
    print(f"Single agent: ~1,000 tokens")
    print(f"MoA (3 proposers, 2 layers + aggregator): ~8,000 tokens")
    print(f"MoA token cost: ~8x higher")
    print(f"Quality improvement: typically 15-30% on complex tasks")

# Usage
async def main():
    task = """
    Design a distributed system for processing 1 million events per second.
    The system must be fault-tolerant, support exactly-once delivery, 
    and allow for horizontal scaling. Include architecture decisions, 
    technology choices, and potential failure modes.
    """
    
    moa = MixtureOfAgents(n_proposers=3, n_layers=2)
    result = await moa.solve(task, verbose=True)
    print("\nFINAL ANSWER:")
    print(result)

asyncio.run(main())
```

---

## MoA for Specific Use Cases

### Code Generation with MoA
```python
async def generate_code_moa(spec: str) -> str:
    """Multiple agents generate code implementations, best is selected."""
    
    # Layer 1: Three different implementations
    implementations = await run_layer(
        f"Write a Python implementation of: {spec}",
        n_agents=3
    )
    
    # Aggregate: pick best implementation + test it
    aggregated = await run_final_aggregator(
        f"Pick and refine the best implementation of: {spec}",
        implementations
    )
    
    # Verify the code is syntactically correct
    try:
        compile(aggregated, '<string>', 'exec')
        return aggregated
    except SyntaxError as e:
        # Ask to fix
        fix_response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{
                "role": "user",
                "content": f"Fix this syntax error in this code:\nError: {e}\nCode:\n{aggregated}"
            }]
        ).content[0].text
        return fix_response

### Debate Pattern (adversarial MoA variant)
async def debate_to_truth(claim: str) -> str:
    """Two agents argue for/against, then a judge decides truth."""
    
    # Agent 1: Argue FOR the claim
    pro_argument = await run_proposer(
        f"Argue strongly in FAVOR of this claim: {claim}. Provide your best evidence.",
        agent_id=1
    )
    
    # Agent 2: Argue AGAINST the claim
    con_argument = await run_proposer(
        f"Argue strongly AGAINST this claim: {claim}. Find all weaknesses.",
        agent_id=2
    )
    
    # Judge: Evaluate both arguments and give final verdict
    judge_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        system="You are an impartial judge. Evaluate both sides fairly.",
        messages=[{
            "role": "user",
            "content": f"""Claim: {claim}

PRO argument:
{pro_argument}

CON argument:
{con_argument}

Based on the strength of arguments and evidence, what is your verdict?
Is the claim TRUE, FALSE, or PARTIALLY TRUE?
Explain which side had stronger arguments and why."""
        }]
    ).content[0].text
    
    return judge_response
```

---

## When MoA Is Worth the Cost

| Task Type | MoA Benefit | Cost Multiple | Verdict |
|-----------|-------------|---------------|---------|
| Factual Q&A | Low | 8x | Not worth it |
| Creative writing | High | 8x | Worth it for quality work |
| System design | High | 8x | Worth it |
| Code generation | Medium-high | 8x | Worth it for complex code |
| Data analysis | Medium | 8x | Situational |
| Simple summarization | Low | 8x | Not worth it |

**Rule of thumb**: Use MoA when the value of a better answer exceeds the cost of 8x more tokens.

---

## Key Insights

1. **Diversity is more important than quality per agent** — using the same model with different system prompts is often as effective as using different models
2. **More layers ≠ always better** — beyond 2-3 layers, quality gains diminish while cost compounds
3. **The aggregator prompt is critical** — "pick the best one" produces much worse results than "synthesize the best elements"
4. **MoA + Reflexion = very powerful** — run MoA to generate a good draft, then use Reflexion to iteratively improve it

---

*Prev: [[01_HIERARCHICAL_PATTERNS]] | Next: [[LAB_MULTI_AGENT_SYSTEM]]*
