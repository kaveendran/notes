# Deep Agents SDK — Lab Curriculum

Parent: [[AGENT HARNESS]]

> **Goal**: Go from zero to production-grade agent systems with LangChain Deep Agents (Python SDK). Each lab builds on the previous one using a single continuous project thread.

---

## What This Curriculum Is

This is NOT a reformat of the docs. It is a **bottom-up build** — you will construct a real system piece by piece, adding one capability per lab. By Lab 18 you have a production multi-agent platform.

The running project: **a market intelligence agent** that researches companies, analyzes data, writes reports, and remembers what it has learned about your industry — exactly the kind of thing that would take weeks to build manually.

---

## Why Deep Agents vs Other Frameworks

| You need...                                 | Use...             |
| ------------------------------------------- | ------------------ |
| Multi-model support + open-source harness   | Deep Agents        |
| Complex stateful custom graphs              | LangGraph directly |
| OpenAI-only, simple workflows               | OpenAI Agents SDK  |
| Role-based agent teams (beginner-friendly)  | CrewAI             |
| Document-heavy / RAG-first                  | LlamaIndex Agents  |

Deep Agents sits above raw LangGraph but below CrewAI in abstraction. Its moat: **pluggable virtual filesystems**, **model-agnostic**, **AGENTS.md memory**, **progressive-disclosure skills**, and **deployable via `deepagents deploy`** with zero infrastructure setup.

---

## Prerequisites

- Python 3.11+
- Comfort with LangChain basics (tools, chat models)
- Basic understanding of [[AGENT HARNESS]] concepts
- API key for at least one provider (Anthropic recommended)

---

## Curriculum Map

```
PHASE 1 — FOUNDATIONS
  Lab 01  First Agent + Harness Orientation
  Lab 02  Models, Tools, System Prompts

PHASE 2 — CONTEXT ARCHITECTURE
  Lab 03  Backends — Where Agent Data Lives
  Lab 04  Context Engineering — Compression, Offloading, Isolation

PHASE 3 — MULTI-AGENT ORCHESTRATION
  Lab 05  Synchronous Subagents
  Lab 06  Async Subagents — Background Tasks

PHASE 4 — MEMORY & SKILLS
  Lab 07  Persistent Memory — AGENTS.md + StoreBackend
  Lab 08  Skills — Progressive Disclosure

PHASE 5 — SAFETY & CONTROL
  Lab 09  Permissions — Filesystem Access Control
  Lab 10  Human-in-the-Loop — Interrupt & Resume
  Lab 11  Sandboxes — Isolated Code Execution

PHASE 6 — STREAMING & OBSERVABILITY
  Lab 12  Streaming — Real-Time Visibility

PHASE 7 — USE CASE IMPLEMENTATIONS
  Lab 13  Deep Research Agent
  Lab 14  Data Analysis Agent
  Lab 15  Content Builder Agent

PHASE 8 — PRODUCTION
  Lab 16  CLI, MCP Tools, Configuration
  Lab 17  Deployment, Multi-Tenancy, Production Safeguards
  Lab 18  ACP + Frontend Integration
```

---

## Lab Files

| Lab | File | Core Concept |
|-----|------|--------------|
| 01 | [[01_FIRST_AGENT]] | `create_deep_agent`, invoke, auto-capabilities |
| 02 | [[02_MODELS_TOOLS_PROMPTS]] | Model config, tools, system prompts, middleware |
| 03 | [[03_BACKENDS]] | StateBackend, FilesystemBackend, StoreBackend, CompositeBackend |
| 04 | [[04_CONTEXT_ENGINEERING]] | Offloading, summarization, runtime context |
| 05 | [[05_SUBAGENTS_SYNC]] | Delegation, context isolation, orchestrator-worker |
| 06 | [[06_ASYNC_SUBAGENTS]] | Background tasks, non-blocking execution |
| 07 | [[07_MEMORY]] | AGENTS.md, StoreBackend scoping, background consolidation |
| 08 | [[08_SKILLS]] | SKILL.md, progressive disclosure, reusable capabilities |
| 09 | [[09_PERMISSIONS]] | Filesystem rules, glob patterns, first-match-wins |
| 10 | [[10_HUMAN_IN_THE_LOOP]] | Interrupt/resume, decision types, checkpointer |
| 11 | [[11_SANDBOXES]] | Modal/Daytona/Runloop, thread-scoped, secrets |
| 12 | [[12_STREAMING]] | Stream modes, subgraph events, namespace routing |
| 13 | [[13_DEEP_RESEARCH_AGENT]] | Full research pipeline use case |
| 14 | [[14_DATA_ANALYSIS_AGENT]] | CSV analysis + visualization use case |
| 15 | [[15_CONTENT_BUILDER_AGENT]] | Brand voice + skills + image gen use case |
| 16 | [[16_CLI_AND_MCP]] | Terminal agent, MCP tools, config |
| 17 | [[17_PRODUCTION_DEPLOY]] | LangSmith deployment, multi-tenancy, rate limiting |
| 18 | [[18_ACP_AND_FRONTEND]] | Editor integration, React useStream |

---

## Key Vocabulary (Before You Start)

| Term | What It Is | Real-World Analogy |
|------|-----------|-------------------|
| Backend | Where the agent's virtual filesystem lives | S3 bucket vs RAM vs local disk |
| Skill | Bundle of instructions loaded on-demand | SOP document pulled when task matches |
| AGENTS.md | Persistent memory always in system prompt | Onboarding doc for the agent |
| Middleware | Wraps tool/model calls to add behavior | Express.js middleware |
| SubAgent | Child agent with isolated context | Outsourcing a task to a specialist |
| Runtime context | Per-run data (user ID, API keys) | HTTP request headers |
| Interrupt | Pause for human approval | `git push` requiring PR review |
| CompositeBackend | Routes paths to different backends | DNS routing different subdomains |
