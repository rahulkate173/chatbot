# Chatbot

An experimental chatbot built with Streamlit, LangGraph, a Mistral chat model, persistent conversation checkpoints, and optional tools exposed through MCP.

> **Project status:** Prototype. Configure credentials and local MCP servers for your environment before running. Never commit API keys or personal access tokens.

## Architecture

<img width="1497" height="742" alt="image" src="https://github.com/user-attachments/assets/f388a8c5-b6d9-45b3-9fac-5a2aaa5416e5" />

The diagram is organized into four parts, following one agent run from user input through context, tools, memory, and verification.

### 1. Agent session layer

The session layer manages each chat turn and its conversation identity. The Streamlit UI keeps a `thread_id` for each conversation and passes the user's message to the LangGraph chatbot. LangGraph invokes the model with the accumulated messages, streams the response, and saves checkpointed state so a conversation can be resumed.

**Key responsibilities**

- Capture the user prompt and associate it with the active conversation.
- Build the message context supplied to the model.
- Stream the assistant response and surface tool activity in the UI.
- Persist and restore conversation state by thread ID.

**Current implementation:** `app.py` provides the Streamlit session UI; `main.py` defines the graph and SQLite checkpointing.

### 2. Memory layer and agent connection

Memory provides information beyond the immediate prompt and conversation history. The diagram distinguishes procedural memory (how to act), semantic memory (facts and user profile), and episodic memory (past interactions). Retrieved memory can enrich the context sent to the agent; useful outcomes can be summarized and stored for later runs.

**Proposed flow**

1. Retrieve relevant memory for the active session.
2. Add selected memory to the agent context, keeping it distinct from the current user prompt.
3. After the run, extract durable facts or useful episodes and update the appropriate store.
4. Provide a way to review, correct, or remove stored information.

**Current status:** The code persists LangGraph conversation checkpoints in SQLite. Separate semantic, episodic, and procedural memory stores and retrieval policies are a planned extension, not yet implemented.

### 3. Tool-call and MCP layer

The model may request a tool call when a task needs external information or an action. LangGraph routes tool calls to a tool node, runs the selected tool, and returns its result to the model, which can then produce the final response. MCP provides a standard way to connect the agent to tool servers.

**Key responsibilities**

- Expose tools with clear names, descriptions, and input schemas.
- Validate arguments and handle tool errors, timeouts, and unavailable services.
- Return tool results to the agent as part of the current run.
- Keep credentials in environment variables and grant MCP servers only the access they need.

**Current implementation:** `main.py` loads configured MCP tools and uses LangGraph's tool routing; `backend_tools.py` contains example search, calculator, and stock-price tools. Update local server paths and credentials for your environment before running.

### 4. LLMOps verification layer

LLMOps closes the loop by evaluating runs, diagnosing failures, and gating releases. The diagram's flow is: collect a run trace, evaluate response quality and operational health, diagnose failed checks, and release a prompt/model/tool change only after it passes the gate.

**Proposed verification workflow**

- Record traces and useful signals such as latency, errors, token use, and tool outcomes.
- Evaluate correctness, tool selection, and policy/guardrail behavior using test cases and, where appropriate, an LLM judge.
- Diagnose failures and feed improvements back into prompts, model configuration, or tool code.
- Require evaluation checks to pass before releasing changes.

**Current status:** `.env.example` includes LangSmith tracing configuration. A complete evaluation suite, release gate, and automated verification workflow are planned work.

## Run locally

1. Install the project dependencies from `requirements.txt`.
2. Copy `.env.example` to `.env` and add the credentials required for the services you enable.
3. Review the MCP server configuration in `main.py` and replace machine-specific paths or endpoints with your local configuration.
4. Start the Streamlit app:

   ```bash
   streamlit run app.py
   ```

Do not commit `.env` or paste tokens into source files. Rotate any credentials that have accidentally been exposed.

## Configuration

The exact environment variables depend on which integrations are enabled. See `.env.example` and the relevant tool/MCP server configuration. Keep secrets in local environment configuration or a secrets manager, not in code.

## Roadmap

- [ ] Document and harden agent session lifecycle and state handling.
- [ ] Add dedicated semantic, episodic, and procedural memory with retrieval and update policies.
- [ ] Harden tool and MCP configuration, validation, and failure handling.
- [ ] Add repeatable LLM evaluations, trace-based diagnostics, and a release gate.

## Contributing

Issues and pull requests are welcome. Keep documentation aligned with the implementation and avoid committing credentials or private user data.

## Folder architecture 
[grok-chat](https://x.com/i/grok/share/c2hhcmQtMw_31ad8aeb-9b23-4096-bf80-2d3bbae9bcab)
