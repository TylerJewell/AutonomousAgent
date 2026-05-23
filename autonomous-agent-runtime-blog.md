# The Autonomous Operating Environment

Software is starting to operate itself.

Not in flashes — full systems that wake up on their own, decide what to do next, call tools, coordinate with peers, recover from failure, and keep working without being asked. That kind of software is moving from demos into real businesses. It raises a question the current agent stack does not answer: where does it run.

Assembling an agent inside a framework is not the same as operating one inside a system a business depends on. Software that initiates its own work needs the properties that have always separated a service from a script — identity, durable state, recovery, coordination, observability, governance.

We call that an autonomous operating environment: a single place where autonomous systems are designed, built, deployed, observed, and governed, alongside the services they already work with.

Today, Akka is introducing AutonomousAgent: a new SDK component that runs self-operating software as a durable, model-driven process — with the identity, state, recovery, coordination, and governance of any other component in the runtime.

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
- Other frameworks in this category: AutoGen, LlamaIndex, Agno, Mastra, LangChain, Spring AI, Semantic Kernel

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

Frameworks help define agents, tools, handoffs, graphs, workflows, guardrails, and collaboration patterns. Harnesses add workspaces, files, terminals, permissions, review loops, and isolation. Both are useful. Neither, by itself, is the same as a runtime for autonomous services.

The missing layer is responsible for waking the system up, preserving durable state, executing long-running work, handling side effects, recovering from failure, exposing operational state, and enforcing control.

Without that layer, the agent can reason about work, but the surrounding application still has to make the work happen.

## Introducing Akka's AutonomousAgent

AutonomousAgent is a model-driven, durable process that works typed tasks to completion. It is not invoked once and returned. It is started — and from there it runs its own iteration loop, decides what to do next, calls tools, and persists progress until the task is finished. A few ideas hold it together.

**A goal and a set of capabilities.** Each agent declares what it is for. The agent's definition states a goal in natural language and lists the task types it accepts. The model uses the goal to drive its own loop; the capabilities bound what kinds of work can be assigned to it. An agent stays narrow on purpose, so context stays scoped to one objective rather than being overloaded with competing ones.

**Tasks as first-class entities.** Work given to an AutonomousAgent is a typed task with its own identity, its own typed result, and its own lifecycle. A task is created, runs to completion across many model iterations, and its result is persisted independently of the agent that produced it. External callers can start a task, query its state while it runs, and retrieve the typed result after the agent has moved on.

**A durable execution loop.** The agent runs as a process, not a request. It iterates against the model, invokes tools, and writes its progress as it goes. If the node, the model call, or an external API fails, the agent resumes from where it was. Iteration limits are part of the capability declaration, so the loop is bounded by design.

**Built-in coordination.** Multi-agent patterns are part of the component, not something the developer assembles around it. An AutonomousAgent can delegate a subtask to a specialist, hand a task off to a peer, lead a team sharing a task list, or moderate a turn-taking conversation between other agents. These patterns are exposed to the model as tools, so coordination is a decision the agent makes, not glue code wrapped around it.

**Notifications and observability.** The runtime emits a stream of events for the agent's lifecycle, task progression, delegation and handoff, team activity, conversations, and detected struggle. External systems subscribe to that stream to monitor, react, and intervene.

## Fundamental Concepts

| Concept | Meaning in AutonomousAgent |
| --- | --- |
| Goal | The agent's objective, stated in natural language, that drives its iteration loop. |
| Capability | A task type the agent accepts, with the iteration limit allowed for that task. |
| Task | A typed unit of work with its own identity, typed result, and persisted lifecycle. |
| Iteration loop | The agent's own execution loop against the model, persisted at each step and resumable after failure. |
| Coordination | Built-in patterns the model can invoke: delegate, hand off, lead a team, moderate a conversation. |

## Example: A Monitoring Agent

Consider an agent whose goal is to monitor temperature readings, decide whether each one is normal, needs follow-up, or requires escalation, and produce a typed decision that outlives the agent's run.

The agent is defined by its goal and the task types it accepts.

```java
@Component(id = "temperature-monitor")
public class TemperatureMonitoringAgent extends AutonomousAgent {

  public record MonitoringDecision(
      String readingId,
      Severity severity,
      String rationale,
      boolean requiresEscalation) {}

  @Override
  public AgentDefinition definition() {
    return AgentDefinition.builder()
      .goal("""
        Monitor temperature readings as they arrive.
        For each reading, classify it as normal, follow-up, or escalation,
        explain the rationale, and flag readings that require escalation.
      """)
      .capability(Task.of("review-reading")
        .description("Review a single temperature reading and decide what to do.")
        .resultConformsTo(MonitoringDecision.class)
        .maxIterations(8))
      .build();
  }
}
```

A caller starts a task on the agent and later retrieves the typed result.

```java
var taskId = componentClient.forAutonomousAgent()
  .instance(TemperatureMonitoringAgent.class, UUID.randomUUID().toString())
  .runSingleTask("review-reading", reading);

MonitoringDecision decision = componentClient.forAutonomousAgent()
  .forTask(taskId)
  .get(MonitoringDecision.class);
```

What is happening underneath is what makes this an autonomous agent rather than an agent call. The agent runs its own loop against the model, persists each step, can call tools or other agents along the way, and survives restarts. The task is a durable entity: it has an ID, it can be queried while it runs, and its result is available after the agent's process has moved on. If the work needs more than one specialist, the agent can delegate or hand off as part of the same task, without an external workflow describing the steps.

This pattern carries across the sample applications: summarizing release notes from upstream sources, classifying and tagging medical discharge records, and monitoring IoT sensor data. In each one the shape is the same: a declared goal, typed task capabilities, a durable loop, and results that live as first-class entities.

## Samples and Documentation

The [AutonomousAgent documentation](https://doc.akka.io/snapshots/wip-autonomous-agent/sdk/autonomous-agents.html) and the [Autonomous Agent Playground](https://github.com/akka-samples/autonomous-agent-playground) ship the patterns end to end. The playground includes:

- [helloworld](https://github.com/akka-samples/autonomous-agent-playground/tree/main/helloworld) — the most basic autonomous agent, answering a single question.
- [pipeline](https://github.com/akka-samples/autonomous-agent-playground/tree/main/pipeline) — an agent processing three dependent tasks sequentially: collect, analyze, report.
- [docreview](https://github.com/akka-samples/autonomous-agent-playground/tree/main/docreview) — a single agent reviewing documents for compliance against attached content.
- [dynamic](https://github.com/akka-samples/autonomous-agent-playground/tree/main/dynamic) — a generic agent configured at runtime for different goals like summarization or translation.
- [research](https://github.com/akka-samples/autonomous-agent-playground/tree/main/research) — a coordinator delegating to a researcher and an analyst, synthesizing findings together.
- [consulting](https://github.com/akka-samples/autonomous-agent-playground/tree/main/consulting) — a coordinator routing problems via delegation for routine work or handoff for complex cases.
- [support](https://github.com/akka-samples/autonomous-agent-playground/tree/main/support) — a triage agent classifying requests and handing off to billing or technical specialists.
- [publishing](https://github.com/akka-samples/autonomous-agent-playground/tree/main/publishing) — a three-task pipeline: draft, human approval gate, publish, with task dependencies.
- [debate](https://github.com/akka-samples/autonomous-agent-playground/tree/main/debate) — a moderator orchestrating structured rounds between an advocate and a critic, synthesizing conclusions.
- [negotiation](https://github.com/akka-samples/autonomous-agent-playground/tree/main/negotiation) — a facilitator coordinating multi-round offers and counteroffers between buyer and seller.
- [peerreview](https://github.com/akka-samples/autonomous-agent-playground/tree/main/peerreview) — a moderator coordinating technical, style, and compliance specialist reviewers.
- [devteam](https://github.com/akka-samples/autonomous-agent-playground/tree/main/devteam) — a team lead decomposing a project into tasks; developers self-coordinate to claim work.
- [deepdive](https://github.com/akka-samples/autonomous-agent-playground/tree/main/deepdive) — a comprehensive demo: handoff, delegation, teams, emergent behavior, task dependencies, and external approval.

## Toward an Autonomous Operating Environment

AutonomousAgent is the first component built specifically for software that operates on its own. It is not a wrapper, a workflow pattern, or an SDK helper layered over an LLM call. It is a runtime component — with the identity, state, recovery, observability, and governance that Akka already gives every other component in a system.

That is what completes an autonomous operating environment. The same runtime that hosts a service's endpoints, entities, workflows, and views now hosts the agents that operate them. One platform to design, build, deploy, observe, and govern the whole system — no second stack to bolt on, no separate plane for the autonomous parts.

Frameworks made agents programmable. Harnesses made agents usable. Runtimes make agents operable.

Akka is the operating environment for autonomous software.

## Sources

- Akka autonomous agents: https://doc.akka.io/sdk/use-cases/autonomous-agents.html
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
