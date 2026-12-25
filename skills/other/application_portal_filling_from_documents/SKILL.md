# Application Portal Filling From Documents

## Reconcile the portal state with the document bundle

- Open every step of the portal before reporting its status, and record what each step itself shows as saved, uploaded, checked or still empty, together with the deadline and any fee already paid.

- Reconcile a warning banner, a redirect or a step that will not open against the step markers before calling a section incomplete. Report a contradiction between those signals as unverified and recheck the section itself rather than relaying one signal as the status.

- Inventory the document bundle the user supplied, such as a zip of forms and evidence, and map each file to the portal section and field it belongs to. Note drafts without signature or stamp, self made summaries standing in for official records, and scans that are absent from the bundle.

- Check what the portal already holds before telling the user to prepare a document the bundle lacks. A file missing from the bundle may already be uploaded.

## Inventory required fields before filling anything

- Walk each form first, or write the browser assignment to enumerate the required fields, required uploads and required links for every section before entering data. Portals routinely require values the bundle does not carry, such as an exact start date, a grade average, a work location, a category from a fixed list or a shared drive link.

- Build one missing list from that walk, grouped by section, covering values not in the bundle, ambiguous file mapping, links that do not exist yet and sections locked until an earlier entry saves. Ask for the whole list in one message instead of discovering blockers one form at a time.

- Offer to create any required link or folder from the bundle only with the user's approval of what will be uploaded and who can open the link. Never invent a value, an exact date or a link to get a form to save.

- Grant the browser task every mapped file it must upload, since the browser cannot read the workspace, and check the granted set against the mapping before starting. A section whose evidence files were not granted cannot be filled, however complete the mapping is.

## Fill, save and verify section by section

- Fill one section at a time from the mapped files, save it, and read back the saved state or step marker before moving on. Treat an unsaved form as work that may be lost when the session ends, and say so when pausing.

- Flag any place where the portal's fixed choices do not match the documents, such as a programme or institution name that differs from the diploma, and let the user choose the substitute rather than selecting the closest entry silently.

- Flag a document that does not meet the form's stated requirement, such as an unsigned draft or a summary where an official record is asked for, before uploading it as that evidence. Uploading it without the flag can lock in a weak submission.

- Stop at final submission and payment for the user's explicit decision unless they already gave it for that exact step. Saving drafts and uploading evidence is preparation, not submission.

## Report and pause cleanly

- Report a checklist of sections saved, sections blocked and the exact missing items that block them, with the deadline stated once. Never describe filling as underway for sections that cannot save yet.

- When the user pauses the work, stop asking for the missing items and leave a resume note in the reply itself, naming what is safely saved, what may be lost from unsaved forms, and the short list needed to continue.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the file to field mapping as a document beside the bundle when the application will resume across sessions, so the next session starts from the mapping and the missing list instead of remapping the bundle.
