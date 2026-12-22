# Weekly Operations Dashboard | Google Sheets & Excel

> The team sent the test results on Tuesday. On Wednesday, can the manager close the task?

The original Excel tracker already captured deadlines, owners and evidence. What took more work was figuring out **which items needed a management decision**. In the fictional example below, a note saying that both cartons passed a drop test could sit next to an “Assigned” status. Had anyone approved them?

I moved the workflow into Google Sheets and gave each commitment one ID. Teams can update their work in one register, and managers can see what is blocked, submitted or accepted across seven teams.

[**Open the Google Sheets demo**](https://docs.google.com/spreadsheets/d/1hwkshXkkijHic82eEU7sVx2OfuvQt4B0p5dERS4uoEI/edit?usp=sharing) · [Download the Excel demo](https://raw.githubusercontent.com/dellacroce-NRC/dellacroce-NRC/main/weekly-operations/Weekly-Operations.xlsx) · [Try a decision](#try-a-decision)

## Before and after

I rebuilt both views with fictional data for **Parcel & Pine**, a retailer preparing a product launch. The comparison shows the same two commitments at the same point in time. All figures are illustrative.

![Before and after. A late shipment needs a second carrier and a submitted carton test needs a reviewer.](before-after.png)

## What management sees

Of the **15 deliveries** that reached review, **10 were accepted**. Counting every submission as complete would hide five pending decisions. The dashboard keeps those five in a separate queue from the four overdue items.

![Executive dashboard for seven teams with four overdue commitments and five deliveries awaiting review](overview.png)

## What the team sees

Logistics can start the meeting with two specific questions.

- **PK-101 · Carrier capacity.** Can we approve a second carrier for 180 parcels before the backup quote expires on Thursday?
- **PK-102 · Carton sizes.** Can the reviewer accept both cartons, or does Alex need to run another test?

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

1. In Google Sheets, choose **File → Make a copy**, or open the downloaded Excel file. Select **PK-102** in **Overview → A19**. The review panel shows the owner, the test evidence and the next action.
2. In **Register**, find **PK-102** and change **Submitted** to **Accepted**. Record the acceptance date and reviewer in columns K and L.
3. Return to **Overview**. Pending reviews fall from **5 to 4**, accepted items rise from **10 to 11**, and the overdue count stays at **4**. The Logistics tab reflects the same decision.
4. Change the review date in **Overview → H4** to May 7, 2027. Logistics now shows the earlier quote comparison. The date selects a planning week and recalculates deadlines. Current statuses remain visible.

## Implementation

I used dropdowns for consistent status entries, `COUNTIFS` for team metrics, `INDEX` and `MATCH` for record lookups, and conditional formatting to flag exceptions. The workbook runs without macros or external connections.

The demo covers **35 commitments, 17 weekly milestones and seven team views**. Each team page shows five commitments and up to two weekly milestones. The full lists are in **Register** and **Weekly**. Updates are logged manually, and all sample tabs are visible to everyone who opens the file.
