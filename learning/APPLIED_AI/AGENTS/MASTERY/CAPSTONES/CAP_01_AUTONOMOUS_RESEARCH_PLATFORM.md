# Capstone 1 — Autonomous Research Platform

> **Project**: A multi-agent system that takes any research question, autonomously searches the web and academic sources, reads papers, synthesizes findings, and produces a professional research report — with quality evaluation built in.

**Skills applied from**: Phase 1 (ToT for query planning), Phase 2 (MCP for tools), Phase 3 (hierarchical agents), Phase 4 (semantic memory for deduplication), Phase 6 (LLM-as-judge for quality), Phase 7 (cost tracking, streaming)

---

## Architecture

```
User Question
     │
     ▼
┌────────────┐
│   PLANNER  │  ← Breaks question into sub-questions, identifies sources
└─────┬──────┘
      │ sub-questions
      ▼
┌─────────────────────────────────────────┐
│           SEARCH COORDINATOR            │
│                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────┐  │
│  │ Web      │  │ Arxiv    │  │ Wiki │  │ ← Parallel search agents
│  │ Searcher │  │ Searcher │  │     │  │
│  └────┬─────┘  └────┬─────┘  └──┬───┘  │
└───────┼─────────────┼────────────┼──────┘
        │             │            │
        ▼             ▼            ▼
┌───────────────────────────────────────┐
│           READING AGENT               │
│  Reads URLs, extracts key insights    │
│  Deduplicates via semantic memory     │
└─────────────────┬─────────────────────┘
                  │ extracted facts
                  ▼
          ┌───────────────┐
          │  SYNTHESIZER  │  ← Combines all findings into narrative
          └───────┬───────┘
                  │ draft report
                  ▼
          ┌───────────────┐
          │   EVALUATOR   │  ← LLM-as-judge: quality, completeness, accuracy
          └───────┬───────┘
                  │ if quality < 7: loop back
                  ▼
          Final Research Report
```

---

## Setup

```bash
mkdir research_platform && cd research_platform
pip install anthropic tavily-python qdrant-client httpx tiktoken

# Get a free API key: https://tavily.com
export TAVILY_API_KEY="your-key"
export ANTHROPIC_API_KEY="your-key"
```

---

## Full Implementation

```python
# research_platform.py
import asyncio
import httpx
import json
import os
import time
from dataclasses import dataclass, field
from typing import Optional
from anthropic import Anthropic
from tavily import TavilyClient

client = Anthropic()
tavily = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

# ─── Data Models ─────────────────────────────────────────────────────────────

@dataclass
class ResearchResult:
    question: str
    findings: list[str]
    sources: list[str]
    
@dataclass
class ResearchReport:
    title: str
    question: str
    executive_summary: str
    sections: list[dict]  # [{"heading": str, "content": str}]
    sources: list[str]
    quality_score: float
    generation_time_seconds: float
    total_sources_read: int

# ─── Phase 1: Query Planning ─────────────────────────────────────────────────

def plan_research(question: str) -> dict:
    """Break a research question into structured sub-questions and search strategy."""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{
            "role": "user",
            "content": f"""You are a research planning expert.

Research question: {question}

Create a research plan:
1. LIST 3-5 specific sub-questions that together answer the main question
2. IDENTIFY the best search queries for each sub-question  
3. SUGGEST what type of sources would be most valuable (academic, news, official docs, etc.)

Format as JSON:
{{
  "sub_questions": ["...", "...", "..."],
  "search_queries": ["...", "...", "..."],
  "source_types": ["academic", "news", "technical"],
  "key_terms": ["...", "..."]
}}"""
        }]
    )
    
    text = response.content[0].text
    try:
        # Extract JSON
        import re
        json_match = re.search(r'\{.*\}', text, re.DOTALL)
        if json_match:
            return json.loads(json_match.group())
    except:
        pass
    
    # Fallback
    return {
        "sub_questions": [question],
        "search_queries": [question],
        "source_types": ["general"],
        "key_terms": question.split()[:5]
    }

# ─── Phase 2: Search ──────────────────────────────────────────────────────────

async def search_web(query: str, max_results: int = 5) -> list[dict]:
    """Search the web using Tavily."""
    try:
        results = tavily.search(
            query=query,
            max_results=max_results,
            include_raw_content=True
        )
        return results.get("results", [])
    except Exception as e:
        print(f"Search error for '{query}': {e}")
        return []

async def search_arxiv(query: str, max_results: int = 3) -> list[dict]:
    """Search ArXiv for academic papers."""
    
    search_url = f"https://export.arxiv.org/api/query?search_query=all:{query.replace(' ', '+')}&max_results={max_results}"
    
    async with httpx.AsyncClient(timeout=15) as http:
        try:
            resp = await http.get(search_url)
            content = resp.text
            
            # Parse ArXiv Atom feed (simplified)
            results = []
            import re
            entries = re.findall(r'<entry>(.*?)</entry>', content, re.DOTALL)
            
            for entry in entries[:max_results]:
                title_match = re.search(r'<title>(.*?)</title>', entry, re.DOTALL)
                summary_match = re.search(r'<summary>(.*?)</summary>', entry, re.DOTALL)
                url_match = re.search(r'<id>(.*?)</id>', entry)
                
                if title_match and summary_match:
                    results.append({
                        "title": title_match.group(1).strip(),
                        "content": summary_match.group(1).strip(),
                        "url": url_match.group(1).strip() if url_match else "",
                        "source": "arxiv"
                    })
            
            return results
        except Exception as e:
            print(f"ArXiv search error: {e}")
            return []

async def parallel_search(queries: list[str]) -> list[dict]:
    """Run multiple searches in parallel."""
    
    all_tasks = []
    for query in queries:
        all_tasks.append(search_web(query))
        all_tasks.append(search_arxiv(query, max_results=2))
    
    results = await asyncio.gather(*all_tasks, return_exceptions=True)
    
    # Flatten and filter errors
    all_results = []
    for result in results:
        if isinstance(result, list):
            all_results.extend(result)
    
    return all_results

# ─── Phase 3: Reading & Extraction ───────────────────────────────────────────

# Simple semantic dedup using a hash set (in production, use Qdrant cosine similarity)
seen_content_hashes: set[str] = set()

def is_duplicate(content: str) -> bool:
    """Check if we've already processed similar content."""
    # Simple hash-based dedup
    content_hash = hash(content[:200])  # Hash first 200 chars
    if content_hash in seen_content_hashes:
        return True
    seen_content_hashes.add(content_hash)
    return False

def extract_insights(source: dict, research_question: str) -> Optional[str]:
    """Extract key insights from a source relevant to the research question."""
    
    content = source.get("raw_content") or source.get("content", "")
    if not content or len(content) < 50:
        return None
    
    if is_duplicate(content):
        return None
    
    # Limit content to avoid token overload
    content = content[:3000]
    
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # Cheap model for extraction
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Research question: {research_question}

Source content:
{content}

Extract 3-5 specific, factual insights from this source that are relevant to the research question.
Only include insights that are specific, verifiable, and not obvious.
If this source has no relevant information, respond with "NO_RELEVANT_INFO".

Format: bullet points starting with "- "
"""
        }]
    )
    
    result = response.content[0].text.strip()
    if "NO_RELEVANT_INFO" in result:
        return None
    
    return result

def extract_all_insights(sources: list[dict], research_question: str) -> list[dict]:
    """Extract insights from all sources."""
    
    insights = []
    
    for source in sources:
        insight_text = extract_insights(source, research_question)
        if insight_text:
            insights.append({
                "insights": insight_text,
                "url": source.get("url", ""),
                "title": source.get("title", "Unknown source")
            })
    
    return insights

# ─── Phase 4: Synthesis ──────────────────────────────────────────────────────

def synthesize_report(question: str, insights: list[dict], plan: dict) -> dict:
    """Synthesize all insights into a structured research report."""
    
    # Format all insights
    insights_text = "\n\n".join([
        f"From '{item['title']}':\n{item['insights']}"
        for item in insights
    ])
    
    sources = [item['url'] for item in insights if item['url']]
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        messages=[{
            "role": "user",
            "content": f"""You are an expert research synthesizer.

Research question: {question}

Key terms to address: {', '.join(plan.get('key_terms', []))}

Extracted insights from {len(insights)} sources:
{insights_text}

Write a comprehensive research report with:
1. EXECUTIVE SUMMARY (2-3 sentences)
2. KEY FINDINGS (3-5 most important discoveries)
3. DETAILED ANALYSIS (organized by sub-topic)
4. CONTRADICTIONS AND GAPS (what sources disagree on, what wasn't found)
5. CONCLUSIONS AND IMPLICATIONS

Use professional academic writing style. Be specific and cite information to sources.
Format the output clearly with section headers."""
        }]
    )
    
    report_text = response.content[0].text
    
    # Parse into sections
    sections = []
    current_section = {"heading": "Introduction", "content": ""}
    
    for line in report_text.split('\n'):
        if line.startswith(('1.', '2.', '3.', '4.', '5.')) or \
           any(line.startswith(h) for h in ['EXECUTIVE SUMMARY', 'KEY FINDINGS', 
                                              'DETAILED ANALYSIS', 'CONTRADICTIONS', 
                                              'CONCLUSIONS']):
            if current_section["content"].strip():
                sections.append(current_section)
            current_section = {"heading": line.strip(), "content": ""}
        else:
            current_section["content"] += line + "\n"
    
    if current_section["content"].strip():
        sections.append(current_section)
    
    # Extract executive summary
    exec_summary = ""
    for section in sections:
        if "EXECUTIVE" in section["heading"].upper() or "SUMMARY" in section["heading"].upper():
            exec_summary = section["content"].strip()
            break
    
    if not exec_summary:
        exec_summary = sections[0]["content"][:300] if sections else report_text[:300]
    
    return {
        "report_text": report_text,
        "sections": sections,
        "sources": sources,
        "executive_summary": exec_summary
    }

# ─── Phase 5: Quality Evaluation ─────────────────────────────────────────────

def evaluate_report_quality(question: str, report_text: str) -> dict:
    """LLM-as-judge evaluation of report quality."""
    
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Evaluate this research report on the following question:
Question: {question}

Report:
{report_text[:3000]}

Evaluate on:
1. COVERAGE (1-10): Does it address all aspects of the question?
2. ACCURACY (1-10): Are claims specific and credible?
3. DEPTH (1-10): Is the analysis substantive?
4. CLARITY (1-10): Is it well-organized and readable?

COVERAGE: [n]
ACCURACY: [n]
DEPTH: [n]
CLARITY: [n]
OVERALL: [n]
VERDICT: PUBLISH / REVISE
WEAKEST_ASPECT: [one specific thing to improve]"""
        }]
    )
    
    text = response.content[0].text
    import re
    
    scores = {}
    for metric in ["COVERAGE", "ACCURACY", "DEPTH", "CLARITY", "OVERALL"]:
        match = re.search(rf"{metric}:\s*(\d+)", text)
        scores[metric.lower()] = int(match.group(1)) if match else 5
    
    verdict_match = re.search(r"VERDICT:\s*(PUBLISH|REVISE)", text)
    weak_match = re.search(r"WEAKEST_ASPECT:\s*(.+)", text)
    
    scores["verdict"] = verdict_match.group(1) if verdict_match else "REVISE"
    scores["weakest_aspect"] = weak_match.group(1).strip() if weak_match else "Not specified"
    
    return scores

# ─── Main Pipeline ────────────────────────────────────────────────────────────

async def run_research_platform(question: str, max_quality_loops: int = 2) -> ResearchReport:
    """Run the complete research pipeline."""
    
    start_time = time.time()
    print(f"\n{'='*60}")
    print(f"Research question: {question}")
    print(f"{'='*60}\n")
    
    # Step 1: Plan
    print("Step 1: Planning research strategy...")
    plan = plan_research(question)
    print(f"  Sub-questions: {len(plan.get('sub_questions', []))}")
    print(f"  Search queries: {len(plan.get('search_queries', []))}")
    
    # Step 2: Search (parallel)
    print("\nStep 2: Searching sources in parallel...")
    search_queries = plan.get("search_queries", [question])
    raw_sources = await parallel_search(search_queries)
    print(f"  Found {len(raw_sources)} raw sources")
    
    # Step 3: Extract insights
    print("\nStep 3: Reading and extracting insights...")
    seen_content_hashes.clear()  # Reset dedup
    insights = extract_all_insights(raw_sources, question)
    print(f"  Extracted insights from {len(insights)} unique sources")
    
    if not insights:
        return ResearchReport(
            title=f"Research: {question[:50]}",
            question=question,
            executive_summary="Insufficient sources found for this topic.",
            sections=[],
            sources=[],
            quality_score=0.0,
            generation_time_seconds=time.time() - start_time,
            total_sources_read=len(raw_sources)
        )
    
    # Step 4: Synthesize + quality loop
    best_report = None
    best_quality = 0.0
    
    for loop in range(max_quality_loops):
        print(f"\nStep 4: Synthesizing report (attempt {loop+1})...")
        
        synthesis = synthesize_report(question, insights, plan)
        
        print("Step 5: Evaluating quality...")
        quality = evaluate_report_quality(question, synthesis["report_text"])
        overall_score = quality.get("overall", 5)
        
        print(f"  Quality score: {overall_score}/10 ({quality.get('verdict', 'UNKNOWN')})")
        
        if overall_score > best_quality:
            best_quality = overall_score
            best_report = synthesis
        
        if quality.get("verdict") == "PUBLISH" or overall_score >= 8:
            print("  Quality threshold met!")
            break
        
        if loop < max_quality_loops - 1:
            print(f"  Improving: {quality.get('weakest_aspect', 'general quality')}")
    
    elapsed = time.time() - start_time
    
    return ResearchReport(
        title=f"Research Report: {question[:80]}",
        question=question,
        executive_summary=best_report["executive_summary"],
        sections=best_report["sections"],
        sources=best_report["sources"],
        quality_score=best_quality,
        generation_time_seconds=elapsed,
        total_sources_read=len(raw_sources)
    )

def format_report(report: ResearchReport) -> str:
    """Format the report for display."""
    
    lines = [
        f"# {report.title}",
        f"\n**Question**: {report.question}",
        f"**Quality Score**: {report.quality_score:.1f}/10",
        f"**Sources Read**: {report.total_sources_read}",
        f"**Generated in**: {report.generation_time_seconds:.1f}s",
        "\n---\n",
        "## Executive Summary\n",
        report.executive_summary,
        "\n---\n",
        "## Full Report\n",
    ]
    
    for section in report.sections:
        lines.append(f"\n### {section['heading']}\n")
        lines.append(section['content'])
    
    if report.sources:
        lines.append("\n---\n## Sources\n")
        for i, source in enumerate(report.sources[:10]):
            lines.append(f"{i+1}. {source}")
    
    return "\n".join(lines)


# ─── Run It ───────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    questions = [
        "What are the most effective techniques for preventing prompt injection attacks in LLM-based systems?",
        # "How does the transformer attention mechanism work, and what are its computational limitations?",
        # "What is the current state of AI agent evaluation benchmarks?"
    ]
    
    for question in questions:
        report = asyncio.run(run_research_platform(question))
        
        formatted = format_report(report)
        print(formatted)
        
        # Save to file
        filename = question[:50].replace(' ', '_').replace('?', '') + ".md"
        with open(filename, 'w', encoding='utf-8') as f:
            f.write(formatted)
        print(f"\nSaved to: {filename}")
```

---

## Extension Challenges

1. **Add PDF reading**: Download and parse ArXiv PDFs for full paper content (use `pypdf2`)
2. **Add citation tracking**: When the report mentions a claim, link it to the specific source that contained that claim
3. **Add iterative refinement**: After the first report, ask the user what's missing and re-run targeted searches
4. **Add a comparison mode**: Research the same topic two weeks apart and show what changed
5. **Add cost tracking**: Show the total cost of the research run (tokens × price per token)
6. **Wire into your AgentPlane architecture**: This is Capstone 1 as a skill in AgentPlane

---

## What You Learned

- How to coordinate multiple agents with different responsibilities (planner, searcher, reader, synthesizer, evaluator)
- How to use LLM-as-judge in a real pipeline to maintain quality
- How semantic deduplication prevents redundant processing
- How to structure a production async pipeline with error handling
- How to balance quality vs. cost (using Haiku for extraction, Sonnet for synthesis)

---

*Next Capstone: [[CAP_02_ENTERPRISE_AGENT_MESH]]*
