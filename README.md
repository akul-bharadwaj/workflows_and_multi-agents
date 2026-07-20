# Workflows and Multi-Agent Systems

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![OpenAI API](https://img.shields.io/badge/OpenAI-API-412991)](https://developers.openai.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Stateful_Workflows-1C3C3C)](https://www.langchain.com/langgraph)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent_Orchestration-FF5A50)](https://www.crewai.com/)
[![AutoGen](https://img.shields.io/badge/AutoGen-AgentChat-5C2D91)](https://microsoft.github.io/autogen/stable/)

A collection of **six hands-on Google Colab notebooks** covering deterministic workflows, DAG execution, stateful conversational systems, manager–worker coordination, event-driven incident response, and framework-based multi-agent orchestration.

The repository explores a central engineering question:

> How should control flow, state, retries, human intervention, communication, and termination be designed when building workflow and multi-agent systems?

---

## What this repository covers

- Deterministic workflow engines
- Sequential execution and conditional branching
- Directed Acyclic Graphs and parallel tasks
- Shared workflow and incident state
- Session memory and checkpoint restoration
- Retry, fallback, timeout, and termination policies
- Human-in-the-loop approval and escalation
- Manager–worker multi-agent coordination
- Structured and timestamped message passing
- Debate-based verification
- Event-driven agent triggers
- Failure isolation and selective recovery
- LangGraph, CrewAI, and AutoGen comparison
- Safe-versus-unsafe failure demonstrations
- Observability, auditability, and production trade-offs

---

## Case studies

| # | Notebook | Architecture | What it demonstrates | OpenAI key | Run |
|---:|---|---|---|:---:|---|
| 1 | [Customer Support Workflow Orchestrator](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_1_Customer_Support_Orchestrator.ipynb) | Deterministic workflow | Custom workflow engine, conditional routing, shared state, retries, fallbacks, human review, logging, and failure safeguards | No | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_1_Customer_Support_Orchestrator.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| 2 | [DAG-Based Data Processing](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_2_DAG_Based_Data_Processing.ipynb) | DAG orchestration | Dependency tracking, topological execution, parallel fraud and spending analysis, blocked descendants, and selective node recovery | No | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_2_DAG_Based_Data_Processing.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| 3 | [Stateful Conversational Banking Agent](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_3_Stateful_Conversational_Banking_Agent.ipynb) | Stateful workflow | Session memory, stateful-versus-stateless behaviour, checkpointing, interrupted-call recovery, memory pruning, and session expiry | No | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_3_Stateful_Conversational_Banking_Agent.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| 4 | [Multi-Agent Research Assistant](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_4_Multi_Agent_Research_Assistant.ipynb) | Manager–worker multi-agent | Research, verification, writing, review, debate agents, structured outputs, timestamped messages, and coordination safeguards | Yes | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_4_Multi_Agent_Research_Assistant.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| 5 | [Multi-Agent Incident Response System](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_5_Multi_Agent_Incident_Response_System.ipynb) | Event-driven multi-agent | Event bus, monitoring, root-cause, recovery, human escalation, shared incident timeline, termination policies, and robustness metrics | Yes | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_5_Multi_Agent_Incident_Response_System.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| 6 | [Multi-Agent Content Pipeline — LangGraph, CrewAI and AutoGen](https://github.com/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_6_Multi_Agent_Content_Pipeline_All_Frameworks.ipynb) | Framework comparison | The same research–SEO–writing–fact-checking–publishing pipeline implemented using all three frameworks | Yes | <a href="https://colab.research.google.com/github/akul-bharadwaj/workflows_and_multi-agents/blob/main/Workflow_Case_Study_6_Multi_Agent_Content_Pipeline_All_Frameworks.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |

---

## Learning progression

```text
Deterministic workflow engine
             ↓
Dependency-aware DAG
             ↓
Stateful conversational workflow
             ↓
Manager–worker multi-agent system
             ↓
Event-driven multi-agent system
             ↓
Framework comparison:
LangGraph vs CrewAI vs AutoGen
```

### 1. Deterministic orchestration

The first notebook makes every workflow step and route explicit. It demonstrates why retries, fallbacks, validation, and human checkpoints should usually remain deterministic.

### 2. Dependency-aware parallelism

The DAG notebook introduces parent/child dependencies and topological execution. Independent tasks run concurrently, while downstream tasks wait for their prerequisites.

### 3. Persistent conversational state

The banking notebook separates long-term profile information, active intent, recent messages, temporary workflow progress, compressed context, and checkpoint state.

### 4. Specialised multi-agent coordination

The research assistant uses specialised roles, structured outputs, a manager, timestamped communication, debate, independent verification, and safeguards against coordination failures.

### 5. Event-driven incident management

The incident-response system reacts to operational events, coordinates agents through an event bus, tracks a shared timeline, and enforces escalation and termination policies.

### 6. Framework-based orchestration

The final notebook implements one content pipeline using:

- **LangGraph** for explicit graphs, state, routing, retries, and human approval
- **CrewAI** for role-based tasks and hierarchical manager coordination
- **AutoGen** for conversational group-chat collaboration and consensus

---

## Repository structure

```text
workflows_and_multi-agents/
├── Workflow_Case_Study_1_Customer_Support_Orchestrator.ipynb
├── Workflow_Case_Study_2_DAG_Based_Data_Processing.ipynb
├── Workflow_Case_Study_3_Stateful_Conversational_Banking_Agent.ipynb
├── Workflow_Case_Study_4_Multi_Agent_Research_Assistant.ipynb
├── Workflow_Case_Study_5_Multi_Agent_Incident_Response_System.ipynb
├── Workflow_Case_Study_6_Multi_Agent_Content_Pipeline_All_Frameworks.ipynb
└── README.md
```

---

## Getting started

### Recommended: Google Colab

Use the **Open in Colab** badge beside a notebook.

1. Open the notebook.
2. Run its dependency-installation cell.
3. Restart the runtime only when Colab explicitly requests it.
4. Enter an OpenAI API key when prompted for notebooks 4–6.
5. Run the remaining cells in order.

Use a **fresh Colab runtime for each notebook**. Framework dependencies change independently, and mixing LangGraph, CrewAI, AutoGen, and related package versions in one runtime can create conflicts.

### Local setup

```bash
git clone https://github.com/akul-bharadwaj/workflows_and_multi-agents.git
cd workflows_and_multi-agents

python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows
# .venv\Scripts\activate

pip install jupyterlab
jupyter lab
```

Install the packages listed inside the selected notebook before running it.

---

## OpenAI API-key setup

The AI-enabled notebooks request the key securely through `getpass`:

```python
import os
from getpass import getpass

if not os.getenv("OPENAI_API_KEY"):
    os.environ["OPENAI_API_KEY"] = getpass(
        "Enter your OpenAI API key: "
    )
```

Never hard-code or commit API keys, tokens, passwords, or secrets.

---

## Framework-specific Colab notes

### CrewAI

Colab and Jupyter already run an event loop. Use the asynchronous crew entry point:

```python
crew_result = await media_crew.kickoff_async()
```

Do not use `media_crew.kickoff()` inside a running notebook event loop.

When using Pydantic structured outputs, use constraints that are useful without being unnecessarily brittle. Generated text may need a separate editorial trimming step after validation.

### AutoGen

When `AssistantAgent` instances do not use tools, initialise the model client without `parallel_tool_calls`:

```python
model_client = OpenAIChatCompletionClient(
    model=MODEL,
)
```

Passing `parallel_tool_calls` without supplying tools can cause an OpenAI request-validation error.

### LangGraph

LangGraph human approval uses interruption and resumption. Preserve the same `thread_id` when resuming:

```python
config = {
    "configurable": {
        "thread_id": "content-pipeline-1"
    }
}
```

The checkpointer uses that thread ID to restore graph state.

---

## Core design principles

### Explicit state

Important workflow state is represented as typed dictionaries, Pydantic models, dataclasses, or shared incident records rather than being left only inside model conversation history.

### Deterministic control for consequential actions

Retries, routing, escalation thresholds, approval gates, maximum rounds, and termination conditions are implemented in code.

### Structured agent boundaries

Agents receive different objectives and return validated outputs. Research, verification, writing, review, recovery, and publication are kept separate.

### Bounded autonomy

The notebooks use safeguards such as:

- maximum retries;
- maximum workflow transitions;
- maximum revision rounds;
- maximum conversation rounds;
- timeout thresholds;
- duplicate-action prevention;
- blocked-node propagation;
- manual override.

### Inspectability

The implementations expose:

- node status;
- execution order;
- state changes;
- retry attempts;
- message logs;
- incident timelines;
- error metadata;
- termination reasons;
- latency and coordination metrics.

---

## Architecture comparison

| Architecture | Best suited for | Main strength | Main trade-off |
|---|---|---|---|
| Linear workflow | Small fixed processes | Simplicity | No parallelism |
| DAG | Dependency-aware processing | Parallelism and selective recovery | More orchestration logic |
| Stateful workflow | Multi-turn tasks | Context preservation and resumability | Memory lifecycle complexity |
| Manager–worker | Specialised knowledge work | Role separation and aggregation | Coordination overhead |
| Event-driven multi-agent | Operations and monitoring | Reactive triggers and decoupled agents | Event storms and duplicate actions |
| LangGraph | Deterministic, long-running systems | Explicit state and routing | More developer control code |
| CrewAI | Rapid role-based collaboration | High-level organisational abstraction | Hidden manager and delegation behaviour |
| AutoGen | Conversational multi-agent systems | Natural group interaction | Convergence and transcript growth |

---

## Framework selection guidance

### Deterministic workflows

**LangGraph** is the strongest fit when routes, retries, state transitions, and approval gates must be explicit.

### Conversational agents

**AutoGen AgentChat** is well suited to systems where collaboration and consensus emerge through agent conversations.

### Rapid role-based collaboration

**CrewAI** is effective when the problem naturally maps to agents, goals, roles, and dependent tasks.

### Long-running systems

**LangGraph** is generally the strongest of the three because checkpointing, interruption, resumption, and recovery routes are central to its execution model.

### Highly regulated systems

Prefer the architecture with the most explicit state, deterministic control, audit logging, human approval, and bounded execution. In this repository's comparison, that is **LangGraph**.

---

## Safety and domain disclaimers

These notebooks are educational software demonstrations using fictional or synthetic data.

- Banking outputs are not real banking decisions or financial advice.
- Research outputs are not substitutes for independent professional research.
- Incident-recovery actions are simulated and do not modify real infrastructure.
- Publishing actions create mock publication records and do not call a live CMS.
- AI-generated root-cause hypotheses and factual claims require verification.
- Production systems require authentication, authorisation, privacy controls, durable storage, audit logs, monitoring, human oversight, and domain-specific testing.

---

## Production gaps intentionally left open

The notebooks prioritise learning and inspectability. Real deployments would additionally require:

- durable databases and checkpoint stores;
- distributed task queues;
- idempotency keys;
- secrets management;
- role-based access control;
- model and prompt versioning;
- tracing and alerting;
- retry backoff and circuit breakers;
- evaluation datasets;
- cost and token budgets;
- data-retention policies;
- security and compliance review;
- human approval for consequential actions.
