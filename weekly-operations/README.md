# AI-Assisted Executive Governance & Workflow Management System

> Modernizing management workflows with the tools a business already uses.

**Real-world paid consulting engagement** · Business process design · Workflow automation · Applied AI

I helped a management team coordinating work across seven departments turn fragmented Excel task lists into a structured governance system in Google Sheets, supported by ChatGPT.

The goal was not to build another project management platform. It was to make the client's existing tools work together: a shared operational register, executive dashboards, clear review rules and an AI assistant that can help maintain and query the system through natural language.

**My role:** Independent consultant — process analysis, information architecture, implementation, AI workflow design and technical validation.  
**Stack:** Excel, Python, Google Sheets, Google Apps Script, ChatGPT and a custom AI skill.

[System architecture](#system-architecture) · [AI-assisted workflow](#ai-assisted-workflow) · [Technical validation](validation.md)

## Business challenge

The team already tracked commitments, owners, deadlines, status and evidence. The difficulty was turning those records into reliable executive oversight across worksheets organized by period, person or workstream.

The client needed to connect broader objectives with operational commitments and weekly priorities, identify overdue work, surface blockers and distinguish a submitted delivery from a formally accepted one.

Another constraint shaped the engagement: the client was familiar with spreadsheets and already paid for a ChatGPT subscription. The project needed to make better use of that existing ecosystem rather than introduce another paid platform.

## Design decisions

Dedicated platforms such as Notion or ClickUp are viable alternatives for workflow management. In this engagement, the design prioritized familiarity with Google Sheets and the client's existing AI subscription, reducing the need for a new platform, migration and onboarding.

I separated the work into two complementary layers:

- **Operational governance:** a structured, shared source of truth for commitments, weekly milestones, reviews and executive reporting.
- **AI-assisted operation:** a reusable skill that translates natural-language requests into controlled spreadsheet queries and updates, while respecting the workflow's rules and human decisions.

The value lies in adapting the system to the organization — not in claiming that spreadsheets are universally better than dedicated workflow software.

## System architecture

The master register assigns a stable ID to each commitment. Objectives, weekly priorities, department views, management reporting and change history refer to those IDs rather than maintaining separate copies of the same work.

```mermaid
flowchart TD
    U["Managers and team members"] -->|"Natural-language requests"| A["ChatGPT + custom skill"]
    U -->|"Direct spreadsheet use"| V["Executive dashboard and department views"]
    A -->|"Find, propose, authorized update"| R["Google Sheets master register"]
    V <-->|"Open and review the same ID"| R
    R --> W["Objectives and weekly priorities"]
    R --> H["Change history"]
    H -.->|"Verify separately"| A
    R -.->|"Read back changes"| A
```

The spreadsheet remains the operational source of truth. ChatGPT assists users; it does not replace the record, its governance rules or the authority of the reviewer.

### From the original workbook to a shared system

![Workflow map comparing separate Excel lists and local summaries with a single master register, dashboard, team views, weekly priorities and change history](workflow.svg)

I audited the original Excel workbook with Python, comparing populated rows with formula ranges and flagging repeated titles for review. Some summary formulas stopped before the last populated row, while repeated titles could describe different assignments or legitimate recurring work. I retained source locations and flagged conflicts rather than automatically merging ambiguous records.

Those findings informed the stable-ID design and the links from executive indicators to the records behind them.

## A weekly governance review

| Management question | Implemented workflow |
| --- | --- |
| Which deadlines have slipped? | Open the filtered records behind the dashboard count, search by owner or department and navigate to the master row. |
| What should move forward this week? | Link weekly milestones to objectives and commitments without changing their final deadlines. |
| Who needs help? | Record progress, blockers, next steps and decisions needed from management. |
| Can we close this commitment? | Submit evidence, then record a separate acceptance or return decision by the designated reviewer. |
| What changed since the last review? | Retrieve changes by commitment ID, including tracked manual edits logged with Apps Script. |

Cross-team priorities reference the original commitment without duplicating it or changing its ownership.

## AI-assisted workflow

The client can work with the spreadsheet directly or use ChatGPT as a natural-language interface for routine management tasks. I developed a reusable, task-specific skill to give the assistant the system's operating rules: how to identify a commitment, interpret a request, propose or apply authorized changes and verify what happened.

For example, a manager might ask: **"Find the commitment discussed in today's meeting, record its updated next step and show what needs review."**

The intended workflow is:

1. **Identify:** locate the exact commitment and confirm its ID, title and current state.
2. **Interpret:** distinguish a progress update from a rescheduling, delivery or acceptance decision.
3. **Apply:** write only authorized input fields, preserving formulas, evidence and unrelated information.
4. **Verify:** read back the master record and its relevant view, then inspect the history separately.
5. **Report:** explain what changed and flag ambiguity, missing history or unresolved decisions.

A successful cell update does not necessarily mean an audit entry exists: connector-based writes can bypass manual Apps Script triggers. The skill explicitly separates these checks and does not invent missing events or approvals.

This is a human-in-the-loop AI workflow, not an unattended autonomous agent. Live changes require a connected spreadsheet tool and appropriate authorization.

**[Explore the public adaptation of the AI skill](assistant/SKILL.md)**

## Business value

- A common operational record for management and departmental coordination.
- Direct navigation from executive indicators to the underlying commitments.
- A workflow that distinguishes execution, evidence submission and acceptance.
- Natural-language assistance for routine work using the client's existing ChatGPT subscription.
- A design intended to limit additional software costs and adoption friction.
- A structured information model that can inform a future dedicated interface if requirements evolve.

These are design capabilities and intended business benefits, not quantified productivity, financial or adoption outcomes.

## Testing and validation

I verified 35 filter views, 27 weekly priority links and 210 update and review destinations across seven department views. In a separate test copy, I tested editing a next step, repeating the same value and restoring the original; the event log captured the two distinct changes.

I also tested connector-based updates separately from manual edit logging. The scope and limits of these checks are documented in the [technical validation record](validation.md).

## Limitations and next steps

- Filtered views improve navigation and visual separation; they do not enforce row-level access permissions.
- AI-assisted writes depend on available connectors, user authorization and verification. The final team-view review did not test live writes from the manager's assistant account.
- A dedicated interface could be evaluated if finer access controls or different operational requirements justify it. This is a potential next phase, not a claim of a deployed application.
- No measured time savings or organization-wide rollout outcomes are claimed.

## Confidentiality

This public case study describes a real client engagement. The diagram is an original architecture illustration, and the English skill is a public adaptation of my method. The client workbook, screenshots, internal instructions, scripts and business records remain private.
