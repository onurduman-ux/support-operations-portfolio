# Internal Tools & Automation

[Portfolio home](../README.md) · [Intercom Fin & AI support operations](../intercom-fin/README.md)

I build tools for support agents and the teams they work with. Colleagues were editing certificates by hand, reconstructing case histories, and searching through Slack and documentation for answers. These projects address that work.

I plan the workflows, define the requirements and controls, and test them with users. I use AI-assisted coding for implementation and stay involved after launch to investigate failures and adjust the tools.

## Projects

| Project | Status | Purpose |
| --- | --- | --- |
| [Certificate generation](#certificate-generation) | Live | Create and track PDF certificates from self-service requests |
| [Product update monitoring](#product-update-monitoring) | Live | Collect relevant Slack discussions and summarise product updates |
| [Data access request tracking](#data-access-request-tracking) | Live | Track ownership, deadlines, case history, and follow-up |
| [Service credit conversion](#service-credit-conversion) | Live | Calculate transfers between different hourly rates |
| [Outage coordination](#outage-coordination) | Live | Connect the support incident procedure, Intercom case handling, and Slack updates |
| [Emergency case handover](#emergency-case-handover) | Live | Reassign work when an agent remains unavailable |
| [Early outage signal detection](#early-outage-signal-detection) | Live | Flag possible incident patterns for people to review |
| [Knowledge base assistant](#knowledge-base-assistant) | Internal pilot | Answer operational questions in Slack with cited sources |
| [Product team finder](#product-team-finder) | Pilot | Identify the responsible product team from documented evidence |
| [Shift swap validation](#shift-swap-validation) | Working pilot | Check shift-swap rules and apply manager-approved changes |

[Proposed projects and ideas](ideas.md) are documented separately.

## Certificate generation

**Status: live.**

Support agents used a shared Canva design to create certificates manually. They entered the learner's name, lesson total, subject, and date by hand, and could accidentally change or delete parts of the template. There was no structured request log or processing status. A business-support team also relied on agents to generate certificates for its learners.

I planned the replacement workflow and used AI-assisted coding to implement it. I presented it to management before it was introduced to agents.

### How it works

1. An agent or business-support colleague submits the required details through Google Forms.
2. Google Sheets records the request and its processing status.
3. Apps Script validates the details and makes a temporary copy of a Google Slides template.
4. The script fills the editable fields, exports a PDF, and saves it in shared Google Drive storage.
5. It removes the temporary Slides copy and records completion.

I rebuilt the certificate in Slides because the original SVG reference did not fit the available Workspace workflow. Most of the design sits in the background; only the required variable fields remain editable. Each request uses a copy, preserving the original template. The workflow stores the PDF; it does not deliver it to the learner automatically.

### A failure I investigated

Colleagues reported valid submissions that had not produced a certificate. The response rows existed, but there was no corresponding generation execution or output file. This indicated that processing had not started for those rows. A missed trigger was consistent with the evidence, although I could not independently confirm the platform-level cause.

I added a scheduled recovery check alongside the immediate form trigger. It uses processing status and a saved checkpoint to pick up eligible missed or interrupted requests. Before generation, it checks for an existing matching PDF to avoid creating a duplicate. A script lock prevents the two processing routes from running at the same time. Invalid submissions are marked as errors rather than retried continuously.

### Outcome

The workflow replaced manual Canva editing and generated 7,045 certificates over about two years. Teams can submit requests themselves and review the request history and processing status. It remains in use. I have not measured hours saved.

Tools: Google Forms, Google Sheets, Google Apps Script, Google Slides, Google Drive.

## Product update monitoring

**Status: live.**

I built a scheduled monitor to collect product discussions from Slack and prepare summaries for a recurring team update.

| Before | After |
| --- | --- |
| Reviewing product updates meant searching Slack channels and reading mentions individually. Relevant replies inside older threads were easy to miss. | Mentions are collected in a searchable sheet, with summaries for discussions that contain meaningful product updates or clarifications. |

### How I built it

A scheduled Apps Script scans selected Slack channels for group mentions and text references. It checks new messages and a limited set of recent threads, then retrieves the conversation context for each match.

The OpenAI API classifies whether the discussion contains a relevant product update. Relevant threads receive a summary of the change, expected behavior, and support guidance. Google Sheets stores the mention, timestamp, permalink, and summary. Saved checkpoints and duplicate checks limit repeat processing.

Tools: Slack API, Google Apps Script, Google Sheets, OpenAI API.

## Data access request tracking

**Status: live.**

I built a shared case register so ownership and deadlines stayed visible when a request moved between teams.

| Before | After |
| --- | --- |
| Case context was spread across conversations, with ownership and deadlines tracked manually. Taking over a case required reconstructing its history. | Requests enter a central register with a unique ID, an owner, a due date, and a dedicated coordination thread. Status changes and reminders are recorded. |

### How I built it

I connected email intake and an internal web form to a Google Sheets case register. Apps Script creates case IDs, calculates due dates, and opens a Slack thread for each request. Start and resolve actions record the responsible person and timestamp, while scheduled checks send reminders for unowned or unresolved cases.

The workflow includes signed action links, state-transition checks, script locking, and duplicate-ingestion protection. The sheet holds the case record; Slack supports coordination. Case review and customer responses remain with people.

Tools: Google Apps Script, HTML Service, Google Sheets, Gmail, Slack API.

I worked with Support, Legal, and Data to agree the process and document the handoffs. Legal review remains part of the process before customer responses.

## Service credit conversion

**Status: live.**

I built a small calculator for transferring unused service hours between different hourly rates.

| Before | After |
| --- | --- |
| Agents calculated the value of unused hours, the new allocation, and any remaining balance by hand. | A web form returns the transferable hours, remaining credit, and original total value using the same calculation rules each time. |

### How I built it

I built an HTML interface backed by Google Apps Script. It accepts the original hourly rate, the new rate, and the hours to transfer. The calculator checks that inputs are positive, calculates the original value, converts it into whole hours at the new rate, and returns the residual balance. Monetary outputs use consistent rounding.

Tools: Google Apps Script, HTML.

## Outage coordination

**Status: live.**

I designed the support team's outage procedure and built the automation for incident intake, notifications, and resolution updates.

| Before | After |
| --- | --- |
| Incident announcements were written and posted separately. Agents could miss updates, and resolution communication varied between incidents. | One submission creates a tracked outage, sends channel updates and direct notifications, and provides a consistent resolution process. |

### How I built it

A Slack workflow writes intake data to a staging sheet. Apps Script validates the entry, normalizes timestamps to UTC, generates an outage ID, and saves the main record in Google Sheets.

The Slack API posts detailed instructions and audience-specific summaries, then sends direct notifications in batches. A web form records resolution details, updates the case, and sends the closing notifications. Duplicate resolution attempts are blocked.

The OpenAI API produces short summaries. Fallback logic allows the notification workflow to continue if summary generation fails.

### Support process and Intercom

Alongside the Slack automation, I designed the steps the support team follows during an outage. I introduced Intercom tracker tickets to group affected conversations and support bulk closure. Tagging and routing rules send any later customer reply to the appropriate inbox for follow-up.

[Read about the Intercom workflow](../intercom-fin/README.md#incident-handling-in-intercom). Company-specific rules and configuration details are omitted.

Tools: Intercom, Slack Workflow Builder, Slack API, Google Sheets, Google Apps Script, HTML Service, OpenAI API.

## Emergency case handover

**Status: live.**

I built a handover workflow that waits through brief interruptions before reassigning an unavailable agent's work.

| Before | After |
| --- | --- |
| Another person had to notice the request, change the agent's availability, and reassign open work manually. Brief interruptions could trigger unnecessary redistribution. | The agent is marked unavailable immediately. After a configurable grace period, the system reassigns open work only if the agent is still unavailable. |

### How I built it

Zapier passes a Slack trigger to an Apps Script webhook. The script validates the request, skips duplicate triggers, and uses a mapping sheet to resolve the agent's Intercom identity and destination queues.

It sets the agent to Away and schedules a later availability check. If the agent has returned, the handover is skipped. Otherwise, open conversations and back-office tickets move to the mapped queues. The outcome is logged, with optional Slack confirmations.

Credentials are stored in Script Properties and excluded from logged payloads. A configuration switch can disable Intercom changes.

Tools: Slack, Zapier, Google Apps Script, Google Sheets, Intercom API, Slack API.

## Early outage signal detection

**Status: live.**

I built a monitor that flags possible incident patterns in Slack and asks available agents to review them.

| Before | After |
| --- | --- |
| Possible incident patterns depended on someone noticing similar reports and escalating them manually. | The automation flags possible signals and asks available agents to review them in the original Slack thread. |

### How I built it

A scheduled Apps Script reads new messages from a selected Slack channel. The OpenAI API classifies whether each message suggests an outage or a pattern of related issues.

For a flagged message, the script checks availability in Intercom, matches eligible agents to their Slack identities, and posts a thread reply mentioning them. Saved checkpoints limit repeat processing, and a lock prevents overlapping runs. Missing mappings are skipped.

The automation sends a notification for people to review. They decide whether the issue needs escalation.

Tools: Slack API, Google Apps Script, Google Sheets, OpenAI API, Intercom API.

## Knowledge base assistant

**Status: internal pilot.**

I built a Slack assistant so support staff could ask policy and workflow questions and check its guidance against the original articles.

| Before | After in the internal pilot |
| --- | --- |
| Agents searched articles manually or interrupted a colleague for guidance. Reviewing a case and finding the relevant documentation were separate tasks. | A Slack assistant returns step-by-step guidance with cited sources, supports follow-up questions, and can include referenced conversation or ticket context in configured channels. |

### How I built it

An Apps Script webhook receives questions from configured Slack channels. The OpenAI API expands the search query, and the system retrieves content from indexed internal articles, selected Confluence spaces, and public help articles. The answer uses that content with the Slack thread history and, where applicable, a referenced Intercom conversation or ticket.

The article index uses text chunks, scheduled refreshes, and change detection. Retrieval rules prioritize the current authoritative source when the same procedure appears in more than one system. Alias expansion helps match internal shorthand to the terms used in documentation. A separate reference lookup supports questions about conversation tags.

The response appears in the Slack thread with source links. Google Sheets records interactions, retrieval diagnostics, and feedback from reactions. Duplicate-message checks prevent repeated processing, and failed case lookups can fall back to a documentation-only answer.

Tools: Google Apps Script, Slack API, OpenAI API, Intercom API, Confluence API, Google Sheets.

The Slack version is in internal use with support staff, team leads, and onboarding colleagues. A wider rollout needs a more suitable hosted environment than the current pilot. The assistant provides guidance; it does not change cases or send customer responses.

### Reliability after launch

I noticed overlapping background jobs while the assistant was fetching full article content for its knowledge index. Execution history and sync metadata showed that another job could start while the previous batch was still running. I traced this to continuation triggers scheduled after a few seconds, while a batch could take several minutes.

I added a script-level lock so duplicate executions exit safely. I also added stale-trigger cleanup, reconciliation between the sheet and its progress metadata, and a manual stop control. These changes prevented overlapping processing and made progress tracking more reliable.

## Product team finder

**Status: pilot.**

I built a read-only Slack agent to help senior support staff identify the product team responsible for an issue.

| Before | After in the pilot |
| --- | --- |
| Finding the right owner meant searching several pages or asking colleagues. Similar issues could be routed differently depending on who handled them. | A Slack assistant checks the support ownership map and related evidence, then suggests the responsible product team and its designated Slack channel. It gives a confidence level and asks for clarification when the evidence is incomplete. |

### How I built it

I built a dedicated hosted Slack agent with the Cursor Agent SDK and a scoped, read-only Atlassian connection. Its instructions require it to check the ownership map first, follow the affected product flow, cite the source used for the recommendation, and avoid guessing when the available evidence is insufficient.

Follow-up questions stay in the same Slack thread. The assistant can read the approved ownership and documentation sources, but it cannot edit Atlassian content, submit reports, or route incidents automatically.

Tools: Cursor Agent SDK, Slack, Jira, Confluence.

Broader rollout and usage measurement are still in progress.

## Shift swap validation

**Status: working pilot.**

I separated shift-swap validation from a broader workforce portal so managers could test it while the larger product waited for suitable infrastructure.

| Before | After in the pilot |
| --- | --- |
| Managers checked requests manually against scheduling rules, updated schedules themselves, and followed up with both agents. | Requests enter a shared queue with rule checks and a schedule preview. A manager makes the final decision, and an accepted swap is applied through the scheduling API with a saved snapshot for recovery if part of the update fails. |

### How I built it

A Slack workflow records the request in Google Sheets. A domain-restricted Apps Script web app gives workforce managers a queue, history, search, rule results, and schedule previews.

The tool matches staff records across scheduling and communication systems, then checks requests against agreed eligibility, rest, availability, and scheduling rules. Managers review the results and make the final decision, including whether to accept a request that carries a warning. Internal policy details are omitted.

For an accepted request, the tool saves the existing schedules, applies the swap through the Assembled API, and restores the snapshot if the update fails. Both agents receive the decision by Slack direct message. Blocked requests remain visible in the manager queue instead of disappearing from the tool.

The new-staff eligibility check still needs reliable data before a wider rollout. Missing records need to remain unresolved checks, with a process to keep the data current. The broader agent self-service portal is outside this pilot.

Tools: Slack Workflow Builder, Google Sheets, Google Apps Script, HTML Service, Assembled API, Slack API.

## Public-data note

These are generalised descriptions. Customer information, private links, credentials, deployment settings, and company source code are omitted. Pilot behaviour and intended outcomes are identified separately from measured adoption.
