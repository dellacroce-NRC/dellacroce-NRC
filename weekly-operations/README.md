# From Excel task lists to a shared Google Sheets workflow

> When a manager clicks an overdue count, can they see exactly which tasks it includes, update the right one and check what changed?

I built that path for a management team coordinating work across **seven departments**. Starting from an existing Excel workbook, I audited the records, designed a master register in Google Sheets and connected the dashboard to the rows people actually edit. I also developed a reusable AI skill for finding commitments, preparing updates and checking the result of authorized changes.

**My role** · Independent consultant for process analysis, spreadsheet design, automation and testing  
**Tools** · Excel, Python, Google Sheets, Google Apps Script and AI assistant skills

[Follow a weekly review](#a-weekly-review-from-start-to-finish) · [Explore the AI workflow](#how-the-ai-assistant-fits-in) · [See what I tested](validation.md)

![Workflow map comparing separate Excel lists and their local summaries with the dashboard, seven team views, master register, weekly priorities and change history in Google Sheets](workflow.svg)

## What I found in Excel

The team already recorded assignment dates, commitments, owners, deadlines, status and evidence. The difficulty surfaced when management needed a reliable answer across worksheets organized by period, person or workstream.

I used Python to inspect the workbook, compare populated rows with formula ranges and flag repeated titles for review. Two findings shaped the design.

- **A total could look correct while leaving out work.** Some summary formulas stopped before the last populated row. Tasks below the cutoff were visible to the person maintaining the list but absent from that calculation.
- **A repeated title was ambiguous.** The same wording appeared across lists, sometimes with different owners, dates or statuses. It could describe an update, a recurring assignment or a separate obligation. I kept the source locations and flagged conflicts for review before consolidating records.

That is why I gave each commitment a stable ID and used it to connect the team views, weekly priorities and history. A manager can now follow a number on the dashboard back to the records behind it.

## A weekly review from start to finish

| During the meeting | What I built |
| --- | --- |
| **Which deadlines have slipped?** | The dashboard opens the corresponding filtered records. Search by owner, department or both, then follow the result to the exact row in the master register. |
| **What can we move forward this week?** | Team views put weekly priorities above the monthly summary and the task list. A weekly milestone links to its objective and underlying commitment, keeping the final deadline visible across weeks. |
| **Who needs help?** | The owner can record progress, the blocker, the next step and the specific decision needed from management. The team view reads those fields from the master row. |
| **Can we close this?** | The owner submits evidence. A separate review action opens the acceptance fields for that ID. The reviewer can accept the work or return it with a reason. Submitted work stays visible until the decision. |
| **What changed since last time?** | The follow-up view uses the same ID to retrieve changes, including rescheduled deadlines. Google Apps Script records tracked manual edits in an event log. |

One design choice mattered especially for cross-team work. A department could include a commitment in its weekly priorities even when another department owned it. Following that link opened the original record, preserving ownership and avoiding a second copy.

## How the AI assistant fits in

I designed a persistent skill around the same workflow a person uses. The assistant can locate a record, compare the request with its current state and propose specific field changes. When authorized to write, it checks the exact ID and title, updates only supported fields and reads the result back in both the register and the relevant view.

**A successful cell update and a complete history entry are two separate checks.** An automated write can bypass the manual edit trigger. The skill therefore checks the log separately and flags a missing entry for reconciliation. It also keeps the decision to accept a delivery with the designated reviewer.

[Read the public version of the assistant procedure](assistant/SKILL.md)

## What I verified

I checked **35 filter views, 27 weekly priority links and 210 update and review links** across the seven team views. In a separate test copy, I changed a next step, entered the same value again and restored the original. The log captured exactly two changes.

[See the test record](validation.md) for the scope of each check, including where spreadsheet filters stop and file permissions begin.

---

*This case study describes a client engagement. The diagram maps the workflow, and the English skill is a public adaptation of my method. The client workbook, screenshots, internal instructions, scripts and records remain private.*
