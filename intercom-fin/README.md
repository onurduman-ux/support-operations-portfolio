# Intercom Fin & AI Support Operations

[Portfolio home](../README.md) · [Internal tools & automation](../internal-tools/README.md)

I co-own Intercom administration and configuration for Customer Care. I build Fin workflows and Procedures and work on how the AI uses support knowledge, answers customers, and hands conversations to people. I also design operational workflows for the support team, including incident handling.

I also design and run controlled experiments to check whether changes improve support and how they affect customer effort. My work covers Fin guidance, conversation attributes, QA, live monitoring, and SQL analysis.

## Intercom administration and Fin configuration

I work with the other platform owners on configuration and changes to the team's support workflows.

### Fin workflows and customer journeys

I create new Fin workflows and adjust existing ones around the customer journey. I review the sequence of questions, workflow branches, routing, and handoff behaviour so customers can get useful help and reach an agent when needed.

I use conversation evidence, workflow QA, and performance reporting to find friction and decide what to change. Where a change needs a controlled comparison, I use the experiment system described below.

### Fin Procedures

I create Fin Procedures by translating support processes into steps the AI can follow. I test their behaviour and how they fit into the wider conversation, then adjust them as the process or customer needs change.

## Incident handling in Intercom

I designed an outage procedure for the support team, including the steps senior agents follow when several customers report the same issue. I documented responsibilities and configured the Intercom workflow to support the process.

I introduced tracker tickets to group related conversations under one incident and support bulk closure. I also designed the tagging and routing logic so a customer who replies after bulk closure reaches the appropriate support inbox for follow-up.

I also built a [Slack integration for incident announcements and resolution updates](../internal-tools/README.md#outage-coordination).

This is a general description of my contribution. Internal classification rules, escalation thresholds, tag names, inbox mappings, and closure instructions are omitted.

## AI support experiment system

**Status: in use.** Individual experiments are at different stages.

Aggregate reports could show overall support performance, but they did not isolate the effect of a particular workflow change. I built a reusable experiment lifecycle that connects an eligible conversation or user to an assigned variant, later outcomes, and a written rollout decision.

### What I built

- An experiment record with the hypothesis, eligible population, assignment unit, primary outcome, customer guardrails, observation window, and decision rule.
- Control and treatment paths in Intercom, with persistent attributes so a retry cannot move the same unit between groups.
- Deterministic assignment at the point where a conversation can experience the change, with safe behaviour when assignment or a connector fails.
- SQL analysis in Snowflake joining assignments to conversation outcomes.
- Streamlit readouts for allocation, outcome coverage, group comparisons, confidence intervals, statistical checks, and data quality.
- QA and monitoring requirements for treatment delivery, workflow incidents, duplicate records, and source freshness.

I use an existing experimentation platform for the main readout where it fits the test, with Snowflake for supporting diagnostics. Statistical review is included before results inform rollout decisions.

### My role

I own experiment design, support workflow implementation, assignment logic, QA, SQL analysis, dashboard development, and the decision record. For experiments that need backend connector changes, I define the behaviour and coordinate implementation and support-side validation with the relevant team.

### Experiment overview

Reported stages as of November 2026. The detailed designs explain the methods used for each type of change.

| Area | Reported stage | What the test examines |
| --- | --- | --- |
| AI response context | Live | Whether account context improves answer relevance |
| Escalation flow | Live | Whether a clarification can avoid an unnecessary handoff |
| Handoff quality | Completed; not scaled | Whether agents receive more useful information |
| Workflow timing | Live | Whether a timing change reduces avoidable delays |
| Feedback collection | In preparation | How to improve feedback coverage |
| Conversation closure | Planned | Whether closure changes reduce resolution time safely |

[Read four detailed experiment designs](experiments.md)

### What I measure

I choose one primary outcome for each experiment and a small set of guardrails. Depending on the change, I look at confirmed resolution, AI resolution, handoffs, response and resolution time, reopens, repeat contacts, abandonment, customer effort, and CSAT. I report rating coverage alongside satisfaction.

I separate confirmed resolution from assumed resolution when interpreting Fin performance. A customer going quiet can mean the answer helped, but it can also mean they left without getting what they needed. A higher headline resolution rate needs to be checked against conversation evidence and the customer guardrails.

I analyse each valid unit in its original assigned group. I check treatment delivery, workflow incidents, missing outcomes, and source freshness separately, keeping those issues visible alongside the result.

### What changed

The team uses the same record to prepare a test, monitor it, analyse the results, and decide what happens next. One completed workflow experiment failed to show the intended improvement and raised customer-experience concerns, so the treatment was stopped. Other experiments use the same process. Unpublished results are omitted.

## Related tools

| Tool | How it connects to support operations |
| --- | --- |
| [Outage coordination](../internal-tools/README.md#outage-coordination) | Connects the incident process in Intercom with Slack notifications and resolution updates |
| [Knowledge base assistant](../internal-tools/README.md#knowledge-base-assistant) | Retrieves support knowledge and returns cited guidance to colleagues in Slack |
| [Emergency case handover](../internal-tools/README.md#emergency-case-handover) | Uses the Intercom API to update availability and reassign work after a grace period |
| [Early outage signal detection](../internal-tools/README.md#early-outage-signal-detection) | Uses AI to flag possible incidents, then checks Intercom availability before notifying agents |

## Tools and methods

Intercom administration and configuration, Fin workflows and Procedures, tracker tickets, tagging and routing, data connectors, persistent conversation attributes, Snowflake, SQL, Streamlit, controlled experiments, intention-to-treat analysis, and workflow QA.

## Public-data note

Examples are generalised. Customer records, internal workflow identifiers, source queries, proprietary metric rules, and unpublished experiment results are omitted.
