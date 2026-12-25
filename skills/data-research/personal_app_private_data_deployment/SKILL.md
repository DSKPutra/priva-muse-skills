# Personal App Private Data Deployment

## Map surfaces and data before building

- List every surface the app will live on, such as a Muse Space, a standalone PWA or a hosted site, and name where each surface keeps its data.

- Establish whether the surfaces sync with each other or each keeps its own data. A version that keeps data locally per device opens empty until filled.

- Confirm whose data any existing records are and which account they belong to before moving them between surfaces. Records imported for one account are that account's data, never default or sample data for every visitor.

- Inventory the core views and features on each surface before editing, so later feature adds can be checked against what was already there.

## Keep personal records out of public assets

- Never ship the user's records inside a public package, whether as a seed file, a bundled dataset, a static JSON or CSV asset or a service worker precache entry. Anyone who opens that file's address can read it.

- Treat interface gating as presentation, not access control. Hiding records until a named account signs in does nothing while the underlying file is served to every visitor.

- Choose the data route before building the transfer. Use a private backend that checks the signed in account on the server before returning records, or deploy without the records and let the owner import them after signing in, or keep the records only in the surface that already holds them privately.

- Present that choice before deploying any version that carries personal records. Do not deploy a seeded version first and replace it after the exposure is noticed.

- Search the finished package before deploying for data files and for distinctive values from the user's records, including inside archives and offline caches. A clean interface over a package that still contains the records is not a clean deployment.

## Verify access the way a stranger would

- Open the deployed app signed out and confirm it starts empty, with no totals, categories or hints drawn from the owner's records.

- Request the addresses of any former data or seed files directly and confirm they return not found or an authorization refusal. Report that check when you report the deployment.

- Confirm through the owner's signed in session that the owner's records appear only there, through the chosen route. Check that another account or a guest session still starts empty.

- Say where the data lives and what does not sync in the delivery message, in one or two plain sentences, so an empty surface is expected rather than alarming.

## Keep every surface whole

- Apply each feature to every surface the user asked for, and report completion per surface. Do not call the work done while one surface is still catching up without saying so.

- Recheck the core views and existing content from your inventory on each surface after feature adds and redesigns, before reporting. A dashboard or tab that existed before the edit must still exist after it, and a new design that loses, scrambles or truncates content is a regression however good it looks.

- Finish setup end to end when the user tells you to finish it. Create the project, client or configuration in the signed in browser under the user's authorization instead of handing back owner steps, and stop only at a verification that only the owner can complete.

## Verify the live version is the version you built

- Treat a finished deployment status as a claim to verify, not as proof the user sees the new version. Open the production address fresh and compare it against the source or Muse version feature by feature, including title, logo and browser icon, before calling anything live or synced.

- Report parity per surface with the address you actually checked. When production still shows the older version, a deployment in progress, or a stale cached shell, say that plainly instead of reassuring the user that a stale page is only their view.

## Keep the first load light

- Budget the first load before adding catalogues, dashboards or media. Show a category or entry choice first and render only the selected slice, instead of loading and drawing every record, chart and card up front.

- Lazy load large datasets by category or page, defer heavy charts, video and infographics until their view opens, and keep the opening screen to the few things the user needs to start.

- Read the source flow when an app feels heavy and name the cause, such as rendering thousands of rows, uncompressed images, or a dashboard computing over the whole dataset on load. Fix that cause rather than only trimming visible widgets.

- Check speed and responsiveness on the production address after deploying, not only in the build environment, and say what you measured or observed.

## Available connectors

- [Vercel](/opt/hatch/connectors/vercel/CONNECTOR.md) for deploying and inspecting the hosted version and its returned URL.

- [Vercel amendment](~/workspace/custom-connectors/custom.vercel_team_scope_deploy/CONNECTOR.md) for team scope deployment refusals and dashboard identity verification during deployment.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use synthetic records for demos, screenshots and sample views, so showing the app never requires exposing the owner's data.

- Deploy to a preview address first when the host offers one, and run the signed out and data file checks there before the production deployment replaces a working version.

- Keep one surface as the single home for the data and treat the other as a viewer or a fresh start, when maintaining parity across surfaces costs more than it returns.
