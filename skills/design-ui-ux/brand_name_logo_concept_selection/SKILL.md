# Brand Name and Logo Concept Selection

## Settle the name before the logo

- Work in this order and stop at each choice the user owns. Name first, then username and domain, then logo concepts, then lock the chosen logo as an exact asset, then its variations, the brand identity guideline and every application of it.

- Treat a request that bundles every stage as a sequence, not as one deliverable. Present the stage that needs a decision, name what comes next, and do not build later stages around a name or logo the user has not chosen.

- Offer a short list of names the user can judge quickly. Favour names that are short, easy to spell from hearing them, and built from words people actually search for when discovery matters, and say what each name rules in or out for the content model.

- Check the name against the model it has to carry. A name that sounds personal fits one person's story and fights an account that aggregates many people's stories, and a transactional word fights a personal point of view angle.

## Grade availability evidence honestly

- Report username and domain availability by evidence strength, never as a single available or taken verdict. Separate what a registry or platform actually confirmed from what is only indicated and from what could not be checked from outside.

- Treat a domain with no active DNS as unproven, not free. A registry lookup that returns not registered is stronger evidence, and a registrar check at purchase time is the deciding one.

- Treat a public profile page that says an account is not found as an indication, and a page that redirects to login or blocks automated checks as no evidence either way. Name those platforms as needing a check at registration instead of implying they are free.

- Apply the same grading to any scarce identifier you cannot query directly, such as a bank account number pattern. Say plainly that availability inside that system cannot be checked from outside, warn that the prettiest patterns are the least likely to still be free, and mix plainer fallbacks into any ranked list instead of presenting only prime patterns as likely available.

- Prepare a checked fallback handle before recommending a final name, and recommend the name with that fallback attached. Prefer a fallback that keeps the brand readable and aligns the username with the domain carrying the strongest unregistered evidence, and rank an underscore variant last because it is hard to say and easy to mistype, so a taken handle on the hardest platform changes the handle, not the whole brand.

## Explore distinct concepts, not variations

- Lock the visual constraints before generating anything. Agree the palette with a maximum colour count, the tone, and an object budget of one primary object unless the user asks for more, and hold every later round to those constraints.

- Write the concept list before generating images. Each option must differ in idea, form or type treatment, such as a typographic wordmark against a negative space symbol against an editorial masthead, and options that differ only in colour, alignment or decoration count as one concept.

- Generate and present options so each concept stays identifiable. Keep a stable number or code per concept across rounds, and when the user picks codes for development, vary only those concepts and keep their codes as the prefix.

- Inspect every generated image with `muse.read` before presenting it. Reject and regenerate any option whose concept has collapsed into a neighbour, whose colours drift outside the agreed palette, whose text is misspelled, or which carries more objects than the budget allows.

- Present the inspected options with one line each on the idea behind it, then stop for the user's pick. Describe only concepts the images actually show.

## Refine the winner, then build the guideline

- Produce lockup variations only after a concept is chosen. Icon only, text only, icon above centred text, icon left with left aligned text, icon right with right aligned text, monogram and one colour versions belong to the winner, not to the exploration round.

- Add depth without adding objects. A more three dimensional version of a clean mark keeps the same single object, palette and negative space, with light and material doing the work.

- Confirm the guideline format before building it. Ask or state whether it is a landscape presentation or a portrait document, and build the brand identity guideline around the chosen logo, palette and typography rather than presenting unchosen options inside it.

## Apply the chosen logo as an exact asset

- Lock the chosen logo file as the source of truth once the user picks a code. Record its path and code, and derive every later version from that file by editing it, never by regenerating or redrawing the mark from a new prompt, which silently changes the design the user approved.

- Compare each derived version against the locked file side by side before delivery. Reject any version whose shape, colours or lettering drifted, even when it looks similar at a glance.

- Verify transparency in the file itself, not from its filename. Check that the image carries a real alpha channel and view it on a dark and a light background, because a white box around the mark on a coloured slide, homepage or mockup is a failed delivery.

- Inventory every place the logo appears before editing, including cover and closing slides, merchandise and sticker mockups, the app homepage, the browser favicon, repository and hosting avatars, and documents. Search the deck and codebase for old logo filenames so no instance survives unseen.

- Check each rendered page and surface visually after replacing the logo, and report which instances you checked. When the user flags one missed instance, re-sweep the whole inventory instead of fixing only the one they spotted.

- Set guideline and application typography in the chosen font and confirm it rendered. A silent fallback to a default serif such as Times New Roman means the font was not embedded or loaded, and the page is not finished.

## Available connectors

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for building the guideline presentation and application mockups from brand templates.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for searching whether an account already exists under a candidate username.

- [Figma](/opt/hatch/connectors/figma/CONNECTOR.md) for keeping logo and guideline design files editable.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [ICANN Lookup](https://lookup.icann.org/) for registry level domain registration evidence. Carry the exact candidate domains into `browser.browse` and verify registration status there rather than inferring it from DNS.

## Alternatives for better results

- Offer a typographic only direction when symbol options keep coming back busy. A strong wordmark removes the object problem entirely and suits editorial or story led brands.

- Test the leading concepts at avatar size and in one colour before the user commits. A mark that survives both tests will survive merchandise, watermarks and print.

- Secure the chosen username on every platform and the matching domain in the same sitting, before announcing the brand anywhere.
