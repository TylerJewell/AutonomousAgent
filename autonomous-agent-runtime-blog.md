# The Autonomous Operating Environment

Software is starting to operate itself.

Not in flashes - full systems that wake themselves up when needed, work through tasks, call tools, coordinate with peers, recover from failure, and keep going until the job is done. Software is starting to take responsibility for how it will achieve its goals. That kind of software is moving from demos into real businesses. It raises a question the current agent stack does not answer: where does it run.

Assembling an agent inside a framework is not the same as operating one inside a system a business depends on. Software that initiates its own work needs the properties that have always separated a service from a script - identity, durable state, recovery, scheduling, coordination, observability, governance, and human control.

We call that an autonomous operating environment: a single place where autonomous systems are designed, built, deployed, observed, and governed, alongside the services they already work with.

Today, Akka is introducing AutonomousAgent: a new SDK component for goal-directed, model-driven processes that run inside Akka's durable runtime - with the identity, state, recovery, coordination, and governance of any other component in the system.

That is the difference between a framework and an operating environment.

## A Converging Market

```text
Agent Frameworks                         Agent Harnesses
----------------                         ---------------
Build agent systems                      Operate agents in a workspace
Define coordination                      Provide tools and permissions
Model workflows and handoffs             Manage tasks, files, diffs, review
Structure memory and state               Isolate work in sessions or sandboxes

                 \                       /
                  \                     /
                   \                   /
                    Autonomous Operating Environment
                    --------------------------------
                    Agents with identity, state, tools,
                    scheduling, recovery, observability,
                    governance, and human control.
```

Agent frameworks provide the application model:

- Google ADK: agent hierarchies, workflow agents, shared session state, delegation
- CrewAI: agents, tasks, crews, flows, sequential and hierarchical processes
- LangGraph: graph execution, checkpoints, persistence, interrupts, human-in-the-loop
- Pydantic AI: typed agents, structured outputs, delegation, handoff, graph patterns
- Microsoft Semantic Kernel / Agent Framework: concurrent, sequential, handoff, group chat, Magentic-style coordination
- Other frameworks in this category: AutoGen, LlamaIndex, Agno, Mastra, LangChain, Spring AI

Agent harnesses provide the operating surface:

- OpenAI Codex: cloud tasks, parallel work, repository context, pull requests
- Claude Code: subagents, permissions, tool access, context separation, background work
- Cursor: background agents, editor integration, repository tasks
- Zed: agent threads, external agents, MCP tools, editor-based review
- GitHub Copilot Workspace and related coding agents: issue-to-change workflows, repository-bound execution
- Other harnesses in this category: Windsurf, Cline, Aider, Devin, Replit Agent, Sourcegraph Amp

The convergence point is an autonomous operating environment:

- Agents can act without a user prompt.
- Agents have scoped tools, identity, state, and permissions.
- Work can be scheduled, resumed, retried, and reviewed.
- The system records what happened and why.
- Humans can inspect, approve, interrupt, and govern execution.
- The agent system runs as a service, not only as a local session or script.

## Operability, Not Orchestration

"Orchestration" has become a catch-all. Calling one agent after another, routing a request to a specialist, fanning out and summarizing — all of it gets the same label. Those patterns are useful. They are not what makes a system operable.

An operable system has identity and role boundaries, durable execution and state, event-driven activation, reliable handoff, retries and recovery, traceable decisions, human review where it matters, governance over models and actions, and a path to deployment. Without these, multi-agent systems fail in predictable ways: they lose context, repeat side effects, burn tokens in loops, and make progress that cannot be resumed.

Agent infrastructure is starting to look less like prompt engineering and more like application infrastructure. That is the right direction.

## The Autonomous Framework Gap

The current frameworks each solve part of the problem.

| Framework type | What they do well | Common gap |
| --- | --- | --- |
| **Agent composition frameworks**<br>`Google ADK, CrewAI, OpenAI Agents SDK, Pydantic AI` | Define agents, tools, roles, handoffs, structured outputs, and guardrails. | They help compose agents, but durable execution, business state, activation, and operations remain mostly outside the agent model. |
| **Graph and workflow frameworks**<br>`LangGraph, LlamaIndex Workflows, Mastra, Semantic Kernel / Agent Framework` | Model multi-step flows, branching, checkpoints, handoffs, and human-in-the-loop paths. | They improve orchestration, but developers still own side-effect safety, service runtime, deployment, and state consistency. |
| **Agent harness frameworks**<br>`LangChain Deep Agents, Claude Code subagents, Codex, Cursor, Zed` | Give agents workspaces, files, tools, tasks, review, permissions, and isolation. | They are strong for supervised workspace execution, but not general runtimes for deployed autonomous services. |
| **Multi-agent society and swarm frameworks**<br>`CAMEL, AutoGen, Strands Agents, MetaGPT, AgentScope` | Explore agent teams, role-based collaboration, swarms, debates, and simulated organizations. | They emphasize coordination patterns, but production reliability depends on an external runtime. |

The categories differ, but the gap is consistent: agent reasoning and application execution remain separate.

Frameworks help define agents, tools, handoffs, graphs, workflows, guardrails, and collaboration patterns. Harnesses add workspaces, files, terminals, permissions, review loops, and isolation. Both are useful. Neither, by itself, is the same as a runtime for autonomous services. They help specify how agents reason, but stop short of specifying how the system should operate.

The missing layer is responsible for waking the system up, preserving durable state, executing long-running work, handling side effects, recovering from failure, exposing operational state, enforcing control, and making distributed behavior explainable.

Without that layer, the agent can reason about work, but the surrounding application still has to make the work happen.

## Introducing Akka's AutonomousAgent

AutonomousAgent is a model-driven, durable process that works typed tasks to completion. It is not invoked once and returned. It is started — and from there it runs its own iteration loop, decides what to do next, calls tools, and persists progress until the task is finished. A few ideas hold it together.

**A description, instructions, and a set of accepted tasks.** Each agent declares what it is for with a component description, which other agents and planners can use to understand its capabilities. The model-facing behavior comes from instructions, which can be defined statically or supplied per instance. Accepted task types bound what kinds of work can be assigned to the agent. An agent stays narrow on purpose, so context stays scoped to one objective rather than being overloaded with competing ones.

**Tasks as first-class entities.** Work given to an AutonomousAgent is a typed task instance created from a task definition. The task definition has a stable description and result schema. The task instance carries per-run instructions and optional attachments. A task is created, runs to completion across many model iterations, and its result is persisted independently of the agent that produced it. External callers can start a task, query its state while it runs, and retrieve the typed result after the agent has moved on.

**A durable execution loop.** The agent runs as a process, not a request. It iterates against the model, invokes tools, and writes its progress as it goes. If the node, the model call, or an external API fails, the agent resumes from where it was. Iteration limits are part of the capability declaration, so the loop is bounded by design.

**Built-in coordination.** Akka supports coordination through durable workflows and autonomous-agent capabilities, not untracked glue code around the model. An AutonomousAgent can delegate a subtask to a specialist, hand a task off to a peer, lead a team sharing a task list, or moderate a turn-taking conversation between other agents. These patterns are exposed to the model as tools, so coordination is a decision the agent makes inside the runtime's component model.

**Notifications and observability.** The runtime emits a stream of events for the agent's lifecycle, task progression, delegation and handoff, team activity, conversations, and detected struggle. External systems subscribe to that stream to monitor, react, and intervene.

**Governed AI systems.** AutonomousAgent is part of Akka's broader AI systems approach. Guardrails, interaction logging, evaluations, and feedback loops are built into the runtime around the agent, not left as separate infrastructure. That matters more as coordination becomes more dynamic: tracing, evaluation, and interaction history turn distributed multi-agent execution into something humans can inspect, debug, and improve.

## Fundamental Concepts

| Concept | Meaning in AutonomousAgent |
| --- | --- |
| Description | Component metadata that states the agent's purpose and capabilities for discovery, planning, and coordination. |
| Instructions | Model-facing guidance that shapes how the agent works on an instance or task. |
| Accepted task | A task type the agent accepts, with the iteration limit allowed for that task. |
| Task instance | A concrete unit of work with its own identity, instructions, typed result, and persisted lifecycle. |
| Iteration loop | The agent's own execution loop against the model, persisted at each step and resumable after failure. |
| Coordination | Built-in patterns the model can invoke: delegate, hand off, lead a team, moderate a conversation. |

## Example: A Monitoring Agent

Consider an agent that monitors temperature readings, decides whether each one is normal, needs follow-up, or requires escalation, and produces a typed decision that outlives the agent's run.

The agent is defined by its component description, instructions, and the task types it accepts.

```java
@Component(
  id = "escalation-specialist",
  description = """
    Drafts on-call escalation notices for temperature readings flagged
    as critical, including a recommended runbook step.
  """
)
public class EscalationSpecialist extends AutonomousAgent {

  public record EscalationNotice(String summary, String recommendedAction) {}

  public static final TaskDefinition<EscalationNotice> DRAFT_NOTICE =
    Task.define("draft-notice")
      .description("Draft an on-call escalation notice for a flagged reading.")
      .resultConformsTo(EscalationNotice.class);

  @Override
  public AgentDefinition definition() {
    return define()
      .instructions("""
        Produce a concise escalation notice and a recommended first runbook
        step for the on-call engineer.
      """)
      .capability(TaskAcceptance.of(DRAFT_NOTICE).maxIterationsPerTask(4));
  }
}
```

```java
@Component(
  id = "temperature-monitor",
  description = """
    Monitors temperature readings and classifies each reading as normal,
    follow-up, or escalation. Delegates escalation notice drafting to the
    on-call specialist.
  """
)
public class TemperatureMonitoringAgent extends AutonomousAgent {

  public record MonitoringDecision(
      String readingId,
      Severity severity,
      String rationale,
      boolean requiresEscalation) {}

  public static final TaskDefinition<MonitoringDecision> REVIEW_READING =
    Task.define("review-reading")
      .description("Review a single temperature reading and decide what to do.")
      .resultConformsTo(MonitoringDecision.class);

  @Override
  public AgentDefinition definition() {
    return define()
      .instructions("""
        For each reading, classify it as normal, follow-up, or escalation,
        explain the rationale, and flag readings that require escalation.
        When a reading requires escalation, delegate drafting of the on-call
        notice to the escalation specialist before returning your decision.
      """)
      .capability(TaskAcceptance.of(REVIEW_READING).maxIterationsPerTask(8))
      .capability(Delegation.to(EscalationSpecialist.class));
  }
}
```

A caller starts a task on the agent and later retrieves the typed result.

```java
var task = TemperatureMonitoringAgent.REVIEW_READING
  .instructions("Review this temperature reading: " + reading);

var taskId = componentClient
  .forAutonomousAgent(TemperatureMonitoringAgent.class, UUID.randomUUID().toString())
  .runSingleTask(task);

var snapshot = componentClient
  .forTask(taskId)
  .get(TemperatureMonitoringAgent.REVIEW_READING);

MonitoringDecision decision = snapshot.result().orElseThrow();
```

What is happening underneath is what makes this an autonomous agent rather than an agent call. The agent runs its own loop against the model, persists each step, can call tools or other agents along the way, and survives restarts. The task is a durable entity: it has an ID, it can be queried while it runs, and its result is available after the agent's process has moved on.

The monitor declares `Delegation.to(EscalationSpecialist.class)` as a capability and the runtime exposes it to the model as a tool. When the model decides a reading warrants escalation, it delegates the draft to the specialist within the same task. The monitor's typed result is unaffected; the specialist's task runs and persists independently, and both are visible to the surrounding system as first-class entities. No external workflow describes the steps — the coordination is a decision the agent makes inside the runtime's component model. Handoff, teams, and moderated conversations are declared the same way, and the samples below show each pattern end to end.

This pattern carries across the sample applications: summarizing release notes from upstream sources, classifying and tagging medical discharge records, and monitoring IoT sensor data. In each one the shape is the same: a clear component description, model-facing instructions, typed task acceptance, a durable loop, and results that live as first-class entities.

## Samples and Documentation

The [AutonomousAgent documentation](https://doc.akka.io/sdk/autonomous-agents.html) and the [Autonomous Agent Playground](https://github.com/akka-samples/autonomous-agent-playground) ship the patterns end to end. The playground includes:

- [helloworld](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/helloworld) — the most basic autonomous agent, answering a single question.
- [pipeline](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/pipeline) — an agent processing three dependent tasks sequentially: collect, analyze, report.
- [docreview](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/docreview) — a single agent reviewing documents for compliance against attached content.
- [dynamic](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/dynamic) — a generic agent configured at runtime for different instructions like summarization or translation.
- [research](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/research) — a coordinator delegating to a researcher and an analyst, synthesizing findings together.
- [consulting](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/consulting) — a coordinator routing problems via delegation for routine work or handoff for complex cases.
- [support](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/support) — a triage agent classifying requests and handing off to billing or technical specialists.
- [publishing](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/publishing) — a three-task pipeline: draft, human approval gate, publish, with task dependencies.
- [debate](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/debate) — a moderator orchestrating structured rounds between an advocate and a critic, synthesizing conclusions.
- [negotiation](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/negotiation) — a facilitator coordinating multi-round offers and counteroffers between buyer and seller.
- [peerreview](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/peerreview) — a moderator coordinating technical, style, and compliance specialist reviewers.
- [devteam](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/devteam) — a team lead decomposing a project into tasks; developers self-coordinate to claim work.
- [editorial](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/editorial) — a comprehensive demo: an editor-in-chief delegates stage tasks to section leads, and each section lead uses a different coordination capability internally (delegation, handoff, teams, moderated conversation). Demonstrates nested coordination, task dependencies, and external approval gates.

## Toward an Autonomous Operating Environment

AutonomousAgent is the first component built specifically for software that operates on its own. It is not a wrapper, a workflow pattern, or an SDK helper layered over an LLM call. It is a runtime component — with the identity, state, recovery, observability, and governance that Akka already gives every other component in a system.

That is what completes an autonomous operating environment. The same runtime that hosts a service's endpoints, entities, workflows, and views now hosts the agents that operate them. One platform to design, build, deploy, observe, and govern the whole system - no second stack to bolt on, no separate plane for the autonomous parts.

For complex multi-agent systems, explainability becomes harder precisely when it matters most: when interactions are dynamic, long-running, and distributed. Akka's durable cloud stack brings those interactions back under operational control, with enhanced transaction tracing, evaluation support, interaction logging, and HA/DR recovery for complex coordination.

Frameworks made agents programmable. Harnesses made agents usable. Runtimes make agents operable.

Akka is the operating environment for autonomous software.

## Sources

- Akka autonomous agents: https://doc.akka.io/sdk/autonomous-agents.html
- Akka defining autonomous agents: https://doc.akka.io/sdk/autonomous-agents/defining.html
- Akka autonomous agent tasks: https://doc.akka.io/sdk/autonomous-agents/tasks.html
- Akka autonomous agent coordination: https://doc.akka.io/sdk/autonomous-agents/coordination.html
- Akka autonomous agent coordination capabilities: https://doc.akka.io/sdk/autonomous-agents/capabilities.html
- Akka agents: https://doc.akka.io/sdk/agents.html
- Akka multi-agent orchestration: https://doc.akka.io/sdk/agents/orchestrating.html
- Akka workflows: https://doc.akka.io/sdk/workflows.html
- Akka timers: https://doc.akka.io/sdk/timed-actions.html
- Google ADK multi-agent systems: https://google.github.io/adk-docs/agents/multi-agents/
- Google ADK workflow agents: https://google.github.io/adk-docs/agents/workflow-agents/
- CrewAI documentation: https://docs.crewai.com/
- CrewAI flows: https://docs.crewai.com/en/concepts/flows
- CrewAI processes: https://docs.crewai.com/en/concepts/processes
- LangGraph durable execution: https://langchain-5e9cc07a.mintlify.app/oss/python/langgraph/durable-execution
- LangGraph persistence: https://langchain-5e9cc07a.mintlify.app/oss/python/langgraph/persistence
- LangChain Deep Agents: https://langchain-5e9cc07a.mintlify.app/oss/python/deepagents/overview
- Pydantic AI multi-agent patterns: https://pydantic.dev/docs/ai/guides/multi-agent-applications/
- OpenAI Agents SDK: https://openai.github.io/openai-agents-python/agents/
- Microsoft Semantic Kernel agent orchestration: https://learn.microsoft.com/en-us/semantic-kernel/frameworks/agent/agent-orchestration/
- LlamaIndex multi-agent workflows: https://docs.llamaindex.ai/en/stable/understanding/agent/multi_agent/
- Agno documentation: https://docs.agno.com/
- Mastra workflows: https://mastra.ai/workflows
- Strands Agents swarm pattern: https://strandsagents.com/docs/user-guide/concepts/multi-agent/swarm/
- AutoGen multi-agent conversation framework: https://microsoft.github.io/autogen/0.2/docs/Use-Cases/agent_chat
- CAMEL-AI framework: https://www.camel-ai.org/framework
- AgentScope documentation: https://docs.agentscope.io/
- MetaGPT repository: https://github.com/FoundationAgents/MetaGPT
- Hugging Face smolagents: https://huggingface.co/docs/smolagents/
- OpenAI Codex cloud: https://developers.openai.com/codex/cloud
- Claude Code subagents: https://code.claude.com/docs/en/sub-agents
- Zed AI overview: https://zed.dev/docs/ai/overview
