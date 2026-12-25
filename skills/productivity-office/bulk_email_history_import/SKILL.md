# Bulk Email History Import

## Fix the scope before building

- Confirm which connected accounts are in scope and how far back the import goes before choosing any default window. A short recent window is a scope decision, not an implementation detail.

- Restate the agreed scope in the first progress report, naming the account count and the history depth, so a mismatch surfaces before the build is delivered as finished.

- Treat a later request for long period views, such as yearly or multi year dashboards, as a signal to recheck whether the import depth still matches what the result needs.

## Chunk the work and checkpoint it

- Split the import into bounded chunks by account and period, such as one quarter at a time, and record each chunk as done, partial or not started.

- Save the checkpoint after every chunk so a stopped run resumes from the next unfinished chunk instead of restarting or silently skipping the remainder.

- Deduplicate across accounts and across repeated messages about the same event, and mark doubtful extractions for review instead of dropping or double counting them.

- Keep manually entered or edited records safe from later import passes, so resuming the import never overwrites the user's corrections.

## Handle provider limits honestly

- Read the actual limit error before describing the wait. A daily quota, a per minute rate limit and a short retry pause need different resume plans and different words to the user.

- Stop triggering the import once a daily quota is established, and never leave a frequent retry scheduler probing against it. Each probe spends the same shared budget that briefings, roundups and security alert checks need, so probing every half hour can starve time sensitive mail work for days while the import still does not move. Replace it with one probe after the quota can plausibly have reset, say plainly that the finish time depends on that reset rather than promising a short pause, then resume chunk by chunk only while reads succeed.

- Treat the import as the lowest priority user of a shared mail budget. Keep its chunks away from the windows where scheduled briefings and roundups run, leave headroom for them, and combine overlapping searches and read listings or metadata before full bodies so each chunk costs as little budget as possible.

- When the user asks to pull the data again, check the checkpoint and the last attempt first. If a daily quota was already established and no reset can plausibly have passed, do not re-trigger the import to look responsive. Report the last attempt time, the checklist and the next scheduled probe, and say plainly that triggering now would not move it. If a reset can plausibly have passed, run one bounded chunk as the probe.

- Answer status questions from the checkpoint or app state, never by spending mail budget on fresh searches just to report that nothing changed.

- Keep other work moving while the import waits, and do not let a blocked import block unrelated fixes the user asked for in the same session.

## Report progress without being asked

- Report progress as a done and not yet checklist by period, with the oldest month reached and the record count so far. Flag partly scanned periods explicitly, since a thin period whose scan stopped midway is not evidence that little happened then.

- Say the import is incomplete in every status update until every in scope account and period has been scanned. Never describe the app or dataset as finished while history is still missing.

- Close with a completeness confirmation only after the checklist shows every chunk done, and name any account or period that could not be read.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching and reading receipt and transaction mail across the connected accounts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a statement or export file import as a parallel route when mail quota makes the full history slow, and reconcile the two sources so nothing counts twice.

- Import the most recent period first so the result is usable early, while keeping the older history visibly marked as still loading.
