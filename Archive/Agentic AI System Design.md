
Agentic AI System can:
- Decompose the goal
- Decide what step to take next
- Call external tools
- Inspect the tool result
- Update its state
- Continue the workflow until the goal is achieved(Stopping condition).

## Types of AI Agent Systems
- ### Single Agent System
	- One primary agent owns the workflow
	- May still call multiple tools, retrieve docs, update memory, perform multiple reasoning steps
	- Control loop is centralized
	- e.g- classify a request, retrieve account context, calling billing API, generate 
- ### Multi-Agent System
	- workflow split across multiple specialized agents, etc. planning, retrieve knowledge, code, review output, handle execution, etc.
	- **Separation of responsibilities**, define multiple agents with defined roles, input/output contracts, and routing logic b/w agents.
	- Useful in cases with clear specialization, parallel work, review loops, or long running workflows
	- Adds complexity more coordination overhead, failure modes, states to track, logs to inspect, places where cost and latency increases.

## Model Layers
Use cheaper and faster model for low complexity steps
Use stronger reasoning models where  
Predictable structured output