# Support Operations, Intercom Fin & Automation

I'm Onur. My work at Preply has taken me from frontline support and senior escalations into customer-care AI tools. I investigate where support processes break down, build tools for the people doing the work, and check how those tools behave after launch.

This portfolio covers two parts of that work:

| Area | What you'll find |
| --- | --- |
| [Intercom Fin & AI Support Operations](intercom-fin/README.md) | Conversation design, controlled experiments, AI evaluation, workflow QA, and SQL reporting |
| [Internal Tools & Automation](internal-tools/README.md) | Live operational tools and AI assistants built with Apps Script, Slack, APIs, and Google Workspace |

## Selected work

### AI support experiment system

**In use.** I built a reusable way to test changes to AI-assisted support, from workflow assignment through Snowflake analysis and Streamlit reporting. Each experiment has a primary outcome, customer guardrails, and a recorded decision. One completed treatment was stopped after it failed to show the intended improvement and raised customer-experience concerns.

[Read the system overview](intercom-fin/README.md#ai-support-experiment-system) · [Read four experiment designs](intercom-fin/experiments.md)

### Knowledge base assistant

**Internal pilot.** I built a Slack assistant that searches support documentation and returns source-backed guidance. It supports follow-up questions, captures feedback, and logs retrieval problems. After launch, I traced overlapping knowledge-sync jobs to trigger timing and added execution locking.

[Read the case study](internal-tools/README.md#knowledge-base-assistant)

### Certificate generation

**Live.** I replaced manual edits to a shared Canva template with a self-service request form and automated PDF generation. The workflow generated 7,045 certificates over about two years and gives teams a record of each request and its processing status.

[Read the case study](internal-tools/README.md#certificate-generation)

### Data access request tracking

**Live.** I worked with Support, Legal, and Data to give data access requests a shared record, an owner, a deadline, and a coordination thread. The workflow tracks progress and reminders; Legal still reviews requests before customer responses.

[Read the case study](internal-tools/README.md#data-access-request-tracking)

## My contribution

I own process discovery, requirements, workflow design, testing, documentation, and follow-through after launch. I use AI-assisted coding for implementation and review the behaviour against the operational requirements. Where a change needs another team's work, such as a backend connector or a legal review, the case study identifies that boundary.

## Other projects

More live workflows, pilots, and proposed tools:

### Product update monitoring
[Live case study](internal-tools/README.md#product-update-monitoring)

### Service credit conversion
[Live case study](internal-tools/README.md#service-credit-conversion)

### Outage coordination
[Live case study](internal-tools/README.md#outage-coordination)

### Emergency case handover
[Live case study](internal-tools/README.md#emergency-case-handover)

### Early outage signal detection
[Live case study](internal-tools/README.md#early-outage-signal-detection)

### Product team finder
[Pilot case study](internal-tools/README.md#product-team-finder)

### Shift swap validation
[Working pilot](internal-tools/README.md#shift-swap-validation)

### Conversation workflow shortcuts
[Proposal](internal-tools/ideas.md#conversation-workflow-shortcuts)

### Connected bug escalation
[Proposal](internal-tools/ideas.md#connected-bug-escalation)

### Shared case notes
[Idea](internal-tools/ideas.md#shared-case-notes)

## About these write-ups

The examples describe real work in general terms. Customer data, private links, credentials, deployment configuration, and unpublished experiment results are omitted. Production source code is not included. Project status is stated separately from intended outcomes.
