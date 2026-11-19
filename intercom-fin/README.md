# Intercom Fin & AI Support Operations

[Portfolio home](../README.md) · [Internal tools & automation](../internal-tools/README.md)

I work on how Intercom Fin answers customers, uses support knowledge, follows conversation workflows, and passes work to people. I design and run controlled experiments to check whether a change improves the support experience and what it costs the customer in extra effort.

My work covers Fin guidance, workflow logic, conversation attributes, QA, live monitoring, and analysis. The examples here include account-aware answers, clarification and escalation, workflow timing, and conversation closure.

## AI support experiment system

**Status: in use.** Individual experiments are at different stages.

Aggregate reports could show overall support performance, but they did not isolate the effect of a particular workflow change. I built a reusable experiment lifecycle that connects an eligible conversation or user to an assigned variant, later outcomes, and a written rollout decision.

### What I built

- An experiment record covering the hypothesis, eligible population, assignment unit, primary outcome, customer guardrails, observation window, and decision rule.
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

The official comparison keeps each valid unit in its original assigned group. I investigate treatment delivery, workflow incidents, missing outcomes, and source freshness separately so they do not silently change the comparison.

### What changed

The team has a common structure for preparing, monitoring, analysing, and deciding on support experiments. One completed workflow experiment did not demonstrate the intended improvement and raised customer-experience concerns. The treatment was stopped rather than scaled. The same lifecycle supports other experiments at different stages; unpublished results are not included here.

## Related tools

| Tool | How it connects to support operations |
| --- | --- |
| [Knowledge base assistant](../internal-tools/README.md#knowledge-base-assistant) | Retrieves support knowledge and returns cited guidance to colleagues in Slack |
| [Emergency case handover](../internal-tools/README.md#emergency-case-handover) | Uses the Intercom API to update availability and reassign work after a grace period |
| [Early outage signal detection](../internal-tools/README.md#early-outage-signal-detection) | Uses AI to flag possible incidents, then checks Intercom availability before notifying agents |

## Tools and methods

Intercom Fin, Intercom workflows and data connectors, persistent conversation attributes, Snowflake, SQL, Streamlit, controlled experiments, intention-to-treat analysis, and workflow QA.

## Public-data note

Examples are generalised. Customer records, internal workflow identifiers, source queries, proprietary metric rules, and unpublished experiment results are omitted.
