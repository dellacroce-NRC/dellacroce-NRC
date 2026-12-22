# Weekly Operations Dashboard | Google Sheets & Excel

> A team has submitted its work. Can management count it as complete?

In the sample review below, **15 items have reached the review stage and only 10 have been accepted**. Counting every submission as complete would put five decisions out of sight.

I built this tracking system to give managers a practical starting point for their weekly meeting. They can see where deadlines slipped, who needs a decision and what the team has already delivered. Each team works from the same underlying records.

[Download the Excel demo](https://raw.githubusercontent.com/dellacroce-NRC/dellacroce-NRC/main/weekly-operations/Weekly-Operations.xlsx) · [See a team view](#what-the-team-sees) · [Try a decision](#try-a-decision)

![Executive dashboard for seven teams with four overdue commitments and five deliveries awaiting review](overview.png)

## Business context

I started the project in **Excel** and moved it to **Google Sheets** so teams could update the same file. A key design question was how to keep a weekly priority connected to a longer commitment without creating a second task that someone would have to reconcile later.

For this public demo, I built a fictional retailer called **Parcel & Pine**. Seven teams are preparing a product launch. All names, dates, records and figures are illustrative. The workbook was built from scratch for the portfolio.

## What the team sees

Logistics has one overdue commitment and one delivery waiting for approval. Both need attention, but they call for different conversations.

| Commitment | What happened | Decision for the meeting |
| --- | --- | --- |
| **PK-101 · Carrier capacity** | Maya compared two quotes. The original deadline passed, and 180 parcels still need a carrier. | Can we approve the backup carrier before the quote expires on Thursday? |
| **PK-102 · Carton sizes** | Alex submitted the results of both drop tests. | Can the reviewer accept the cartons, or does Alex need to run another test? |

![Logistics dashboard showing the two weekly milestones, the original deadlines and the next action for each owner](logistics.png)

A new target of May 13 gives Maya a recovery plan. The original May 10 deadline stays visible. That distinction lets the team agree on a next step while keeping the delay in the weekly report.

## How I structured the workflow

- **One record per commitment.** A unique ID connects the owner, deadline, evidence and next action in the register to the executive dashboard and seven team views.
- **Weekly milestones.** One commitment can appear in several weekly reviews. The product team recruited testers last week and needs their reports this week. The starter kit is still due on May 28.
- **Separate delivery and acceptance.** A submitted item stays open until a reviewer accepts it. The dashboard separates the review queue from overdue execution work.
- **Decision history.** A dated log keeps the reason for a change alongside the supporting evidence. A manager can pick up where the last meeting ended.

<details>
<summary>View the weekly milestones and decision history</summary>

![Weekly milestones and final deadlines listed side by side](milestones.png)

![Dated updates from the carrier comparison through the request for approval](history.png)

</details>

## Try a decision

1. Open your own copy and select **PK-102** in **Overview → A19**. The review panel shows the owner, the test evidence and the next action.
2. In **Register**, find **PK-102** and change **Submitted** to **Accepted**. Record the acceptance date and reviewer in columns K and L.
3. Return to **Overview**. Pending reviews fall from **5 to 4**, accepted items rise from **10 to 11**, and the overdue count stays at **4**. The Logistics tab reflects the same decision.
4. Change the review date in **Overview → H4** to May 7, 2027. Logistics now shows the earlier quote comparison. The date selects a planning week and recalculates deadlines. Current statuses remain visible.

## Implementation

I used dropdowns for consistent status entries, `COUNTIFS` for team metrics, `INDEX` and `MATCH` for record lookups, and conditional formatting to flag exceptions. The workbook runs without macros or external connections.

The demo covers **35 commitments, 17 weekly milestones and seven team views**. Each team page shows five commitments and up to two weekly milestones. The full lists are in **Register** and **Weekly**. Updates are logged manually, and all sample tabs are visible to everyone who opens the file.
