# Proposal: Update "The Autonomous Operating Environment"

## Summary

The article's product-level framing is still sound: Akka is positioning autonomous software as goal-directed, durable, observable, and governable. The problem is that several passages describe an older milestone API where an autonomous agent had an explicit `goal(...)` field in `AgentDefinition`. The current API has moved that role into component `description` plus agent/task `instructions`.

The update should distinguish between:

- A conceptual goal: what the agent is meant to accomplish.
- The component description: public metadata used for discovery, planning, and coordination.
- Instructions: the model-facing behavioral prompt for an agent instance or task.
- Task description: stable metadata about a task type.
- Task instructions: per-run work instructions for a concrete task instance.

## What The Engineers Are Saying

1. "Goal" is not conceptually wrong, but it is no longer the right API term.
   The blog can still say agents are goal-directed, but examples should not show `AgentDefinition.builder().goal(...)`. The current SDK expresses that intent with `@Component(description = ...)`, static or dynamic `instructions(...)`, and task descriptions/instructions.

2. The Java example is outdated.
   It uses the older `goal`, `Task.of(...)`, `resultConformsTo(...)` on the task capability, and `componentClient.forAutonomousAgent().instance(...).runSingleTask("review-reading", reading)` style. Snapshot docs show the newer shape: `@Component(... description = ...)`, `define()`, `TaskAcceptance.of(...)`, task definitions, `Task.instructions(...)`, and `componentClient.forAutonomousAgent(AgentClass.class, agentId).runSingleTask(task)`.

3. The documentation URLs should be release-style URLs.
   For docs currently visible under:
   `https://doc.akka.io/snapshots/akka-documentation/sdk/...`

   the public article should link to the equivalent:
   `https://doc.akka.io/sdk/...`

   Example: use `https://doc.akka.io/sdk/autonomous-agents.html`, not the snapshot URL.

4. The sample links are wrong.
   The article links to directories like:
   `https://github.com/akka-samples/autonomous-agent-playground/tree/main/helloworld`

   The engineer says the links should include the source tree path, for example:
   `https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/helloworld`

   The snapshot docs also reference source snippets under:
   `https://github.com/akka/akka-sdk/blob/main/samples/autonomous-agent-playground/src/main/java/demo/...`

   Before publishing, choose the intended public repo and make every sample link follow that repo's real directory structure.

5. "Semantic Kernel" is duplicated.
   In "Agent frameworks provide the application model", the article lists "Microsoft Semantic Kernel / Agent Framework" and then repeats "Semantic Kernel" in "Other frameworks in this category".

## Recommended Article Changes

## 1. Replace API-level "goal" language with description/instructions language

Current section:

> A goal and a set of capabilities. Each agent declares what it is for. The agent's definition states a goal in natural language...

Replace with:

> A description, instructions, and a set of accepted tasks. Each agent declares what it is for with a component description, and the runtime uses that description when other agents or planners need to understand its capabilities. The model-facing behavior comes from instructions, which can be defined statically or supplied per instance. Accepted task types bound the work the agent can receive.

Keep "goal" in strategic prose, but phrase it as a concept:

> In other words, the description can still express the agent's goal, but it is no longer a separate `goal` field in the API.

## 2. Update "Fundamental Concepts"

Current table says:

| Concept | Meaning |
| --- | --- |
| Goal | The agent's objective, stated in natural language, that drives its iteration loop. |

Replace with:

| Concept | Meaning |
| --- | --- |
| Description | Component metadata that states the agent's purpose/capabilities for discovery, planning, and coordination. |
| Instructions | Model-facing guidance that shapes how the agent works on an instance or task. |
| Task definition | A typed unit of work the agent can accept, with a stable description and result type. |
| Task instructions | Per-run instructions for a concrete task instance. |

## 3. Replace the monitoring code sample

Use the current API shape. Draft replacement:

```java
@Component(
  id = "temperature-monitor",
  description = """
    Monitors temperature readings and classifies each reading as normal,
    follow-up, or escalation.
  """
)
public class TemperatureMonitoringAgent extends AutonomousAgent {

  public record MonitoringDecision(
      String readingId,
      Severity severity,
      String rationale,
      boolean requiresEscalation) {}

  public static final Task<MonitoringDecision> REVIEW_READING =
      Task.define("review-reading")
        .description("Review a single temperature reading and decide what to do.")
        .resultConformsTo(MonitoringDecision.class);

  @Override
  public AgentDefinition definition() {
    return define()
      .instructions("""
        For each temperature reading, classify it as normal, follow-up, or
        escalation. Explain the rationale and flag readings that require
        escalation.
      """)
      .capability(TaskAcceptance.of(REVIEW_READING).maxIterationsPerTask(8));
  }
}
```

And update the caller example:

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

The exact imports and task generic type should be checked against the latest source before publication, but the important corrections are: no `.goal(...)`, use `@Component(description = ...)`, define tasks separately, pass task instances with `.instructions(...)`, and query task snapshots with `forTask(taskId).get(...)`.

## 4. Rework "Tasks as first-class entities"

Keep the existing idea, but update terms:

> Work given to an autonomous agent is a typed task instance created from a task definition. The task definition has a stable description and result schema. The task instance carries per-run instructions and optional attachments. The task has its own identity, lifecycle, status, result, and failure reason.

This matches the docs' distinction between task definition metadata and concrete task instructions.

## 5. Adjust coordination wording

The blog currently says:

> Multi-agent patterns are part of the component...

That remains directionally accurate for the autonomous-agent snapshot docs, but published live docs also emphasize Workflows for durable orchestration. Tighten the wording:

> Akka supports coordination through durable workflows and autonomous-agent capabilities such as delegation, handoff, teams, and moderated collaboration. The key point is that coordination runs inside Akka's durable component model instead of being untracked glue code.

This avoids overstating that every pattern is only inside one component.

## 6. Fix sample/doc links

Replace:

`https://doc.akka.io/snapshots/wip-autonomous-agent/sdk/autonomous-agents.html`

With:

`https://doc.akka.io/sdk/autonomous-agents.html`

Replace sample links like:

`https://github.com/akka-samples/autonomous-agent-playground/tree/main/helloworld`

With source-tree links like:

`https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/helloworld`

Apply the same pattern to:

- `pipeline`
- `docreview`
- `dynamic`
- `research`
- `consulting`
- `support`
- `publishing`
- `debate`
- `negotiation`
- `peerreview`
- `devteam`
- `deepdive`

Before publication, verify whether the public repo should be `akka-samples/autonomous-agent-playground` or the monorepo path `akka/akka-sdk/tree/main/samples/autonomous-agent-playground`.

## 7. Remove duplicate Semantic Kernel mention

Change:

> Other frameworks in this category: AutoGen, LlamaIndex, Agno, Mastra, LangChain, Spring AI, Semantic Kernel

To:

> Other frameworks in this category: AutoGen, LlamaIndex, Agno, Mastra, LangChain, Spring AI

## 8. Update Sources

Replace outdated Akka source links with:

- `https://doc.akka.io/sdk/autonomous-agents.html`
- `https://doc.akka.io/sdk/autonomous-agents/defining.html`
- `https://doc.akka.io/sdk/autonomous-agents/tasks.html`
- `https://doc.akka.io/sdk/autonomous-agents/coordination.html`
- `https://doc.akka.io/sdk/agents.html`
- `https://doc.akka.io/sdk/agents/orchestrating.html`

Keep the framework comparison links, but consider moving them into a shorter "Further reading" section so the article does not appear to depend equally on product docs and every third-party framework page.

## Proposed Editorial Position

Do not rewrite the thesis. The article should still say Akka is an operating environment for autonomous software. The necessary change is precision:

- Conceptual "goal" is fine.
- API-level `goal` is outdated.
- Component `description` is how the agent advertises purpose.
- Agent/task `instructions` are how model behavior is guided.
- Tasks have both stable descriptions and per-run instructions.

That gives the article a cleaner mental model and brings it in line with the current SDK direction without losing the product narrative.

