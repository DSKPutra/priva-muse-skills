# Cloud Storage Quota Cleanup

## Audit the buckets before recommending a step

- Read the live account total, the quota it must reach, and the split across every bucket that shares the quota, such as files, photos and mail, and note the time you checked.

- Calculate the must free amount as the live total minus the target quota, and keep that number at the top of every plan and progress report.

- Record the date any service stops working or the quota is enforced, and what stops working, from the provider notice or account page rather than from memory.

- Treat a file listing from one bucket as evidence about that bucket only, since it cannot establish the shared account total.

- Recompute the whole plan whenever a fresh audit changes the total or the split. Restate the must free amount, each bucket ceiling, the cut still needed from the other buckets and the export size from the new figures before presenting any choice, and name which earlier figures they replace so an old export size or scope never carries into the decision.

## Test each route against the gap

- Calculate the ceiling of each bucket by asking what remains if that whole bucket were deleted, and say plainly when deleting it entirely still leaves the account over quota.

- Calculate what share of the dominant bucket must go if every other bucket were emptied, as a ceiling test, and show that percentage beside the plan. A share over 100 percent means the other buckets must also be cut.

- Name the saving a compression or conversion estimate must beat to close the gap alone before anyone checks the estimate, so the figure can be judged the moment it appears.

- Label a route as insufficient alone when its ceiling or its required share makes success implausible, even when the route is still worth doing as one part of the plan.

- Respect a decision not to subscribe by planning inside it, and present a paid plan again only when the arithmetic shows the chosen route cannot reach the quota, with that arithmetic attached.

## Handle compression and deletion safely

- Check a compression estimate without confirming the conversion, and verify on the provider page whether the conversion is permanent, applies to everything at once, or can be undone before recommending it.

- Never run a permanent conversion on the strength of an estimate check alone, and ask for a separate explicit decision once the estimate is known.

- Report a missing estimate as unknown when the provider shows no recovered space figure before the irreversible step. Judge that route on its bucket ceiling instead, and never present the check as an estimate that was read.

- Delete in named groups the user has approved, keep one copy of anything duplicated, and separate a move to trash from permanent deletion since trashed items may still count against the quota.

- Verify the new live total after each group and restate the remaining must free amount, so a small safe deletion never reads as more progress than it is.

## Back plan the export when data must leave

- Size the export from the amount that must leave the account, which is the must free amount plus headroom, and split that scope across buckets when emptying the dominant bucket alone still leaves the account over quota. State the amount to take from each bucket and the free external space needed before the user starts downloading.

- Estimate download time from the export size and a stated connection speed, and label the speed as measured or assumed.

- Work backwards from the enforcement date through download time, provider export preparation, trash retention and the time the quota takes to settle after a large deletion, and give the latest sensible start date.

- Confirm the exported copy opens and looks complete before deleting the cloud originals it replaces.

## Present the plan

- Lead with the must free amount, the bucket split and the route that can actually reach the quota, then list the smaller steps as parts of that route.

- End with the one decision or figure needed next, such as a compression estimate, external disk space, or approval of a named deletion group.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for listing and sizing the files in the Drive bucket and deleting approved groups there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google One storage](https://one.google.com/storage) for the live Google account total and bucket split. Carry the account identity into `browser.browse` and verify the total, quota and split there before planning.

- [Google Photos settings](https://photos.google.com/settings) for the storage saver conversion dialog. Carry the threshold an estimate must beat into `browser.browse` and verify whether the dialog shows any recovered space figure, without confirming the conversion.

- [Google Takeout](https://takeout.google.com/) for exporting Photos and other account data before deletion. Carry the export scope into `browser.browse` and verify the estimated archive size there.

## Alternatives for better results

- Ask the user how much free external space and what connection speed they have when either is unknown, since both set the export start date.

- Split a large export by year or album when one archive would be too big to download or verify comfortably, and delete each part only after its copy is checked.
