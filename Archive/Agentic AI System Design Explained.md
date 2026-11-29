## Core Thesis

An agentic system is a production software system where a model dynamically decomposes goals, decides which step to take next, calls external tools, inspects tool results, retrieves context, maintains state, makes decisions across multiple steps, triggers real-world actions via APIs, and continues the workflow until it reaches a stopping condition.

### Objective:
Design an AI System that is:
- reliable
- cost aware 
- fast enough for user experience
- context aware
- observable 
- safe to connect to real tools


---
## 1. Single-Agent vs. Multi-Agent Architectures

| Feature                 | Single-Agent System                                                                                                                     | Multi-Agent System                                                                                                    |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Control Loop**        | Centralized in one primary agent that owns the entire workflow                                                                          | Decentralized or orchestrated across multiple specialized agents                                                      |
| **Responsibility**      | One agent handles classification, document retrieval, multiple tool calls, memory updates, multiple reasoning steps, and final response | Split by separation of responsibilities (e.g., Planner, Knowledge Retriever, Coder, Output Reviewer, Executor)        |
| **Design Requirements** | Single agent loop with clear stopping conditions                                                                                        | Defined roles, explicit input/output contracts, agent-to-agent routing logic, and conflict resolution rules           |
| **Best Used For**       | Linear, single-domain workflows                                                                                                         | Tasks with clear specialization, parallel work, review loops, or long-running workflows                               |
| **Trade-offs**          | Simpler to debug, lower latency, unified state                                                                                          | Higher coordination overhead, more failure modes, more states to track, more logs to inspect, higher cost and latency |
|                         |                                                                                                                                         |                                                                                                                       |

### Examples

- **Single-Agent Example:** A customer support agent classifies a request, retrieves account context, calls a billing API, asks the user for confirmation, and generates a final response within one centralized loop.
- **Multi-Agent Example:** A software development workflow where one agent handles planning, a second retrieves relevant knowledge, a third writes the code, a fourth reviews the output, and a fifth handles execution.

### Complexity Warning

Do not use multi-agent architectures by default. Use multi-agent systems only when clear specialization, review loops, or parallel execution genuinely require them.

---

## 2. Core Building Blocks of Agentic AI Systems

1. Model Layer
2. Tool Layer
3. Memory and State
4. Orchestration Layer
5. Evaluation
6. Approval and Policy Controls (Human-in-the-Loop)

---

### Building Block 1: Model Layer and Model Routing

### Avoid Single-Model Bottlenecks
- Intent classification
- Routing
- Query rewriting
- Field and schema extraction
- Simple summarization

### Model Routing Pattern

- **Cheap / Fast Models:**
    
	- Intent classification
	    
	- Routing
	    
	- Query rewriting
	    
	- Field extraction and schema filling
	    
	- Simple summarization
    
- **Strong Reasoning Models:**
    
	 
    

### Appointment Booking Agent Example

- **Small / Cheap Model:** Detects whether the user wants to book, reschedule, cancel, or ask a question; extracts structured fields like date, time, doctor name, and appointment type into a JSON schema.
- **Strong Reasoning Model:** Resolves ambiguous constraints such as _"I am going to be traveling next week, I want to avoid mornings, and make sure this happens after my lab results come in."_

### Structured Outputs
Should be predictable.
- JSON Schema
- Pydantic models
- Function calling / Tool calling
- Native structured output mechanisms supported by the model provider

### Key Design Questions

1. Which model handles this specific step?
2. What is the explicit output contract it returns?
3. What happens if the model fails or returns invalid output?

---

### Building Block 2: Tool Design and Integration

- **Examples:** Database lookups, CRM APIs, Calendar APIs, Payment APIs, code interpreters, internal search services, ticketing systems, Slack actions, Google APIs, or any backend function the agent is allowed to call.

### Strict API Contracts

- Name
- Description
- Input schema
- Output schema
- Permission boundaries
- Timeout behavior
- Retry behavior
- Machine-readable error formats

### Prevent Unbounded Inputs

- **Bad (Open-ended natural language):**

update_user(request_string: "Update this user based on the request")

- **Good (Strict tool contract):**

update_user(
    user_id,
    field_to_update,
    new_value,
    reason,
    source,
    request_id,
    confirmation_reqd
)

### Machine-Readable Tool Outputs

- **On failure:** Return a structured error payload.
- **On success:** Return a structured result payload.

### Read / Write Risk Separation

1. **Read-only tools:** Check calendar availability, fetch available appointment slots, retrieve account information.
2. **Low-risk write tools:** Draft an email, create a draft document.
3. **High-risk write tools:** Cancel an appointment, process a refund, delete database records.

High-risk actions should only be exposed with deterministic validation and, where appropriate, human approval.

### Standardization

Consider emerging protocols such as **MCP (Model Context Protocol)** for exposing tools, resources, and context to agents in a standardized manner. Even without MCP, the core design principle remains identical: tools need contracts, permissions, boundaries, and logs.

---

### Building Block 3: Memory and State Architecture

### State vs. Memory

- **State (Active Workflow Execution Context):**
    
- Current workflow step
    
- Collected parameters
    
- Which tools have been called
    
- Tool outputs
    
- User confirmation/approval status
    
- Workflow pass/fail status
    
- **Memory (Broader Cross-Session Information):**
    
- Conversation history
    
- User preferences
    
- Past actions and interactions
    
- Retrieved knowledge and document context
    
- Summaries and long-form information useful later
    

### Short-Term Context vs. Long-Term Memory

- **Short-Term Context:** What you pass into the prompt for the immediate turn.
- **Long-Term Memory:** Information stored externally and retrieved selectively only when relevant.

### Storage Strategy by Access Pattern

|Data Type|Suitable Storage|
|---|---|
|**Workflow and session state**|Redis, DynamoDB, PostgreSQL, MongoDB, or other low-latency stores|
|**Application data**|Relational or document application databases|
|**Knowledge and vector memory**|RAG with Pinecone, pgvector, Weaviate, Elasticsearch, OpenSearch, or managed knowledge bases|
|**Long-term archive**|Low-cost object storage (e.g., AWS S3, GCS)|

### Context Window Management

- Context bloat
    
- Higher costs
    
- Degraded reasoning
    
- **Example (Doctor's Appointment Rescheduling):** Store the current appointment ID, proposed new time, confirmation status, and workflow step as structured state. Do not casually pass the user's full medical history to the LLM if the model only needs the appointment ID and a list of available time slots.
    

### Core Data Architecture Questions

1. What to store
2. Where to store it
3. How long to keep it
4. How to retrieve it
5. What is safe to send to the model vs. what must be withheld

---

### Building Block 4: Orchestration

### Typical Execution Flow

```
User Message
  ↓
Intent Classification
  ↓
Context Retrieval
  ↓
Scope Check (In-Scope vs. Out-of-Scope)
  ↓
Tool Selection
  ↓
Tool Input Validation
  ↓
Tool Execution
  ↓
Result Inspection
  ↓
User Confirmation (if required)
  ↓
Final Response Generation
  ↓
Async Trace Logging & Evaluation
```

### Implementation Options

- Plain application code
- Graph-based frameworks (e.g., LangGraph)
- Workflow engines (e.g., Temporal)
- LlamaIndex Workflows / LangChain
- Custom state machines, queues, or a combination of these

### Deterministic vs. Autonomous Execution

Do not confuse autonomy with a lack of structure. Not every workflow requires autonomous planning and reflection loops:

- **If the sequence of steps is mostly known:** Design it as a deterministic pipeline, explicit workflow, or state machine.
- **Use dynamic agentic reasoning:** Only when the decision path cannot be predefined and genuinely requires dynamic decision-making.

### Benefits of Graph-Based Orchestration

- **Branching:** e.g., If a tool returns "no available appointments," branch into a path that suggests alternative dates/times; if a user requests a cancellation, branch into a confirmation path.
- **Retries:** e.g., If schema extraction fails, retry with a different prompt or a fallback model.
- **Loops**
- **Approval gates**
- **Fallback paths**
- **Persistent execution state**

### Multi-Agent Orchestration Requirements

1. Which agent owns the next step
2. What specific information gets passed between agents
3. What output format is expected
4. How conflicts between agents are resolved

---

### Building Block 5: Evaluation

- Returning a valid JSON payload that is semantically wrong
- Calling the right tool with invalid or wrong arguments
- Retrieving irrelevant or stale context
- Failing to ask for user confirmation before an action
- Refusing a valid request or complying with an unsafe request
- Producing a polished but factually or policy-wise incorrect final answer

### Trace-Level Evaluation

```
Intent Classification
  ↓
Retrieval Quality
  ↓
Tool Selection
  ↓
Tool Argument Validation
  ↓
Policy Compliance
  ↓
Confirmation Behavior
  ↓
Final Answer Quality
  ↓
Task Success
```

- **Example (Refund Policy Failure):** A customer support agent generates a polite, well-written response, but the trace reveals the retrieval step pulled an outdated refund policy document or the model misclassified the user's subscription tier.

### Evaluation Test Suite & Regression Testing

- Happy paths
- Ambiguous requests
- Out-of-scope requests
- Tool failures
- Malicious inputs (e.g., prompt injections)
- Partial information
- Policy edge cases
- Escalation cases

### Evaluation Pipeline

1. **Deterministic Checks:** Schema validation, rule validation, type validation.
2. **Model-as-a-Judge:** Offline, asynchronous LLM-based grading on a sampled percentage of production conversations (useful, though not infallible).
3. **Human Review:** Routing high-signal user feedback or flagged traces directly into an evaluation queue for manual review.

### Core Production Metrics

- Intent accuracy
- Tool call success rate
- Invalid schema rate
- Retrieval hit rate
- Refusal accuracy
- Escalation rate
- Task completion rate
- User flag rate
- Cost per successful task

---

### Building Block 6: Approval and Policy Controls (Human-in-the-Loop)

- **High-Impact Action Examples:** Sending an email, deleting data, issuing a refund, canceling an appointment, changing billing details, updating a CRM record, executing code, placing an order, or making a financial transaction.

### Safe Execution Pattern

```
Model Suggests Action
  ↓
Deterministic Code Validates Policy & Permissions
  ↓
User Explicitly Approves
  ↓
Tool Executes
```

### Deterministic Business Rules

- **Ownership checks:** Verify the logged-in user actually owns the target resource.
- **Permission and authorization checks:** Verify the user/agent has rights to perform the action.
- **Policy limits and constraints:** Verify the action complies with business rules and transaction limits.
- **Required field checks:** Verify all mandatory parameters are present.
- **Explicit confirmation checks:** Verify the user confirmed the exact action.
- **Example (Appointment Cancellation):** When a user says _"Cancel my appointment,"_ the model classifies the intent and proposes the target appointment ID. Deterministic code then verifies that the logged-in user owns that appointment, that it is eligible for cancellation under policy, and that the user explicitly confirmed the cancellation before calling the cancellation API.
- **Multi-Agent Trust Boundary:** If a Planner agent generates an execution plan and an Executor agent runs it, the execution layer must not blindly trust the planning layer. Every tool execution still requires deterministic validation and authorization.

---

## 3. Production Engineering Principles

### 3.1 Reliability and Fault Tolerance

### Prompt Decomposition

- **Benefits:** Easier testing, easier debugging, cleaner trace-level evaluation, and lower per-step complexity.

### Structured Contracts & Deterministic Validation

- Never rely on free-form text if a downstream step depends on the output. Validate schemas strictly, retry on invalid outputs, and route to a fallback path if retries fail.
- Separate deterministic validation from model reasoning:
- If the model extracts a date $\rightarrow$ deterministic code validates the date format and calendar validity.
- If the model selects a user ID $\rightarrow$ deterministic code verifies permissions.
- If the model proposes a tool call $\rightarrow$ deterministic code validates the arguments.

### Treat Model Calls as Unreliable Upstream Dependencies

Wrap every model call with fault-tolerance controls for:

- Timeouts
- Rate limits
- Malformed outputs
- Provider errors
- Degraded output quality
- Retries and fallback models/paths

---

### 3.2 Cost and Latency Optimization

### Model Routing

Use small, fast models for routine classification and extraction tasks; reserve large reasoning models strictly for steps requiring ambiguity resolution, complex logic, or synthesis.

### Aggressive Token Controls

Output tokens are both a cost lever and a latency lever:

- Set strict maximum token limits.
- If the user only needs a two-sentence answer, instruct the model not to generate a lengthy explanation.
- If a downstream step only consumes JSON, forbid prose entirely.

### Caching, Batching, and Asynchronous Execution

- **Cache frequently accessed, stable data:** Retrieval results, repeated policy lookups, tool metadata, and stable context.
- **Batch and run asynchronously:** Offload non-blocking tasks like offline evaluations and background conversation summarization.

### Streaming and Progress States

- Always use streaming responses for user-facing outputs that take time to generate.
- When workflows involve long-running tool calls, surface intermediate progress states to the UI rather than leaving the user staring at a blank screen.

### Early Scope Filtering

Out-of-scope requests burn tokens and unnecessary tool calls. Use cheap rules, regex filters, or lightweight intent gates to reject out-of-scope queries before invoking expensive reasoning models.

### Cost Observability

Track granular cost telemetry:

- Tokens in / Tokens out
- Cost per step
- Cost per conversation
- Cost per successful task

---

### 3.3 Context and RAG Design

### Retrieval Quality Over Storage

- Document chunking strategies
- Metadata filtering
- Hybrid search (combining keyword and vector search)
- Re-ranking
- Freshness controls (preventing stale data)
- Source attribution (when users need verifiable trust)

### Managing Long Conversations

- Use rolling summarization and checkpoints.
- Store summaries separately from raw conversation logs.
- Explicitly govern what the summary is allowed to influence in downstream steps.

### Security and Instruction Isolation

- **Retrieved documents:** Must never be allowed to override system instructions.
- **Tool outputs and external API responses:** Must be treated strictly as data, not executable instructions.
- **User-provided content:** Must be isolated from developer and system prompts.

---

### 3.4 Observability, Security, and Privacy

### Comprehensive Telemetry

- Trace ID, Workflow ID, and Conversation ID
- Step name
- Model name and model version
- Prompt version
- Tool name and tool arguments (with sensitive values masked)
- Latency per step and Time to First Token (TTFT)
- Input token count and output token count
- Cost per run and per step
- Retry counts, fallback triggers, and error logs
- User feedback and evaluation scores

### Security Controls

- **Threat Vectors:** User messages (direct prompt injection), retrieved documents (indirect prompt injection), tool outputs (poisoned data), and model outputs (unsafe generated SQL, HTML, or shell commands).
- **Defenses:**
- Isolate untrusted content from system instructions.
- Never execute raw model output directly.
- Never run raw SQL or shell commands generated by an LLM without strict validation and sanitization.
- Apply least-privilege permissions to all tools.
- Gate risky actions behind deterministic validation and human approval.

### Privacy and PII

- **Data Minimization:** Send only the minimum payload required for the current step (e.g., send only an appointment ID and slot availability rather than a full patient medical report; send a summarized ticket rather than a customer's entire historical record).
- **PII Masking:** Mask sensitive PII before sending context to LLM providers and before writing logs.
- **Retention Policies:** Set explicit data retention rules for logs, execution traces, and conversation archives, keeping sensitive fields out of prompts unless strictly necessary for the task.

---

## 4. Overall Architecture

```
                User Request
                     │
                     ▼
            ┌─────────────────┐
            │  Orchestration  │
            │     Layer       │
            └────────┬────────┘
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
   Models          Tools       Memory/State
      │              │              │
      └──────────────┼──────────────┘
                     │
                     ▼
             Policy Validation
                     │
                     ▼
             Human Approval
                     │
                     ▼
              Tool Execution
                     │
                     ▼
                Evaluation
                     │
                     ▼
               Observability
```

---

## 5. Final Takeaway

- Backend engineering
- Data architecture
- Distributed systems
- Security engineering
- Reliability engineering
- Observability
- Evaluation
- Product design with an LLM in the loop