# Lab 13 — Use Case: Deep Research Agent

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[12_STREAMING]] | Next: [[14_DATA_ANALYSIS_AGENT]]

---

## What You'll Build

A multi-step web research agent that mirrors what a real analyst does:
1. Decomposes a research question into focused tasks
2. Delegates each task to an isolated researcher subagent
3. Searches + fetches full page content (not just snippets)
4. Assesses results, decides if more research is needed
5. Synthesizes a structured report with inline citations

This is the reference implementation from the LangChain Deep Agents repo.

---

## Why This Is Hard Without the Framework

A naive single-agent research loop:
- Fills context with raw webpage content within 5-10 searches
- Loses track of what it's found vs what it still needs
- Produces inconsistent output structure
- Can't easily parallelize independent research tasks

Deep Agents solves all of this with the coordinator-researcher pattern.

---

## Architecture: Coordinator + Researcher Subagents

```
User: "How does Stripe's revenue model compare to Adyen's?"
          ↓
Coordinator (claude-sonnet-4-6)
  - Writes research plan to todos
  - Decides: spawn researcher for Stripe, researcher for Adyen
  - Delegates each: clean context per company
  - Waits for both results
  - Synthesizes comparison with citations
  
Researcher A (claude-sonnet-4-6)          Researcher B (claude-sonnet-4-6)
  - Searches: "Stripe revenue model 2025"    - Searches: "Adyen revenue model 2025"
  - Fetches: stripe.com/blog, SEC filings    - Fetches: adyen.com investor relations
  - Up to 5 search calls                     - Up to 5 search calls
  - Returns structured brief                 - Returns structured brief
```

---

## The Search Tool Design (Key)

Tavily for discovery, then fetch full content:

```python
import os
from tavily import TavilyClient
from markdownify import markdownify

tavily = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

def tavily_search(
    query: str,
    max_results: int = 5,
    topic: str = "general",       # or "news" for recent events
    include_raw_content: bool = True,
) -> str:
    """Search the web and return full page content as markdown.
    
    Use this for research tasks requiring current information.
    Returns up to max_results pages with full content converted to markdown.
    Best used: 1-2 calls per research question, then synthesize.
    
    Args:
        query: Search query (be specific, use quotes for exact phrases)
        max_results: Number of results (1-5)
        topic: "general" for most searches, "news" for recent events (<7 days)
        include_raw_content: True to get full page text (recommended)
    """
    results = tavily.search(
        query=query,
        max_results=max_results,
        topic=topic,
        include_raw_content=include_raw_content,
    )
    
    # Format as clean markdown with source attribution
    output_parts = []
    for r in results.get("results", []):
        title = r.get("title", "")
        url = r.get("url", "")
        content = r.get("raw_content") or r.get("content", "")
        markdown_content = markdownify(content)[:5000]  # cap per source
        
        output_parts.append(f"## {title}\nSource: {url}\n\n{markdown_content}\n")
    
    return "\n---\n".join(output_parts)
```

---

## Full Implementation

```python
from deepagents import create_deep_agent
from deepagents.subagents import SubAgent

# Researcher subagent — specialized for deep web research
researcher = SubAgent(
    name="researcher",
    description="""Research a specific, focused question using web search.
    Use me for: factual research questions, finding current data, 
    verifying claims, gathering source material.
    Provide a clear, focused question. I will search multiple sources
    and return a structured brief with inline source citations.
    Limit to 1-2 research tasks per delegation — don't give me broad queries.
    I return: key findings, supporting evidence, and source URLs.""",
    
    system_prompt="""You are a research analyst. Your job:
    1. Search for the specific question given to you
    2. Fetch and read up to 5 relevant sources
    3. Extract the key facts with source attribution
    4. Identify what's confirmed vs uncertain
    
    Search strategy:
    - Start with one specific search query
    - If initial results are insufficient, try 1-2 alternative queries
    - Do NOT start multiple parallel searches — do them sequentially
    - Maximum 5 total search calls per delegation
    
    Return format:
    ## Key Findings
    - [finding] [1]
    - [finding] [2]
    
    ## Confidence Assessment
    [What's well-sourced vs uncertain]
    
    ## Sources
    [1] URL1
    [2] URL2
    """,
    tools=[tavily_search],
    model="anthropic:claude-sonnet-4-6",
)

# Main coordinator
coordinator = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    subagents=[researcher],
    system_prompt="""You are a senior research director producing institutional-quality reports.

    RESEARCH PROCESS:
    1. Decompose the question into 3-5 focused research tasks
    2. Delegate simple, focused tasks to researcher subagents
    3. For explicit comparisons: start with 1 subagent per entity
    4. Maximum 3 concurrent subagent delegations per iteration
    5. After receiving results, assess completeness — spawn follow-up research if needed
    6. Synthesize findings with proper citations

    DELEGATION PRINCIPLES:
    - Give each subagent ONE focused question, not a multi-part brief
    - Only parallelize truly independent tasks (don't parallelize sequential dependencies)
    - Prefer depth over breadth: better to fully answer 3 questions than partially answer 10

    OUTPUT FORMAT:
    Every report must have:
    ## Executive Summary (3-4 sentences)
    ## [Topic 1]
    ## [Topic 2]
    ## Comparison / Analysis
    ## Key Takeaways
    ## Sources
    Use inline citations: [1], [2], etc.
    """,
)

# Run
result = coordinator.invoke({
    "messages": [{
        "role": "user",
        "content": "Compare Stripe and Adyen's business models, revenue streams, and market positioning"
    }]
})

print(result["messages"][-1].content)
```

---

## Why the Delegation Rules Matter

### Maximum 3 concurrent subagents per iteration
Too many parallel subagents causes:
- Main agent context grows with all subagent coordination messages
- Token costs multiply
- Errors in one subagent can cascade

Start with 1, expand to 3 max when tasks are truly independent.

### Only parallelize independent tasks
Bad parallelization:
```
Task 1: "Find Stripe's ARR"
Task 2: "Calculate Stripe's growth rate"  ← needs Task 1's result
These are sequential, not parallel
```

Good parallelization:
```
Task 1: "Find Stripe's revenue model"
Task 2: "Find Adyen's revenue model"   ← completely independent
These can run in parallel
```

### Return summaries, not raw data
The researcher subagent must condense results before returning. A researcher that returns 10,000 tokens of raw webpage content destroys the coordinator's context budget.

---

## Agentic Report Synthesis

The key quality differentiator is the synthesis step:

```python
# Bad coordinator prompt: "Summarize what the researchers found"
# → produces a flat, unstructured dump

# Good coordinator prompt:
"""
After all research is complete:
1. Identify cross-cutting themes across sources
2. Surface contradictions between sources and flag them
3. Distinguish: confirmed facts | reported claims | analyst estimates | speculation
4. Structure the report around insights, not just facts
5. Include a "What We Don't Know" section for material gaps
"""
```

---

## Tuning for Quality

| Parameter | Lower | Higher |
|-----------|-------|--------|
| `max_results` in search | Faster, less context | Better coverage |
| Content cap per source (`[:5000]`) | Less context, faster | More detail |
| Max search calls per researcher | Faster | More thorough |
| Max concurrent subagents | Less context | Faster if tasks are independent |

**Start conservative** (max_results=3, 3 search calls, 1-2 subagents) and tune based on quality.

---

## Exercise

Build the deep research agent and run it on a real question:
"What are the key differences between Stripe Atlas and Mercury in helping startups incorporate?"

1. Verify the coordinator spawned at least 2 researcher subagents
2. Verify the report has inline citations
3. Verify the output has structured sections (not just a wall of text)
4. Time it — note how long the research takes end-to-end

**Extension**: Add a `fact_checker` subagent that the coordinator calls after synthesis to verify the key claims in the final report.

---

## Next

→ [[14_DATA_ANALYSIS_AGENT]] — File upload, code execution, visualization generation, and external publishing
