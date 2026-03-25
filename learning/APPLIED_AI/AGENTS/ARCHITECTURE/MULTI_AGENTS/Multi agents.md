what is that ?
for tackle complex workflows multiple agents could be combined in different ways this kind of system called as multi agent system.

why ??
1. context management : provide specialized knowledge without overwhelm the context window provide specific information for specific agent 
2. Distributed development : Multiple components can be developed by different teams 
3. Parallelization : Spawn specialized workers for the subtasks and execute them concurrently.
so the multi agent systems are usefull when we have lot of tools make the poor decision .

patterns
--------
1. Subagents :: A main agent orchestrate the subagents as tools , All routing passes through the main agent , which decide when and how to invoke each sub agent 
2. Handoffs :: Behavior changes dynamically based on state Tool calls update a state,Tool calls update a state variable that triggers routing or configuration changes , switching agents or adjusting the current agents  tool prompts .
3. Skills :: Specialized prompts and knowledge loaded on demand a single agent stays in control while loading context  from skills as needed
4. Router :: A routing step classify input and direct it to one or more specialized agent and synthesize the results 
5. custom workflows :: Build bespoke execution flows with lang graph mixing deterministic logic and agentic behavior . embed other patterns as nodes in your workflows


