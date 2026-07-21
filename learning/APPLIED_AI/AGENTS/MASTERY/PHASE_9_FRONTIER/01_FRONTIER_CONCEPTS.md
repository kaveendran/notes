# Phase 9 — Frontier Concepts: Self-Improving Agents, Computer Use & Multimodal

> **The core question**: What are the most important breakthroughs happening right now that will define the next 2-3 years of agent development? This note covers the frontier that working practitioners need to understand.

---

## 9.1 Self-Improving Agents

**The idea**: Can an agent improve its own prompts, tools, or decision-making process based on experience? This is the closest thing to agents that "learn" without gradient updates.

### Automatic Prompt Optimization (APE/OPRO)

**Paper**: "Large Language Models as Optimizers" — Yang et al., Google DeepMind, 2023

The optimizer agent:
1. Runs the current prompt on evaluation examples
2. Scores the results
3. Generates new prompt variants based on what failed
4. Tests the new prompts
5. Keeps the best one

```python
class PromptOptimizer:
    def __init__(self, task_description: str, eval_examples: list[dict]):
        self.task = task_description
        self.examples = eval_examples  # [{"input": "...", "expected": "..."}]
        self.client = Anthropic()
    
    def score_prompt(self, prompt: str) -> float:
        """Run prompt on eval examples, return average score."""
        scores = []
        
        for ex in self.examples[:10]:  # Use subset for speed
            response = self.client.messages.create(
                model="claude-haiku-4-5-20251001",  # Cheap for eval
                max_tokens=512,
                system=prompt,
                messages=[{"role": "user", "content": ex["input"]}]
            ).content[0].text
            
            # Score with LLM judge
            judge = self.client.messages.create(
                model="claude-haiku-4-5-20251001",
                max_tokens=64,
                messages=[{
                    "role": "user",
                    "content": f"""Score 1-10: Expected: {ex['expected']}\nGot: {response}\nScore:"""
                }]
            ).content[0].text
            
            try:
                scores.append(float(judge.strip()[:2]))
            except:
                scores.append(5.0)
        
        return sum(scores) / len(scores)
    
    def optimize(self, initial_prompt: str, iterations: int = 5) -> str:
        """Iteratively improve the prompt."""
        
        current_prompt = initial_prompt
        current_score = self.score_prompt(current_prompt)
        history = [(current_prompt, current_score)]
        
        for iteration in range(iterations):
            print(f"Iteration {iteration+1}: score={current_score:.2f}")
            
            # Ask optimizer to generate better prompts
            variants_response = self.client.messages.create(
                model="claude-sonnet-4-6",
                max_tokens=2048,
                messages=[{
                    "role": "user",
                    "content": f"""Task: {self.task}

Current prompt (score: {current_score:.1f}/10):
{current_prompt}

Optimization history:
{chr(10).join([f"Score {s:.1f}: {p[:100]}" for p, s in history[-3:]])}

Generate 3 improved prompt variants. Address any weaknesses.
Format: VARIANT_1: [prompt]\nVARIANT_2: [prompt]\nVARIANT_3: [prompt]"""
                }]
            ).content[0].text
            
            # Parse variants
            variants = []
            for i in range(1, 4):
                if f"VARIANT_{i}:" in variants_response:
                    variant = variants_response.split(f"VARIANT_{i}:", 1)[1]
                    if f"VARIANT_{i+1}:" in variant:
                        variant = variant.split(f"VARIANT_{i+1}:", 1)[0]
                    variants.append(variant.strip())
            
            # Score each variant
            for variant in variants:
                score = self.score_prompt(variant)
                history.append((variant, score))
                
                if score > current_score:
                    current_prompt = variant
                    current_score = score
        
        print(f"Final score: {current_score:.2f}")
        return current_prompt

# Usage
optimizer = PromptOptimizer(
    task_description="Classify customer support tickets as: billing, technical, feature_request, other",
    eval_examples=[
        {"input": "My card was charged twice", "expected": "billing"},
        {"input": "The app crashes when I log in", "expected": "technical"},
        {"input": "Can you add dark mode?", "expected": "feature_request"},
    ]
)

best_prompt = optimizer.optimize("Classify this customer support ticket.", iterations=5)
print(f"Optimized prompt:\n{best_prompt}")
```

---

## 9.2 Computer Use Agents

Claude's computer use capability lets agents control a computer: click buttons, type text, take screenshots, navigate websites.

```python
import anthropic
import base64
from PIL import ImageGrab  # For screenshots

client = anthropic.Anthropic()

def take_screenshot() -> str:
    """Take a screenshot and return as base64."""
    screenshot = ImageGrab.grab()
    import io
    buffer = io.BytesIO()
    screenshot.save(buffer, format='PNG')
    return base64.b64encode(buffer.getvalue()).decode()

def run_computer_use_agent(task: str):
    """Run an agent that can control the computer."""
    
    tools = [
        {
            "type": "computer_20241022",
            "name": "computer",
            "display_width_px": 1920,
            "display_height_px": 1080,
            "display_number": 1,
        },
        {
            "type": "text_editor_20241022",
            "name": "str_replace_editor"
        },
        {
            "type": "bash_20241022",
            "name": "bash"
        }
    ]
    
    messages = [{"role": "user", "content": task}]
    
    while True:
        response = client.messages.create(
            model="claude-opus-4-7",  # Computer use requires Opus
            max_tokens=4096,
            tools=tools,
            messages=messages
        )
        
        # Process tool calls
        for block in response.content:
            if block.type == "tool_use":
                if block.name == "computer":
                    action = block.input["action"]
                    
                    if action == "screenshot":
                        screenshot_b64 = take_screenshot()
                        # Return screenshot to Claude
                        messages.append({"role": "assistant", "content": response.content})
                        messages.append({
                            "role": "user",
                            "content": [{
                                "type": "tool_result",
                                "tool_use_id": block.id,
                                "content": [{
                                    "type": "image",
                                    "source": {
                                        "type": "base64",
                                        "media_type": "image/png",
                                        "data": screenshot_b64
                                    }
                                }]
                            }]
                        })
                    
                    elif action == "left_click":
                        # Execute click at coordinates
                        import pyautogui
                        pyautogui.click(block.input["coordinate"][0], 
                                       block.input["coordinate"][1])
                    
                    elif action == "type":
                        import pyautogui
                        pyautogui.typewrite(block.input["text"])
        
        if response.stop_reason == "end_turn":
            return response.content[-1].text if hasattr(response.content[-1], 'text') else "Done"

# Usage (example tasks)
# run_computer_use_agent("Open a browser, go to google.com, search for 'LangGraph tutorial'")
# run_computer_use_agent("Open Notepad and write a Python hello world program")
```

---

## 9.3 Long-Horizon Task Execution

The hardest problem in agents: tasks that take hours or days, require many steps, and where early mistakes compound into catastrophic failures.

**Key papers**: 
- OpenDevin (2024) — SWE-bench achieving agent for software development
- Claude's Projects (2024) — persistent memory across sessions
- Voyager (2023) — lifelong learning agent in Minecraft

### Design principles for long-horizon agents

```
PRINCIPLE 1: CHECKPOINTS
Save state frequently. Every 10 steps at minimum.
Enable resumption from any checkpoint.

PRINCIPLE 2: PROGRESSIVE COMMITMENT  
Start with low-commitment actions (reading, planning).
Only take high-commitment actions (writing files, sending emails)
after planning is verified.

PRINCIPLE 3: REVERSIBILITY PREFERENCE
Always prefer reversible actions over irreversible ones.
Delete to Trash, not permanent delete.
Draft emails, don't send automatically.

PRINCIPLE 4: EXPLICIT UNCERTAINTY
When the agent is uncertain, it should say so and ask,
rather than guess and proceed.

PRINCIPLE 5: BOUNDED EXPLORATION
Define the search space explicitly.
"Research this topic" without bounds leads to infinite loops.
"Research this topic, read max 10 sources, in max 30 minutes" is bounded.
```

```python
class LongHorizonAgent:
    def __init__(self, task: str, max_hours: float = 2.0):
        self.task = task
        self.max_hours = max_hours
        self.start_time = None
        self.plan: list[str] = []
        self.completed_steps: list[str] = []
        self.checkpoints: list[dict] = []
    
    async def plan_task(self) -> list[str]:
        """Generate an explicit plan before starting execution."""
        response = self.client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=[{
                "role": "user",
                "content": f"""Create a detailed plan for this task:
{self.task}

Requirements:
- Maximum {self.max_hours} hours
- Each step must be verifiable (we can check if it's done)
- Mark high-risk steps with [HITL] (needs human approval)
- Mark irreversible steps with [IRREVERSIBLE]

Format: numbered list of steps"""
            }]
        ).content[0].text
        
        # Parse steps
        lines = [l.strip() for l in response.split('\n') if l.strip()]
        steps = [l for l in lines if l[0].isdigit()]
        return steps
    
    async def execute_with_checkpoints(self):
        """Execute with periodic state saves."""
        
        import time
        self.start_time = time.time()
        
        # Plan first
        self.plan = await self.plan_task()
        print(f"Plan created: {len(self.plan)} steps")
        
        for i, step in enumerate(self.plan):
            # Check time budget
            elapsed_hours = (time.time() - self.start_time) / 3600
            if elapsed_hours > self.max_hours:
                print(f"Time budget exceeded after step {i}")
                break
            
            # HITL for risky steps
            if "[HITL]" in step:
                approved = input(f"\nApprove step {i+1}: {step}\n(y/n): ").lower() == 'y'
                if not approved:
                    print(f"Step {i+1} skipped by user")
                    continue
            
            print(f"Executing step {i+1}/{len(self.plan)}: {step[:80]}")
            
            # Execute the step
            # (actual execution logic here)
            
            self.completed_steps.append(step)
            
            # Checkpoint every 5 steps
            if i % 5 == 0:
                self._save_checkpoint(i)
    
    def _save_checkpoint(self, step_idx: int):
        """Save current state to enable resumption."""
        checkpoint = {
            "step_index": step_idx,
            "completed_steps": self.completed_steps.copy(),
            "timestamp": time.time()
        }
        self.checkpoints.append(checkpoint)
        
        # Persist to disk
        import json
        with open(f"checkpoint_{step_idx}.json", 'w') as f:
            json.dump(checkpoint, f)
```

---

## 9.4 The Frontier Research You Need to Track

### Self-RAG (2023) — Agents that know when to retrieve
Asai et al.: instead of always retrieving context, the agent generates a "retrieval token" that signals whether external knowledge is needed. Dramatically reduces unnecessary retrieval.

### Meta-prompting (2024) — Agents that write their own prompts
Zhou et al.: a "meta" LLM that designs the prompts for specialist LLMs in a pipeline. The meta-model figures out the best division of labor.

### Agent alignment (ongoing)
- Constitutional AI (Anthropic): agents follow a set of principles, can be asked to critique their own outputs
- RLHF for agents: human feedback shapes agent behavior over many interactions
- Debate (OpenAI): agents argue against each other, human judges winner — winner's behaviors are reinforced

### Embodied agents (2024-2025)
Agents connected to physical actuators (robots). The same reasoning frameworks (ReAct, LATS) apply, but:
- Actions have physical consequences
- Observations are sensory (images, depth sensors)
- Time constraints are hard (can't think too long)

---

## Key Insights

1. **Self-improvement is the holy grail** — agents that improve their own prompts based on feedback reduce the human labor of prompt engineering dramatically
2. **Computer use changes the scope of what's automatable** — if an agent can use any GUI, it can automate any human task. The bottleneck becomes trust and safety, not capability.
3. **Long-horizon tasks are a reliability problem, not a capability problem** — modern LLMs can reason about complex tasks. The failure mode is context loss, state corruption, and cascading errors.
4. **Follow these researchers**: Yao Shunyu (ReAct/ToT/LATS), Shinn (Reflexion), Andrew Ng (agent patterns), Harrison Chase (LangChain), Anthropic safety team (alignment)

---

*Prev: [[../PHASE_8_FRAMEWORKS/01_LANGGRAPH_DEEP]] | Next: [[../CAPSTONES/CAP_01_AUTONOMOUS_RESEARCH_PLATFORM]]*
