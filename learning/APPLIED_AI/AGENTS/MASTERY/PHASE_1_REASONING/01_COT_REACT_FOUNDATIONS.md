# Phase 1 — Reasoning Architecture: CoT & ReAct Foundations

> **The core question**: How does an LLM move from "predict the next token" to "solve a multi-step problem"? The answer is reasoning prompting. CoT and ReAct are the two foundations everything else is built on.

---

## 1.1 Why Reasoning Prompting Matters

Before 2022, LLMs were used as direct input → output transformers. You ask "What is 48 × 37?" and the model guesses. It often gets it wrong on complex problems because it doesn't have space to work through intermediate steps.

The insight: **if you give the model space to reason, it reasons better**. Not because you're adding information — because you're changing the computation graph. Each generated token becomes context for the next token. Intermediate reasoning tokens become "scratchpad" that guides the final answer.

This is not just a prompting trick. It's a fundamental property of autoregressive transformers: the model can "compute" more by generating more.

---

## 1.2 Chain-of-Thought (CoT)

**Paper**: "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" — Wei et al., Google Brain, 2022

**The breakthrough**: Adding "Let's think step by step" before the answer, or providing worked examples with reasoning chains, dramatically improved LLM performance on multi-step reasoning tasks.

### How it works

```
Standard prompting:
User: Roger has 5 tennis balls. He buys 2 more cans of 3 each. How many?
Model: 11

CoT prompting:
User: Roger has 5 tennis balls. He buys 2 more cans of 3 each. How many?
       Think through this step by step.
Model: Roger starts with 5 tennis balls.
       He buys 2 cans × 3 balls each = 6 more balls.
       5 + 6 = 11 tennis balls.
       The answer is 11.
```

Both get 11 here. The difference appears on harder problems where the direct approach fails.

### Two flavors

**Few-shot CoT**: Provide examples with reasoning chains
```python
examples = """
Q: A juggler can juggle 16 balls. Half are golf balls, 
   half of those are blue. How many blue golf balls?
A: The juggler juggles 16 balls total.
   Half are golf balls: 16/2 = 8 golf balls.
   Half of those are blue: 8/2 = 4 blue golf balls.
   Answer: 4

Q: {new_question}
A: Let me think through this step by step.
"""
```

**Zero-shot CoT**: Just add "Let's think step by step" (Kojima et al. 2022)
```python
prompt = f"{question}\n\nLet's think step by step."
```

Zero-shot CoT is surprisingly powerful and is now baked into every major model's system prompt or fine-tuning.

### When CoT helps vs hurts

CoT helps: math problems, logic puzzles, multi-step reasoning, code debugging
CoT hurts: simple factual questions (adds latency, no benefit), commonsense single-step queries

**Critical insight**: CoT is not just for user-facing output. You can use it internally in your agent to reason about tool selection, action planning, and error recovery. This is the bridge to ReAct.

---

## 1.3 Zero-Shot ReAct: The Standard Agent Loop

**Paper**: "ReAct: Synergizing Reasoning and Acting in Language Models" — Yao et al., Princeton/Google, 2022

**The breakthrough**: Combine reasoning (like CoT) with acting (tool calls) in an interleaved loop. The model reasons about what to do, does it, observes the result, and reasons again.

### The Loop Structure

```
Thought: I need to find the current price of AAPL stock.
Action: search("AAPL stock price today")
Observation: Apple Inc. (AAPL) is trading at $189.43

Thought: Now I have the price. I need to compare it to last week's price.
Action: search("AAPL stock price last week")
Observation: One week ago AAPL was $182.15

Thought: I can now calculate the change.
         $189.43 - $182.15 = $7.28 increase
         Percentage: ($7.28 / $182.15) × 100 = 3.997% ≈ 4%
Action: finish("AAPL stock has increased by $7.28 (≈4%) over the past week")
```

### Why the interleaving matters

In pure tool-use without reasoning (function calling), the model blindly executes tools. It can't:
- Adapt its plan when an observation contradicts its assumption
- Reason about whether a tool result is plausible
- Decompose its remaining task after partial progress

ReAct's Thought steps do this. They give the model a "scratch pad" between actions.

### Implementing ReAct from scratch

```python
from anthropic import Anthropic
import json

client = Anthropic()

SYSTEM_PROMPT = """You are an agent that uses tools to answer questions.
For each step, you MUST follow this format exactly:

Thought: [your reasoning about what to do next]
Action: [tool_name]([arguments])

OR if you have the final answer:

Thought: [final reasoning]
Answer: [your final answer]

Available tools:
- search(query: str) -> str: Search the web
- calculator(expression: str) -> float: Evaluate math
- lookup(key: str) -> str: Look up a fact
"""

def parse_action(text: str) -> tuple[str, str] | None:
    """Extract tool name and args from Action: line."""
    import re
    match = re.search(r'Action:\s*(\w+)\((.+)\)', text)
    if match:
        return match.group(1), match.group(2).strip('"\'')
    return None

def run_tool(name: str, args: str) -> str:
    """Dispatch to actual tool implementations."""
    if name == "calculator":
        try:
            return str(eval(args))  # In production: use safe_eval
        except Exception as e:
            return f"Error: {e}"
    elif name == "search":
        return f"[Search result for: {args}]"  # Replace with real search
    return f"Unknown tool: {name}"

def react_agent(question: str, max_steps: int = 10) -> str:
    messages = [{"role": "user", "content": question}]
    
    for step in range(max_steps):
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            system=SYSTEM_PROMPT,
            messages=messages,
        )
        
        output = response.content[0].text
        messages.append({"role": "assistant", "content": output})
        
        # Check for final answer
        if "Answer:" in output:
            answer_line = [l for l in output.split('\n') if l.startswith('Answer:')]
            if answer_line:
                return answer_line[0].replace('Answer:', '').strip()
        
        # Parse and execute action
        action = parse_action(output)
        if action:
            tool_name, tool_args = action
            observation = run_tool(tool_name, tool_args)
            messages.append({
                "role": "user",
                "content": f"Observation: {observation}"
            })
        else:
            # No action found — agent is stuck
            return "Agent could not complete task."
    
    return "Max steps reached."

# Usage
result = react_agent("What is 15% of 847 plus the square root of 144?")
print(result)
```

### Common ReAct failure modes

| Failure | Cause | Fix |
|---------|-------|-----|
| Infinite loop | Agent keeps searching the same thing | Add observation deduplication |
| Hallucinated observations | Model fabricates tool results | Strict parsing — if no tool called, stop |
| Premature answers | Answers before enough evidence | Require minimum N observations |
| Tool call errors | Malformed arguments | Schema validation + retry |

---

## 1.4 The Problem ReAct Doesn't Solve

ReAct is greedy — it commits to the next action immediately and can't backtrack. If step 3 was a mistake, steps 4-10 continue building on that mistake.

This is fine for most tasks. But for tasks with branching decision trees (writing, debugging complex code, strategic planning), you need something that can explore multiple paths before committing.

That is Tree of Thoughts and LATS — covered in the next two notes.

---

## Key Insights

1. **CoT and ReAct are not prompting tricks** — they change the computation by creating intermediate tokens that become context for future tokens
2. **Every major agent framework is a ReAct variant** — LangChain, LangGraph, OpenAI Agents, Deep Agents SDK all implement the Thought → Action → Observation loop under the hood
3. **The system prompt is the agent's architecture** — how you structure the prompt determines how the agent reasons
4. **Observations must be grounded** — if your tool returns garbage, the agent's reasoning will be garbage. Tool reliability is more important than prompt quality

---

## Exercises

1. Implement the `react_agent` function above with real search (use `tavily-python` or `duckduckgo-search`)
2. Add a step counter and cost tracker to the loop
3. Break the agent intentionally: make a tool return an error. Does the agent recover?
4. Compare the same task with and without CoT in the system prompt. Measure token usage and accuracy.

---

*Prev: [[00_MASTERY_ROADMAP]] | Next: [[02_TREE_OF_THOUGHTS]]*
