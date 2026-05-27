# Proposal: Post-Release Update — Show Coordination in the Code Example

## What the Engineers Are Saying

After release, two pieces of feedback have surfaced:

1. **The example doesn't differentiate.** The `TemperatureMonitoringAgent` in the "Example: A Monitoring Agent" section runs a single task with no handoff or delegation. Read on its own, it looks like any single-shot LLM call wrapped in a class. The article's prose introduces "built-in coordination" as one of the four ideas that hold AutonomousAgent together — delegation, handoff, teams, moderated conversations — but the code shows none of it. The reader has to take the coordination claim on faith.

2. **`deepdive` has been renamed `editorial`** in the samples repo, with a sharper purpose: an editor-in-chief delegates stage tasks to section leads; each lead internally uses a different coordination capability. The sample list at the bottom of the article needs to reflect that, and the description should foreground what makes it the comprehensive demo: nested coordination, with each section lead picking a different pattern.

The fix for (1) is the substantive one. (2) is a one-line swap.

## The Goal of the Example Change

The article's job at the example section is to show, in code, what the prose has just claimed: AutonomousAgent is goal-directed *and* coordinates with peers as a first-class runtime concern. The reader should leave that section unable to confuse it with a wrapper around a chat-completion call.

The change should:

- Keep the example small enough to fit in the body of an article (no full project).
- Use the same monitoring scenario already established, so the reader does not context-switch.
- Show **one** coordination pattern, not all four — delegation is the cleanest choice (the monitor decides, then delegates a follow-up artifact to a specialist while keeping its own typed result).
- Use the public API surface as it appears in `https://doc.akka.io/sdk/autonomous-agents/capabilities.html`, verbatim, so the snippet compiles against the released SDK.

The alternative — replacing the monitoring agent with the support/triage handoff example from the samples — was considered and rejected. Handoff transfers ownership of a single task, which makes the typed-result story harder to demonstrate in one snippet. Delegation lets the coordinator keep its own task result while still showing peer execution.

## Recommended Edit

### 1. Extend the monitoring example with a delegation specialist

Add a specialist agent above the monitor, then extend the monitor's definition with a `Delegation` capability. The specialist drafts an escalation notice when the monitor decides escalation is warranted; the monitor's own typed result (`MonitoringDecision`) is unchanged.

Replace the current code block in the "Example: A Monitoring Agent" section with:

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

The caller snippet underneath does not need to change — the delegation is internal to the monitor's iteration loop, so `forAutonomousAgent(...).runSingleTask(task)` still kicks off one task and returns one typed `MonitoringDecision`.

### 2. Update the paragraph that follows the code

The current trailing paragraph says, in part:

> If the work needs more than one specialist, the agent can delegate or hand off as part of the same task, without an external workflow describing the steps.

Tighten it to point directly at what the code now shows, without re-explaining the API:

> The monitor declares delegation as a capability and the runtime exposes it to the model as a tool. When the model decides a reading warrants escalation, it delegates the draft to `EscalationSpecialist` within the same task. The monitor's typed result is unaffected; the specialist's task runs and persists independently, and both are visible to the surrounding system as first-class entities. No external workflow describes the steps — the coordination is a decision the agent makes inside the runtime's component model.

This also removes the implicit promise that the article will explain handoff, teams, and moderated collaboration. The example covers one pattern; the samples cover the rest.

### 3. Swap `deepdive` for `editorial` in the sample list

Replace the final bullet of the sample list:

> - [deepdive](...) — a comprehensive demo: handoff, delegation, teams, emergent behavior, task dependencies, and external approval.

With:

> - [editorial](https://github.com/akka-samples/autonomous-agent-playground/tree/main/src/main/java/demo/editorial) — a comprehensive demo: an editor-in-chief delegates stage tasks to section leads, and each section lead uses a different coordination capability internally (delegation, handoff, teams, moderated conversation). Demonstrates nested coordination, task dependencies, and external approval gates.

Verify the directory path matches the renamed sample before publishing.

## Out of Scope for This Update

- Restructuring the article. The thesis ("frameworks → harnesses → operating environment") still lands; the only gap was that the code didn't carry its weight.
- Adding a second coordination pattern (handoff, teams) to the body. The samples list points readers to working code for each pattern — the article should not try to be a tutorial.
- Reworking the framework comparison table. No engineer feedback on it.

## Estimated Diff Size

- One code block replacement (the monitoring agent), plus a new code block above it (the specialist).
- One paragraph tightened.
- One bullet replaced in the sample list.

Roughly a 40-line change in the markdown. No prose restructuring elsewhere.
