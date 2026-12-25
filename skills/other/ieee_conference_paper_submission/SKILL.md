# IEEE Conference Paper Submission

## Plan the paper set before drafting

- Map the whole set first when one system or study becomes several papers. Give each paper one distinct question, contribution and evidence base, and name the umbrella paper that later papers can cite instead of repeating it.

- Reserve material when the same work will become a thesis or later study. State what each paper may disclose and what stays reserved, such as the main experiments, the strongest novelty claim or unpublished results, so early papers do not spend the later work.

- Write in neutral scientific language and remove product promotion, roadmap promises and sales claims. Describe the system by what it is and what it uses, and correct category errors before drafting around them.

- Keep a banned terms list from the user's corrections and sweep every paper for it before delivery. Apply each correction to the full set, including titles, tables, captions, references and file names, not only to the paper named in the correction.

- Never present invented measurements as test results. Label simulation, modelling assumptions and illustrative values as such, and tie every reported number to data, a reproducible run or a cited source.

## Settle titles, authors and evidence

- Put the system or project name at the front of the title when the user asks for that pattern. Keep titles unabbreviated, not overlong, and scientific enough to raise curiosity, preferring precise rarer wording over generic claims.

- Confirm the author list, affiliation and email for each paper separately, because an umbrella paper and derived papers may differ. After any author change, sweep the body for plural author references, disclosure statements and acknowledgements that no longer match.

- Enrich the evidence before polishing prose. Add comparison tables, test tables, graphs and diagrams that answer the paper question.

## Preflight the exact IEEE file

- Start from the venue template or the IEEE A4 two column template and verify the rendered PDF page by page. A document that is still one column, uses the wrong page size or falls back to a default look is not ready, however finished the text feels.

- Check margins and column gutter against the submission checker with headroom above the minimum, because rounding at the threshold fails uploads. Treat a checker error as a defect in every sibling paper built from the same source and fix the set, not one file.

- Justify the references and inspect them rendered, not only in the source. Check headings, captions, equations, tables and figures for overflow, overlap and unreadable scaling on every page.

- Deliver matching Word and PDF files for each paper, with tidy title based file names and few hyphens. When several papers go together, use one ordered folder per paper with both files and a readme that names the recommended venues.

- Reopen the final files after the last edit and confirm the title, authors, page count and format inside them. A renamed older export is a failed delivery.

## Report originality checks honestly

- Run plagiarism and human writing checks on the full text when the user asks, and report the tool, the date, the exact score and what text was checked for each paper.

- Name the checker accurately. A free web checker score is not a Turnitin score, and an overlap estimate against the user's own sources is not an institutional result.

- State plainly once that acceptance, a plagiarism ceiling and a human checker floor cannot be guaranteed. Then report the actual scores, including targets that remain unmet, instead of repeating the target as if it were the result.

- Improve weak scores by genuine rewriting, better structure and stronger original evidence. Never promise that a detector or reviewer outcome has been secured.

## Recommend only venues that can receive the paper

- Verify each recommended venue at the organiser or IEEE source before listing it. Confirm the IEEE status, the organiser, the submission deadline, the event date and place, the page limit and whether review is blind.

- Confirm submission is actually open and the portal accepts papers. Remove venues that are closed, erroring or unclear from the recommendation, and label any last choice venue as such with the reason.

- Give the complete bundle in the first recommendation for every venue, covering the call for papers website, the EDAS or EasyChair submission link, the deadline, the event date and the organiser. A list the user has to chase for links is unfinished.

- Rank by the user's stated priority, such as country or reputable campuses first, then by deadline and event date. Give one primary venue per paper plus alternatives, and warn against submitting the same paper to several venues at once.

- Choose the track or topic from the venue call for papers and the paper contribution, and say why that track fits. Do not leave the user to guess from a screenshot of the topic list.

- Flag a blind review conflict before preparing the file. A named manuscript does not go to a double blind venue, and an anonymous version needs the user's agreement when they asked for the named one.

- Close a submission by reporting the venue, track, paper identifier and status read back from the portal. Prepared, uploaded and confirmed in the portal are different states.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for source documents and shared paper bundles the user keeps there.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing manuscripts the user keeps as documents.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [EDAS](https://edas.info/) for conference submission portals and format checking. Carry the exact conference link and paper file into `browser.browse` and verify the portal state and checker result there.

- [EasyChair](https://easychair.org/) for conference submission portals. Carry the exact conference link and track into `browser.browse` and verify that submission is open there.

## Alternatives for better results

- Build one shared template and checking script for a paper set, then generate every paper from it. Format defects then get fixed once instead of paper by paper.

- Keep a venue shortlist with verified links and deadlines beside the paper set, and refresh it before each submission round. Stale venue data is what produces closed or erroring recommendations.
