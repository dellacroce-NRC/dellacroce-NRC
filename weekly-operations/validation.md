# How I verified the workflow

[Back to the case study](README.md)

A dashboard can show the right number and still open the wrong records. I checked the destination of each action as well as the totals. The checks below come from different stages of the engagement.

## 1. Audit the Excel source

I identified worksheets by their task headers, retained the source sheet and row for each candidate and compared formula boundaries with the last populated task. I also checked date fields for misplaced text and looked for spreadsheet errors stored as plain strings.

For title matching, I normalized case, accents, punctuation and whitespace. Within each group, I compared nonblank owners, deadlines and statuses. I kept missing values separate from contradictory values. Repeated titles went to review because separate reporting periods can legitimately contain similar assignments.

## 2. Follow the links in Google Sheets

| Check | What I verified | Where |
| --- | --- | --- |
| Search | Tested owner and department filters together, a search with no results and direct links to master rows across six result pages. | Test copy |
| Team filters | Checked the criteria and counts of 35 filter views. Opened an overdue list in the browser to confirm its scope. | Operational workbook |
| Weekly priorities | Verified 27 links, including a cross-team priority that kept its original owner. | Operational workbook |
| Updates and reviews | Checked 210 destinations across the seven team views. Each action had to open the correct record and the appropriate fields for progress or review. | Operational workbook |
| Visibility | Reconciled the IDs in the team views and checked that management-only rows were excluded from these lists. | Operational workbook |

**Access boundary.** Filtering changes what a view displays. It does not provide row-level permissions to people who can open the workbook.

## 3. Test a change and its reversal

I ran the manual edit test in a separate copy. The same commitment ID was used throughout.

| Action | Observed result |
| --- | --- |
| Edit a next step in the register | The team view showed the new value. The change appeared in the event log and follow-up view. |
| Enter the same value again | No duplicate change appeared. |
| Restore the previous value | The restoration generated a second event. I checked the row against its starting state. |

This is why the history check matters. Restoring a value returns the row to its starting state while preserving the fact that two distinct changes occurred.

## 4. Separate AI assistance from automatic logging

I also tested a write and restoration through a Drive connection in a private copy. A connector can update a cell without triggering the same Apps Script behavior as a manual edit. The [assistant procedure](assistant/SKILL.md) checks those outcomes separately.

The final team-view review did not include a live write through the manager's assistant account. I make no claim of unattended operation, universal audit coverage or measured time savings.
