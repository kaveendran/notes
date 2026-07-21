# Vibe Coding and AI-Supported Engineering — Master Overview

> **The central claim**: The bottleneck in software engineering is no longer typing speed or syntax recall. It is *intent clarity* — how precisely you can express what you want to a system that can implement it. Mastering AI-supported engineering means mastering the art of communicating intent.

---

## What Is Vibe Coding?

Term coined by **Andrej Karpathy** (February 2025):

> "There's a new kind of coding I call 'vibe coding', where you fully give in to the vibes, embrace exponentials, and forget that the code even exists. You just see, you say some stuff, and stuff happens. It's not programming, it's more like describing what you want."

This is a spectrum, not a binary:

```
TRADITIONAL                                          FULL VIBE
─────────────────────────────────────────────────────────────→
You write                You review              AI writes
every line           AI-generated diffs        everything;
manually              before accepting          you curate

← more control                              more throughput →
← slower                                            faster →
← more certain                             more uncertain →
```

**Neither extreme is correct.** The best AI-supported engineers work in the middle — using AI for heavy lifting, applying their judgment at critical decision points.

---

## The Mental Shift Required

Traditional coding: **You are the implementer.**
```
Intent → [You] → Code
```

AI-supported engineering: **You are the director.**
```
Intent → [You describe] → [AI implements] → [You verify] → Code
```

The skills that matter shift:

| Traditional | AI-Supported |
|------------|--------------|
| Memorize syntax | Write clear intent |
| Implement algorithms | Verify algorithm correctness |
| Debug line by line | Diagnose AI failure modes |
| Write tests manually | Design test criteria |
| Google documentation | Describe requirements |
| Careful about typing errors | Careful about scope creep |

You must become a **better thinker about problems** and a **more ruthless verifier** of solutions.

---

## The Stack

Your AI engineering stack has several layers:

```
┌─────────────────────────────────────────────────────┐
│              INTENT LAYER                           │
│   What you want to build (your job)                 │
├─────────────────────────────────────────────────────┤
│              CONTEXT LAYER                          │
│   CLAUDE.md, memory, project structure              │
│   (shapes what the AI understands about your work)  │
├─────────────────────────────────────────────────────┤
│              ORCHESTRATION LAYER                    │
│   Ralph Loop, multi-agent, hooks                    │
│   (how you coordinate AI work)                      │
├─────────────────────────────────────────────────────┤
│              TOOL LAYER                             │
│   Claude Code CLI, MCP servers, extensions          │
│   (what the AI can actually do)                     │
├─────────────────────────────────────────────────────┤
│              MODEL LAYER                            │
│   Claude Opus/Sonnet/Haiku                          │
│   (the intelligence doing the work)                 │
└─────────────────────────────────────────────────────┘
```

Most people only think about the bottom two layers. The top three are where mastery lives.

---

## The Three Patterns of AI Engineering

### Pattern 1: Conversational (Interactive)
```
You: "Add pagination to the user list endpoint"
AI:  [implements, shows diff]
You: [review, accept/reject/refine]
```
Best for: Exploratory work, design decisions, debugging.

### Pattern 2: Ralph Loop (Autonomous Iteration)
```
You: [write complete task spec]
AI:  [implements → tests → fixes → iterates → completes]
You: [review final result]
```
Best for: Well-defined tasks with clear success criteria.
See: [[03_RALPH_LOOP_MASTERY]]

### Pattern 3: Multi-Agent Orchestration
```
You: [define work breakdown]
AI Orchestrator: [decomposes and delegates]
Agent A, B, C: [work in parallel on independent pieces]
AI Orchestrator: [integrates results]
You: [review integrated result]
```
Best for: Large features with independent components.
See: [[06_MULTI_AGENT_WORKFLOWS]]

---

## The AI Engineering Mindset

**Rule 1: Be the architect, not the bricklayer.**
Your time is worth more when thinking about structure, interfaces, and decisions — not implementing them. Let AI lay bricks.

**Rule 2: Clear criteria = better output.**
The single biggest determinant of AI output quality is how precisely you defined success. Vague prompt → vague result. Precise criteria → verifiable result.

**Rule 3: Always verify the diff.**
AI code that passes tests may still be wrong. Read every change. You own all code that enters your codebase, regardless of who wrote it.

**Rule 4: Context is capital.**
A well-written CLAUDE.md is worth 10 hours of prompt correction. Invest in context.

**Rule 5: Iteration > perfection.**
You don't need to get it right in one shot. The Ralph Loop exists precisely because iteration is cheaper than specification.

---

## Curriculum Map

| # | Module | What You Learn |
|---|--------|---------------|
| 01 | [[01_CLAUDE_CODE_SETUP]] | Install, configure, permission modes, MCP setup |
| 02 | [[02_CONTEXT_ENGINEERING]] | CLAUDE.md design, memory, project context patterns |
| 03 | [[03_RALPH_LOOP_MASTERY]] | Ralph Loop: prompt writing, completion promises, Windows setup |
| 04 | [[04_MCP_SERVERS]] | Available MCPs, when to use each, setup guides |
| 05 | [[05_HOOKS_AND_AUTOMATION]] | Hooks system, stop hooks, pre/post tool hooks |
| 06 | [[06_MULTI_AGENT_WORKFLOWS]] | Spawning agents, parallel tasks, orchestration |
| 07 | [[07_PROMPT_ENGINEERING_FOR_CODE]] | Prompting patterns that produce good code |
| 08 | [[08_VERIFICATION_AND_TRUST]] | Reviewing AI output, testing strategies, when to push back |
| 09 | [[09_COMPLETE_WORKFLOWS]] | End-to-end worked examples for real scenarios |

---

## Resources

- [Geoffrey Huntley — Ralph Wiggum Technique](https://ghuntley.com/ralph/)
- [Andrej Karpathy — Vibe Coding](https://x.com/karpathy/status/1886192184808149388)
- [Simon Willison — Thinking about AI-assisted coding](https://simonwillison.net/2025/Mar/11/using-llms-for-code/)
- [Anthropic — Claude Code Overview](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Ralph Orchestrator (Mikey O'Brien)](https://github.com/mikeyobrien/ralph-orchestrator)
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

→ Start with [[01_CLAUDE_CODE_SETUP]]
