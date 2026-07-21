# Phase 3 Lab — Build a 12-Agent Fleet with Dynamic Routing

> **Goal**: Build a production-grade agent fleet with 12 specialized agents, dynamic routing based on task semantics, cross-agent state sharing, and a coordinator that can rebalance work when agents fail. This is the most complex orchestration exercise in the curriculum.

---

## The Fleet

```
┌─────────────────────────────────────────────────────────────┐
│                      COORDINATOR                            │
│  Task intake → classify → route → monitor → aggregate       │
└─────────────────────────┬───────────────────────────────────┘
                          │ routes to
     ┌────────────────────┼────────────────────┐
     ▼                    ▼                    ▼
RESEARCH TEAM        ANALYSIS TEAM        CREATION TEAM
  ├─ web_searcher    ├─ data_analyst       ├─ report_writer
  ├─ doc_reader      ├─ code_analyzer      ├─ code_generator
  ├─ arxiv_fetcher   └─ hypothesis_tester  └─ email_drafter
  └─ fact_checker
```

---

## Implementation

```python
# fleet.py
import asyncio
from dataclasses import dataclass, field
from typing import Callable, Any
from anthropic import Anthropic
from enum import Enum

client = Anthropic()

class AgentTeam(str, Enum):
    RESEARCH = "research"
    ANALYSIS = "analysis"
    CREATION = "creation"

@dataclass
class Agent:
    name: str
    team: AgentTeam
    specialization: str
    system_prompt: str
    is_healthy: bool = True
    request_count: int = 0
    failure_count: int = 0
    
    async def execute(self, task: str, context: str = "") -> dict:
        if not self.is_healthy:
            return {"success": False, "error": "Agent is unhealthy", "agent": self.name}
        
        self.request_count += 1
        
        try:
            response = client.messages.create(
                model="claude-sonnet-4-6",
                max_tokens=1024,
                system=self.system_prompt,
                messages=[{
                    "role": "user",
                    "content": f"Task: {task}\n\nContext:\n{context}" if context else task
                }]
            )
            
            return {
                "success": True,
                "result": response.content[0].text,
                "agent": self.name,
                "team": self.team.value,
                "tokens": response.usage.input_tokens + response.usage.output_tokens
            }
        
        except Exception as e:
            self.failure_count += 1
            if self.failure_count > 3:
                self.is_healthy = False
                print(f"  ⚠️ Agent {self.name} marked unhealthy after {self.failure_count} failures")
            return {"success": False, "error": str(e), "agent": self.name}

# ─── Define the Fleet ────────────────────────────────────────────────────────

def build_fleet() -> dict[str, Agent]:
    return {
        # Research Team
        "web_searcher": Agent(
            name="web_searcher", team=AgentTeam.RESEARCH,
            specialization="web research and information gathering",
            system_prompt="You search the web and find accurate, current information. Focus on authoritative sources."
        ),
        "doc_reader": Agent(
            name="doc_reader", team=AgentTeam.RESEARCH,
            specialization="technical documentation reading",
            system_prompt="You read and understand technical documentation. Extract key concepts and practical details."
        ),
        "arxiv_fetcher": Agent(
            name="arxiv_fetcher", team=AgentTeam.RESEARCH,
            specialization="academic papers and research",
            system_prompt="You find and summarize academic papers. Focus on methodology, findings, and practical implications."
        ),
        "fact_checker": Agent(
            name="fact_checker", team=AgentTeam.RESEARCH,
            specialization="fact verification and accuracy checking",
            system_prompt="You verify claims for accuracy. Challenge assumptions, find counter-evidence. Be skeptical."
        ),
        
        # Analysis Team
        "data_analyst": Agent(
            name="data_analyst", team=AgentTeam.ANALYSIS,
            specialization="data analysis and statistics",
            system_prompt="You analyze data, compute statistics, and identify patterns. Be precise with numbers."
        ),
        "code_analyzer": Agent(
            name="code_analyzer", team=AgentTeam.ANALYSIS,
            specialization="code review and analysis",
            system_prompt="You review code for bugs, performance issues, and best practices. Be specific about line numbers and issues."
        ),
        "hypothesis_tester": Agent(
            name="hypothesis_tester", team=AgentTeam.ANALYSIS,
            specialization="hypothesis testing and validation",
            system_prompt="You test hypotheses systematically. Identify conditions under which a claim is true or false."
        ),
        
        # Creation Team
        "report_writer": Agent(
            name="report_writer", team=AgentTeam.CREATION,
            specialization="professional report writing",
            system_prompt="You write clear, professional reports. Structure: executive summary, findings, recommendations. Avoid jargon."
        ),
        "code_generator": Agent(
            name="code_generator", team=AgentTeam.CREATION,
            specialization="Python code generation",
            system_prompt="You write clean, well-tested Python code. Include type hints, docstrings, and error handling. Follow PEP 8."
        ),
        "email_drafter": Agent(
            name="email_drafter", team=AgentTeam.CREATION,
            specialization="professional email drafting",
            system_prompt="You draft clear, professional emails. Match the tone to the context (formal/informal). Keep it concise."
        ),
        
        # Coordinator agents (for sub-team management)
        "research_coordinator": Agent(
            name="research_coordinator", team=AgentTeam.RESEARCH,
            specialization="research team coordination",
            system_prompt="You coordinate research tasks. Break down research questions and assign to appropriate specialists."
        ),
        "synthesis_agent": Agent(
            name="synthesis_agent", team=AgentTeam.CREATION,
            specialization="synthesizing multiple outputs",
            system_prompt="You combine insights from multiple agents into a coherent, unified response. Identify contradictions."
        ),
    }

# ─── Coordinator ─────────────────────────────────────────────────────────────

class FleetCoordinator:
    def __init__(self, fleet: dict[str, Agent]):
        self.fleet = fleet
        self.shared_state: dict = {}  # Cross-agent memory
    
    def get_healthy_team(self, team: AgentTeam) -> list[Agent]:
        """Get healthy agents from a team."""
        return [a for a in self.fleet.values() 
                if a.team == team and a.is_healthy]
    
    async def route_task(self, task: str) -> str:
        """Analyze task and determine routing strategy."""
        
        response = client.messages.create(
            model="claude-haiku-4-5-20251001",
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""Analyze this task and determine the best routing strategy.

Task: {task}

Available teams:
- RESEARCH: finding information, reading docs, fact-checking
- ANALYSIS: data analysis, code review, hypothesis testing
- CREATION: writing reports, generating code, drafting emails

Respond with JSON:
{{"primary_team": "research|analysis|creation",
  "secondary_team": "research|analysis|creation|none",
  "requires_synthesis": true|false,
  "parallel_ok": true|false,
  "suggested_agents": ["agent1", "agent2"]}}

Available agents: web_searcher, doc_reader, arxiv_fetcher, fact_checker,
data_analyst, code_analyzer, hypothesis_tester, report_writer, 
code_generator, email_drafter"""
            }]
        )
        
        try:
            import json, re
            json_match = re.search(r'\{.*\}', response.content[0].text, re.DOTALL)
            if json_match:
                return json.loads(json_match.group())
        except:
            pass
        
        return {"primary_team": "research", "secondary_team": "none",
                "requires_synthesis": False, "parallel_ok": False,
                "suggested_agents": ["web_searcher"]}
    
    async def execute_fleet(self, task: str) -> dict:
        """Execute a task using the appropriate agents from the fleet."""
        
        print(f"\nTask: {task[:80]}...")
        
        # Get routing decision
        routing = await self.route_task(task)
        print(f"Routing: primary={routing['primary_team']}, parallel={routing['parallel_ok']}")
        
        suggested = routing.get("suggested_agents", [])
        agents_to_use = []
        
        for agent_name in suggested:
            if agent_name in self.fleet and self.fleet[agent_name].is_healthy:
                agents_to_use.append(self.fleet[agent_name])
        
        # Fallback if suggested agents are unavailable
        if not agents_to_use:
            primary_team = AgentTeam(routing["primary_team"])
            agents_to_use = self.get_healthy_team(primary_team)[:2]
        
        print(f"Using agents: {[a.name for a in agents_to_use]}")
        
        # Execute (parallel if approved, sequential otherwise)
        results = []
        context = json.dumps(self.shared_state)[:500] if self.shared_state else ""
        
        if routing["parallel_ok"] and len(agents_to_use) > 1:
            # Run all in parallel
            agent_tasks = [agent.execute(task, context) for agent in agents_to_use]
            results = await asyncio.gather(*agent_tasks)
        else:
            # Sequential — each agent sees previous outputs
            for agent in agents_to_use:
                result = await agent.execute(task, context)
                results.append(result)
                if result["success"]:
                    context += f"\n\n[{agent.name}]: {result['result'][:300]}"
        
        # Filter successful results
        successful = [r for r in results if r["success"]]
        
        if not successful:
            return {"success": False, "error": "All agents failed", "results": results}
        
        # Synthesize if needed
        if routing["requires_synthesis"] and len(successful) > 1:
            print("Synthesizing multiple agent outputs...")
            synthesis_agent = self.fleet.get("synthesis_agent")
            if synthesis_agent and synthesis_agent.is_healthy:
                combined = "\n\n".join([f"[{r['agent']}]: {r['result']}" 
                                        for r in successful])
                final = await synthesis_agent.execute(
                    f"Synthesize these outputs for task: {task}\n\n{combined}"
                )
                return final
        
        # Return best single result
        return max(successful, key=lambda r: len(r.get("result", "")))
    
    def fleet_status(self) -> dict:
        """Get status of all agents."""
        return {
            name: {
                "healthy": agent.is_healthy,
                "requests": agent.request_count,
                "failures": agent.failure_count
            }
            for name, agent in self.fleet.items()
        }

# ─── Run It ───────────────────────────────────────────────────────────────────

async def main():
    fleet = build_fleet()
    coordinator = FleetCoordinator(fleet)
    
    test_tasks = [
        "Research the latest developments in transformer architecture efficiency",
        "Analyze this Python code and find bugs: def add(a,b): return a - b",
        "Write a professional email declining a meeting request politely",
        "Summarize the key findings from recent AI safety research papers",
        "Generate a Python function to merge two sorted arrays efficiently",
    ]
    
    for task in test_tasks:
        result = await coordinator.execute_fleet(task)
        if result["success"]:
            print(f"\n✅ Result ({result['agent']}): {result['result'][:200]}...")
        else:
            print(f"\n❌ Failed: {result.get('error')}")
    
    print("\n" + "="*50)
    print("Fleet Status:")
    for name, status in coordinator.fleet_status().items():
        health = "✅" if status["healthy"] else "❌"
        print(f"  {health} {name}: {status['requests']} requests, {status['failures']} failures")

asyncio.run(main())
```

---

## Extension: Dynamic Rebalancing

```python
async def rebalance_fleet(coordinator: FleetCoordinator):
    """Detect overloaded or failed agents and redistribute work."""
    
    status = coordinator.fleet_status()
    
    for name, stats in status.items():
        if not stats["healthy"]:
            print(f"Dead agent detected: {name}")
            # Find a healthy agent in the same team
            dead_agent = coordinator.fleet[name]
            team_agents = coordinator.get_healthy_team(dead_agent.team)
            
            if team_agents:
                print(f"Redistributing work to: {[a.name for a in team_agents]}")
            else:
                print(f"WARNING: No healthy agents in team {dead_agent.team}")
        
        elif stats["requests"] > 50:  # Overloaded
            print(f"Overloaded agent: {name} ({stats['requests']} requests)")
            # Could spin up additional instances here
```

---

*Prev: [[02_MIXTURE_OF_AGENTS]] | Next: [[../PHASE_4_MEMORY/01_MEMORY_SYSTEMS_DEEP]]*
