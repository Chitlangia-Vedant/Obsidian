An **agent** runs a model in a loop: plan, call a tool, observe the result, and repeat until the task is complete.

Agents build on familiar system design patterns. An asynchronous worker ([Async Jobs and Workers](<../04. Async Jobs and Workers/Async Jobs and Workers.md>)) can own the loop and its state, while a real-time channel ([Real-Time and Collaborative Systems](<../08. Real-Time and Collaborative Systems/Real-Time and Collaborative Systems.md>)) streams progress to the user.

The new part is an LLM making control-flow decisions: which step comes next, which function to call, and when to stop. We need to bound those decisions with context management, tool permissions, guardrails, evaluation, and cost controls.

```mermaid
flowchart LR
    A["User task"] --> B["LLM"]
    B -->|tool call| C["Tools"]
    C -->|observation| B
    B -->|done or budget hit| D["Answer"]
```
# The core idea
A plain LLM call is a function: prompt in, text out. An agent turns that into a control loop. The runtime sends the model the task plus the conversation so far plus tool definitions; the model responds with either an answer or a tool call; the runtime executes the tool, appends the observation, and calls the model again. The loop ends when the model produces a final answer, or when the runtime stops it.

Most agentic systems have four components:

- **Harness / orchestrator.** The program that owns the loop, decides when to call the model, executes the tool the model asked for, and decides when to stop.
- **Tools.** Search, retrieval, database queries, code execution, and external APIs, each with a schema the model sees and a set of permissions the model doesn't get to change.
- **State.** Conversation history, intermediate results, and checkpoints, held by the orchestrator rather than inferred from the transcript.
- **Model gateway.** The layer that routes calls to model providers, with retries, fallbacks between models, and usage accounting per task and per tenant.

Two properties distinguish this pattern. The model decides the step count at runtime, so cost and latency remain unbounded until the runtime sets limits. The model is also nondeterministic, so the same input may produce different tool calls across runs. Testing and debugging must account for that variation.

# Deep dive: control flow
