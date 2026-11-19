# Intercom Experiment Designs

[Intercom Fin overview](README.md) · [Portfolio home](../README.md)

I design and run controlled experiments in customer-support automation. Each test needs a clear entry point, stable assignment, safe fallback behavior, reliable outcome data, and a decision rule agreed before results are reviewed.

The examples below are generalised versions of real experiment designs. They explain the problem, assignment, workflow controls, and measurement plan. They do not claim that every design has launched or produced a result. The [overview](README.md#experiment-overview) carries the reported stage summary.

Company names, internal systems, ticket references, dates, volumes, links, and unpublished results have been removed.

## How I structure an experiment

I use the same lifecycle for each test:

1. Define the customer problem and the behavior being changed.
2. Randomize only when a conversation can experience that change.
3. Save the assignment before routing so retries cannot move a conversation between groups.
4. Keep failures separate from the control group.
5. Predefine the primary metric, guardrails, practical threshold, and observation window.
6. Monitor allocation, treatment delivery, missing outcomes, and data freshness while the test runs.
7. Analyze the original assigned groups using intention to treat.
8. Record a clear decision: scale, stop, or revise and test again.

## Measurement definitions

These are general descriptions of measures used across the designs. Each experiment defines its eligible population and calculation contract before launch. Exact internal targets and calculation rules are intentionally omitted.

- **Confirmed Resolution Rate (CRR):** Percentage of eligible conversations where the customer explicitly confirms that the issue was resolved.
- **AI Resolution Rate:** Percentage of eligible conversations resolved by the AI assistant without a human handoff.
- **Human Handoff Rate:** Percentage of eligible conversations transferred to a support agent.
- **Service-Level Agreement (SLA) Attainment Rate:** Percentage of eligible conversations resolved within the defined service target.
- **Mean Resolution Time:** Average elapsed time from the start of a conversation to resolution.
- **Reopen Rate:** Percentage of closed conversations reopened after the initial closure.
- **Repeat Contact Rate:** Percentage of customers who create another conversation about the same issue within a defined post-close window.
- **Positive Customer Satisfaction (CSAT) Rate:** Percentage of submitted ratings considered positive. Rating coverage is reported separately.
- **CSAT Response Rate:** Percentage of eligible conversations that receive a customer-satisfaction rating.
- **High Customer Effort Rate:** Percentage of conversations meeting a predefined combination of excessive interaction count, long resolution time, or reopening.
- **Abandonment Rate:** Percentage of customers who stop responding during the tested interaction.
- **Clarification Conversion Rate:** Percentage of customers who provide a usable issue description after a clarifying question.
- **Procedure Completion Rate:** Percentage of triggered automated support procedures completed successfully.

## Experiment 1: Account-aware AI support

### Problem

An AI support assistant can answer general policy questions but may struggle when the answer depends on a customer's account, booking, or billing information. The result can be a generic answer or an avoidable handoff.

### Goal

Test whether limited, read-only account context helps the assistant resolve account-specific questions without increasing customer effort or creating a worse support experience.

### Scope

- Consumer support conversations handled through free-form AI answers.
- Entry occurs only when the assistant requests one of the approved account-data connectors.
- Automated procedures are excluded from the main comparison because they follow a different resolution path.
- The same customer keeps the same assignment across connector types and later conversations.

### Test design

Assignment happens when a connector is called, not when the conversation starts. This avoids enrolling conversations that never need account data.

- **Control:** The connector returns no account data. The assistant answers from general support content.
- **Treatment:** The connector returns the minimum account data needed for the answer.
- **Fallback:** Connector or assignment failures return a safe empty response and are tracked separately from the control group.

The initial rollout uses a control-heavy allocation to limit exposure while the workflow is validated.

### Measurement

- **Primary business metric:** Confirmed Resolution Rate (CRR).
- **Secondary business metrics:** AI Resolution Rate, Human Handoff Rate, and Resolution Rate by request type.
- **Customer guardrails:** Positive CSAT Rate, CSAT Response Rate, and High Customer Effort Rate.
- **Operational diagnostics:** Connector Trigger Rate, Connector Failure Rate, Treatment Delivery Rate, assignment balance, and outcome coverage.

CRR tracks whether the customer explicitly confirmed a resolution. AI Resolution Rate and Human Handoff Rate show the effect on assisted-support demand. CSAT and effort prevent a higher automation rate from being treated as a success when the customer experience gets worse.

### My contribution

I defined the experiment entry point, assignment contract, control behavior, fallback rules, QA plan, and measurement framework. I also coordinated the backend connector changes and the support-side validation.

## Experiment 2: Ask for context before human handoff

### Problem

Some customers request a human without explaining what they need. Immediate escalation sends every one of those conversations to an agent, including cases the AI assistant could resolve after one clarification.

### Goal

Test whether one qualifying question can recover enough context for the assistant to help, while preserving a fast path to a human for customers who still want one.

### Scope

- A narrow customer segment using a catch-all support route.
- Conversation-level assignment.
- Other audiences and channels are excluded from the first version.
- The assistant can ask only one additional qualifying question.

### Test design

- **Control:** Escalate after the first request for a human.
- **Treatment:** Ask one clarifying question. If the customer explains the issue, continue with AI support. If the customer asks for a human again, escalate.
- **Limit:** Ask at most one additional clarifying question. A renewed request for a human goes to an agent.

The workflow stores both the original assignment and whether the treatment was delivered. Those fields are used for monitoring, but the official comparison keeps every valid original assignment.

### Measurement

- **Primary business metric:** AI Resolution Rate.
- **Secondary business metrics:** Human Handoff Rate, Insufficient-Information Classification Rate, Clarification Conversion Rate, Procedure Trigger Rate, and Procedure Completion Rate.
- **Customer guardrails:** Positive CSAT Rate, Clarification Abandonment Rate, and High Customer Effort Rate.
- **Operational diagnostics:** Treatment Delivery Rate, assignment balance, classification coverage, source freshness, and Unresolved Conversation Rate.

The primary metric measures the change in recorded AI resolutions. Conversation review and the customer guardrails check whether that represents useful help rather than customer drop-off. Clarification Conversion Rate explains the mechanism. Human Handoff Rate and the insufficient-information classification show the effect on agent demand, while abandonment, CSAT, and effort measure the cost to the customer.

### Operational learning

Testing found a workflow-control issue in part of the treatment path. The incident was isolated, affected exposure was tracked, and the analysis plan requires that period to be documented rather than silently removed.

### My contribution

I designed the control and treatment paths, defined the routing limits, added the experiment attributes, built the monitoring requirements, and owned the experiment lifecycle from preparation through analysis.

## Experiment 3: Shorter final wait for unresolved conversations

### Problem

Specialist support conversations can remain open for a fixed sequence of waiting periods after the customer stops replying. The last waiting period may push otherwise complete cases beyond the service-level target.

### Goal

Test whether shortening only the final wait improves service-level attainment without increasing reopen rates, repeat contacts, or customer effort.

### Scope

- Specialist support conversations that reach the final waiting step.
- The shared follow-up sequence before that point remains unchanged.
- Assignment occurs only for conversations that reach the step being tested.
- Failed assignments follow the existing timing and remain outside the A/B comparison.

### Test design

- **Control:** Keep the existing final waiting period.
- **Treatment:** Use a shorter final waiting period.
- **Fallback:** Preserve the existing wait if assignment or workflow execution fails.

The assignment is written before the conversation enters either route and is reused if the workflow runs again.

### Measurement

- **Primary business metric:** Service-Level Agreement (SLA) Attainment Rate in the randomized final-step population.
- **Safety guardrails:** Reopen Rate, 48-Hour Repeat Contact Rate, and High Customer Effort Rate.
- **Supporting business metrics:** Mean Resolution Time, Post-Close Reply Rate, Positive CSAT Rate, and CSAT Response Rate.
- **Operational diagnostics:** Assignment balance, Fallback Rate, Treatment Delivery Rate, missing-outcome rate, and data maturity.

SLA Attainment Rate measures whether the timing change improves the operational target. Reopen and repeat-contact rates test whether faster closure creates more work later. Mean Resolution Time shows the direct timing effect but remains supporting because the treatment changes time mechanically.

The primary outcome is expected to reach a usable sample sooner than the safety guardrails. The decision framework therefore allows a hold when the primary result is clear but safety remains inconclusive.

### My contribution

I designed the final-step randomization, safe fallback, persistent assignment fields, measurement contract, power analysis, and decision dashboard.

## Experiment 4: Local-time-aware closure

### Problem

A fixed waiting period treats every unresponsive conversation the same, even when the final follow-up arrives late at night for the customer. This can create long resolution times or close a conversation at an unreasonable local hour.

### Goal

Test whether a local-time-aware final wait reduces resolution time while preserving a reasonable opportunity to reply.

### Scope

- Frontline conversations classified as missing essential information.
- Entry occurs after the initial follow-up period.
- Assignment is conversation-level and remains stable through retries.
- Customer replies interrupt the closure path in both groups.

### Test design

- **Control:** Keep the existing fixed final wait.
- **Treatment during daytime:** Use a short final grace period.
- **Treatment during nighttime:** Wait until the customer's local morning.
- **Fallback:** Missing timezone data, invalid output, or connector failure uses the existing wait and is logged separately.

The workflow must never relabel or close a conversation through the unresponsive path after the customer replies.

### Measurement

- **Primary business metric:** Mean Resolution Time.
- **Official customer guardrails:** Reopen Rate and Positive CSAT Rate, with CSAT Response Rate reported separately.
- **Secondary guardrails:** 48-Hour Same-Issue Repeat Contact Rate and High Customer Effort Rate.
- **Operational diagnostics:** Assignment balance, Daytime Treatment Delivery Rate, Nighttime Treatment Delivery Rate, Timezone Failure Rate, Fallback Rate, outcome maturity, and closure-path accuracy.

Mean Resolution Time captures the intended operational benefit. Reopen, repeat-contact, CSAT, and effort metrics test whether earlier closure shifts work into a later conversation or harms the customer experience.

### My contribution

I defined the local-time rules, failure behavior, interruption requirements, QA matrix, measurement contract, and analysis plan.

## Tools and methods

- Intercom workflows and data connectors
- Persistent conversation attributes
- Deterministic conversation- and user-level assignment
- Safe control fallback for assignment failures
- Warehouse-backed experiment reporting
- Intention-to-treat analysis
- Sample-ratio and treatment-delivery monitoring
- Predefined primary, guardrail, and diagnostic metrics
- Written scale, stop, or revise decisions

## Public-data note

This repository describes experiment design and operational methods. It does not contain customer data, internal URLs, workflow identifiers, company metric values, proprietary calculation rules, source queries, credentials, or unpublished experiment results.
