# Lab 15 — Use Case: Content Builder Agent

Parent: [[00_CURRICULUM_INDEX]]
Prev: [[14_DATA_ANALYSIS_AGENT]] | Next: [[16_CLI_AND_MCP]]

---

## What You'll Build

A content creation agent that:
- Loads brand voice guidelines from AGENTS.md
- Uses skills for specific content formats (blog posts, LinkedIn, tweets)
- Delegates research to a researcher subagent
- Generates matching hero images with Gemini
- Saves output to structured directories

This use case demonstrates **all four layers working together**: memory (AGENTS.md), skills, subagents, and a real filesystem backend.

---

## Why This Architecture Works

Content creation is repetitive but must be consistent. The problem:
- Brand voice guidelines must apply to EVERY piece of content
- Each content type (blog, LinkedIn, tweet) has different rules
- Research and writing are different cognitive tasks (different models/tools work better)
- Images must match content tone

The solution maps perfectly:
- Brand voice → AGENTS.md (always loaded)
- Format-specific rules → Skills (loaded only when that format is needed)
- Research → Subagent (isolated context)
- Writing + image gen → Main agent with Gemini tool

---

## Project Structure

```
content-project/
├── AGENTS.md                    ← brand voice, always loaded
├── subagents.yaml               ← researcher configuration
├── skills/
│   ├── blog-post/
│   │   └── SKILL.md
│   ├── linkedin-post/
│   │   └── SKILL.md
│   └── tweet-thread/
│       └── SKILL.md
└── output/
    ├── blogs/
    ├── linkedin/
    └── tweets/
```

---

## AGENTS.md — Brand Voice (Always Loaded)

```markdown
# Content Agent Configuration

## Brand Voice
- Tone: Confident, technical, approachable — not corporate or overly formal
- Perspective: First-person plural ("We built...", "Our team found...")
- Avoid: Buzzwords ("synergy", "leverage", "disrupt"), excessive exclamation marks
- Use: Data and specifics > generalities ("42% improvement" not "significant improvement")

## Content Pillars
1. Technical depth — go deeper than surface-level explanations
2. Practitioner focus — written for people who build things, not just read about them
3. Honest tradeoffs — acknowledge limitations and when NOT to use our approach

## Research Standards
- Every factual claim needs a source
- Cite primary sources (papers, official docs) over secondary (blog posts)
- Distinguish: product claims | research findings | our opinions

## Style Guide
- Headers: Title Case for H1, sentence case for H2+
- Code blocks: always specify language tag
- Lists: parallel structure, max 5 items before splitting
- CTAs: One per piece, at the end, not "Learn more" — be specific
```

---

## Skill: blog-post/SKILL.md

```markdown
---
name: Blog Post
description: >
  Write a technical blog post. Use this skill when the user asks for a blog post,
  article, or long-form technical content (800-2000 words).
  Returns: structured draft with hero image suggestion.
---

# Blog Post Writing Guide

## Structure
1. Hook (2-3 sentences): The specific problem or surprising finding
2. Context: Why this matters now (not "forever important")
3. Technical body: 3-5 sections, each with a clear thesis
4. Code examples: real, runnable, not pseudo-code
5. Results/Outcome: specific metrics or outcomes
6. Takeaways: 3-5 actionable bullets
7. CTA: One specific next step

## Before Writing
- Research the topic with the researcher subagent
- Read all research findings before drafting
- Identify the ONE insight that makes this post worth reading

## Output Files
Save to: output/blogs/{slug}/
  - index.md     — the full draft
  - outline.md   — initial outline (write this first)
  - hero.md      — image generation prompt (for Gemini image tool)

## Image Guidance
Hero images should be: abstract visualization of the concept, not literal.
E.g., "distributed systems" → interconnected nodes glowing, not server racks.
```

---

## Subagents Configuration (YAML)

```yaml
# subagents.yaml
subagents:
  - name: researcher
    description: >
      Research a specific topic using web search for factual information,
      current data, and source material. Use me to gather facts before writing.
      Provide a focused question. Returns: key findings with sources.
    system_prompt: |
      You are a research assistant. Search for the specific question given.
      Find 3-5 high-quality sources. Extract key facts with attribution.
      Return a structured brief with inline citations.
    tools:
      - web_search
    model: anthropic:claude-sonnet-4-6
```

---

## Full Implementation

```python
import os
import yaml
from pathlib import Path
from deepagents import create_deep_agent
from deepagents.subagents import SubAgent
from deepagents.backends import FilesystemBackend
from tavily import TavilyClient

# Tools
tavily = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

def web_search(query: str, max_results: int = 5) -> str:
    """Search the web for current information."""
    results = tavily.search(query=query, max_results=max_results, include_raw_content=True)
    return str(results)

def generate_image(prompt: str, output_path: str) -> str:
    """Generate an image using Gemini and save to output_path.
    
    Create hero images for content pieces. The prompt should describe
    the visual concept abstractly.
    """
    # Gemini image generation
    import google.generativeai as genai
    genai.configure(api_key=os.environ["GEMINI_API_KEY"])
    
    model = genai.GenerativeModel("gemini-2.0-flash-exp")
    response = model.generate_content(
        [f"Generate an image: {prompt}"],
        generation_config={"response_modalities": ["IMAGE"]}
    )
    
    # Save the image
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "wb") as f:
        for part in response.candidates[0].content.parts:
            if hasattr(part, "inline_data"):
                f.write(part.inline_data.data)
    
    return f"Image saved to {output_path}"

# Load subagents from YAML
def load_subagents_from_yaml(yaml_path: str) -> list[SubAgent]:
    with open(yaml_path) as f:
        config = yaml.safe_load(f)
    
    subagents = []
    tool_registry = {"web_search": web_search}
    
    for sa_config in config.get("subagents", []):
        tools = [tool_registry[t] for t in sa_config.get("tools", []) if t in tool_registry]
        subagents.append(SubAgent(
            name=sa_config["name"],
            description=sa_config["description"],
            system_prompt=sa_config["system_prompt"],
            tools=tools,
            model=sa_config.get("model", "anthropic:claude-sonnet-4-6"),
        ))
    
    return subagents

project_dir = Path("./content-project")
subagents = load_subagents_from_yaml(str(project_dir / "subagents.yaml"))

# Create agent with all components
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=[web_search, generate_image],
    subagents=subagents,
    backend=FilesystemBackend(root_dir=str(project_dir)),  # real filesystem
    memory=[str(project_dir / "AGENTS.md")],               # brand voice always loaded
    skills=[str(project_dir / "skills/")],                 # format skills on demand
    system_prompt="""You are a content strategist and writer.

    WORKFLOW for any content request:
    1. Identify content type → appropriate skill will be loaded
    2. Use researcher subagent for factual claims
    3. Write outline first → get virtual approval by writing it to a file
    4. Draft full content following the loaded skill's format
    5. Generate hero image using generate_image tool
    6. Save all outputs to the correct directory per skill instructions
    
    Always check AGENTS.md brand voice before writing.
    """,
)

# Run
result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "Write a blog post about why most production agents fail in the first month"
    }]
})
```

---

## The "Last One Wins" Skill Conflict

If you have overlapping skill sources, later sources override earlier ones:

```python
agent = create_deep_agent(
    skills=[
        "/shared/company-skills/",     # company defaults
        "./project-skills/",           # project overrides company
    ]
)
# If both have "blog-post/SKILL.md", project-skills/ version wins
```

Useful for: organization-wide defaults overridden by team or project specifics.

---

## Output Organization by Skill

Each skill defines its own output directory structure. This is how you avoid files scattered everywhere:

```
After a blog post:
  output/blogs/why-agents-fail/
    ├── index.md          ← the full draft
    ├── outline.md        ← initial outline
    └── hero.jpg          ← generated image

After a LinkedIn post:
  output/linkedin/why-agents-fail/
    └── post.md           ← formatted for LinkedIn

After a tweet thread:
  output/tweets/why-agents-fail/
    └── thread.md         ← numbered tweets
```

The filesystem backend makes all of these real files — not just virtual.

---

## Exercise

Build the content pipeline:

1. Create AGENTS.md with your own brand voice guidelines
2. Create at minimum 2 skill files: `blog-post/SKILL.md` and `linkedin-post/SKILL.md`
3. Configure the researcher subagent
4. Run: "Write a blog post about context engineering for AI agents"
5. Verify:
   - Brand voice from AGENTS.md applied (not generic tone)
   - Blog post skill was loaded (visible in tool calls)
   - Researcher subagent was spawned for fact-finding
   - Output files exist at `output/blogs/{slug}/`

**Extension**: Add a `social_scheduler` tool that posts content to Twitter/X API, protected by HITL approval (Lab 10 pattern).

---

## Next

→ [[16_CLI_AND_MCP]] — The Deep Agents terminal coding agent, configuration, and extending with MCP servers
