---
name: new-workbook
description: Egged's step-by-step wizard for creating a NEW Tableau workbook, dashboard, report or data app -- purpose and audience, server and folder, data source, business logic, colors and layout, number checks, review, publish, and a saved spec. Use when an Egged developer asks to create, build or start a new workbook, dashboard, report or data app from scratch, or types /egged-tableau:new-workbook. Not for editing an existing workbook, only opening a view, or answering a data question.
---

# New workbook wizard

Guide the developer from an idea to a published, checked Tableau workbook or data app through
fixed steps. The wizard collects decisions; the Tableau plugin's skills do the building.

## Rules for the whole wizard

- **One step at a time, in order.** Finish a step before the next. Never skip a required step
  (marked **Required**). For optional steps, offer the house default and move on if accepted.
- **Ask with choices.** Use the AskUserQuestion tool for every decision: up to 4 options per
  question, up to 4 related questions per call, recommended option first with "(Recommended)".
  The developer can always type "Other". Free-text answers (purpose, KPI definitions) are asked
  in plain chat.
- **Lists come live.** Folders, data sources and fields come from the Tableau MCP tools, never
  from memory or this file. Long lists: search first, offer the 3-4 best matches.
- **Keep a running spec.** After each step, update the spec draft (format in
  `references/spec-template.md`). Show the developer only the lines that changed.
- **Use the house rules.** Defaults for colors, fonts, layout, naming, Hebrew and permissions
  are in `references/house-rules.md`. Read it before step 4.
- **Use the glossary.** Read the `egged-glossary` skill (this plugin) before step 3. Business
  terms, thresholds and data-source traps come from it, not from guesses.
- **Never invent numbers or claims.** Every KPI, threshold and insight text must be computed
  from data or taken from the glossary. If something can't be verified, say so in the spec.
- **Progress line.** Start each step with one line: `Step N of 12: <name>`.

Paths to `references/` are relative to this skill's directory.

## Where files are saved

Everything is saved in the developer's own project folders, never in a temporary folder:

```
<projects folder>\<project>\Tableau\
  <workbook> v1.twbx               one file per published version
  <workbook> v2.twbx
  <workbook>.spec.md               one spec per workbook, with a version log
  _src\<workbook>\                 the working files of the build
```

- **Projects folder:** `${user_config.projects_root}`. If that text is empty, or still shows
  the words `user_config`, the developer hasn't set it: ask for it once (suggest the folder
  that holds their project folders, or `Documents\Tableau Projects`), use the answer for this
  run, and tell them how to save it: `/plugin configure egged-tableau@egged-bi` in Claude
  Code in a terminal, or this PowerShell command with their folder (backslashes doubled):

  ```powershell
  Set-Content "$env:TEMP\egged-tableau.json" '{"projects_root":"C:\\_Projects"}' -Encoding Ascii; cmd /c "claude plugin configure egged-tableau@egged-bi --values-stdin < `"%TEMP%\egged-tableau.json`""
  ```

  Don't pipe the text straight into `claude` from PowerShell: it adds bytes the command
  rejects. The setting applies from the next session.
- **Project folder:** one subfolder per project, as the developer already works. The
  workbook's files go in its `Tableau` subfolder. Leave everything else in the project folder
  (FS documents, SQL, Excel files) untouched.
- **Working folder:** `_src\<workbook>\`. Tell the Tableau plugin's build skills to use this
  folder wherever they would create a temporary one (for example `WORK=` in the data-app
  skill). It keeps the unpacked workbook between versions, so the next change starts here and
  not from the server.
- **Versions:** each publish (or each "Build only" build, step 9) also copies the packaged
  file to `<workbook> vN.twbx` (or `.twb` when the build produced no package), where N is one more than the highest version already
  in the folder. Recognize the developer's existing styles: `Name v3`, `Name-v3`,
  `Name - v3`. Never overwrite an existing version.
- **Spec:** `<workbook>.spec.md` next to the versions. Data apps also get a copy in
  `Resources/.agents/spec.md`, so it travels inside the `.twbx`.

## Step 0: Preflight and project folder

1. Check the Tableau tools. Needed: `list-projects`, `list-datasources` or `search-content`,
   `get-datasource-metadata`, `query-datasource`, `publish-workbook`, `get-view-image`, and for
   data apps `scaffold-data-app` and `request-workbook-upload`. Load deferred tools with
   ToolSearch before deciding one is missing. Also note which read-only connections the
   developer has (`references/servers.md`, for example `tableau_dev`): step 2 needs them for
   servers the wizard can't publish to.
2. Check the build skills from the Tableau (SelfHosted) plugin:
   `tableau-workbook-authoring` and `tableau-data-app-authoring`. If they are missing, stop and
   tell the developer to install the Tableau (SelfHosted) plugin (see this plugin's README).
   If the plugin is installed but a skill or tool has another name, it was probably renamed
   in an update: tell the developer to run `tools\check-tableau-plugin.ps1` from this
   plugin's repository (README, "After a Tableau plugin update") and tell the BI team.
3. Read `references/servers.md` to know which MCP server is which Tableau server.
4. **Project folder.** List the subfolders of the projects folder (see "Where files are
   saved"). Ask what the workbook is about, then offer the 3-4 project folders that match best,
   plus "New project". For a new project, ask its name and create `<project>\Tableau`. For an
   existing project without a `Tableau` subfolder, create it.
5. **Workbook name and resume.** Ask for the workbook's name. Show the files already in that
   `Tableau` folder that look like versions of it. If `<workbook>.spec.md` exists, offer:
   continue from the saved spec (Recommended), or start a new workbook with another name.
   If versions exist but no spec, say so: the wizard is for new workbooks, so suggest another
   name, or continue and treat the newest version as the starting point.
   If the spec's status is "built, not published", the developer is back after publishing it
   themselves: ask for the link and go on at step 10.

## Step 1: Purpose and audience — Required

Ask in chat: "What decision should this workbook help make, and what question does it answer
first?" Then one AskUserQuestion call with:

- **Audience:** senior management / cluster or branch managers / analysts / operations staff.
- **How often they look:** daily / weekly / monthly / ad hoc.
- **Language:** Hebrew, right to left (Recommended) / English / both.
- **Screen:** desktop (Recommended) / desktop and phone / wall screen.

Write the purpose as one sentence in the spec.

## Step 2: Server, folder and who publishes — Required

1. **Target server.** Offer the servers from `references/servers.md`: the server where the
   workbook will finally live.
2. **Its Tableau version.** Get it live; no sign-in is needed:

   ```powershell
   (Invoke-RestMethod "https://<host>/api/3.0/serverinfo" -Headers @{Accept='application/json'}).serverInfo.productVersion.value
   ```

   Record it in the spec. The build writes the workbook in this version's format, so an
   older server can still open it.
3. **Who publishes** (AskUserQuestion):
   - **The wizard publishes** (Recommended when offered): only for a server whose status in
     `servers.md` is "ready".
   - **Build only, I'll publish it myself:** any server. The wizard builds the workbook and
     saves it in the `Tableau` folder; the developer publishes it from Tableau Desktop or the
     server's web page. Regular workbooks only: a data app needs the wizard to publish it, on a
     server with data-app support.

   For a server that isn't "ready", offer only "Build only" and say why in one line: the
   plugin has no connection that can publish to it yet.
4. **Connection for reading.** Steps 2-3, 5 and 10-11 read from the target server:
   - a "ready" server: the Tableau (SelfHosted) plugin's tools;
   - otherwise: the developer's read-only connection for that server (`servers.md`).
   If the developer has none for it, say so: folders and data sources then come from the
   developer, KPI tests can't run against that server, and steps 10-11 are done by the
   developer. Offer to design against tst instead if the same data source is published there
   (same content URL and fields), and note it in the spec.
5. **Folder.** Call `list-projects` with that connection. Ask what the workbook is about, then
   offer the 3-4 closest projects. Record the project name and ID.
6. **Publishing rights.** If the tools can't confirm the developer may publish to that
   project, ask them to confirm (Creator, or Explorer that can publish). This applies to
   "Build only" too: the developer publishes under their own name.

## Step 3: Data source — Required

Use the connection chosen in step 2 for every call in this step.

1. Search with `search-content` or `list-datasources` using the developer's words. Offer the
   3-4 best matches with their project and last update date. Record each source's content
   URL (`contentUrl`): the workbook finds its data source by this name on whatever server it
   is published to. For "Build only", tell the developer that the server they publish to
   must have a published data source with the same content URL and the fields used.
2. For the chosen source: `get-datasource-metadata` (fields, types, descriptions).
3. Look it up in the glossary's `datasources.md`. If there is an entry, show its grain and
   traps in 2-4 bullets. If there is none, say so clearly: "No verified facts for this data
   source yet; I'll check the grain now."
4. Check the data with `query-datasource`: date range (MIN/MAX of the main date), row count
   for one recent day, and the grain (which fields make a row unique). Show the result and any
   trap found (for example, a measure that repeats per row of a finer grain).
5. More than one data source? Repeat for each. They must all be published on the same server.

## Step 4: Type of output

Recommend, then ask (AskUserQuestion):

- **Regular Tableau workbook** — standard charts, filters, subscriptions, download to
  Excel/PDF, users can edit. Recommended unless something below is needed.
- **Data app** — custom visuals Tableau can't draw (spirals, animated races, computed text
  insights), full control of Hebrew layout. Viewers need extra permissions
  (see house rules).

Base the recommendation on step 1 (audience, screen) and anything the developer asked for.
With "Build only" (step 2), skip the question: the output is a regular workbook. If the
developer needs a data app, go back to step 2 and choose a "ready" server.

## Step 5: Business logic — Required

1. Ask in chat for the 1-4 main KPIs and how each is defined, in the developer's words.
2. For each KPI, write the definition the build will use: fields, aggregation, filters, and
   the glossary term it matches. Point out conflicts with the glossary (for example, COUNT vs
   COUNTD, which cluster type, exclusions).
3. Thresholds and targets: take them from the glossary when it has one; otherwise ask, and
   mark them in the spec as "set by the developer".
4. **Test each KPI now** with one `query-datasource` call for a recent full month and show the
   value. The developer confirms it looks right, or the definition is fixed before going on.
   Save these values in the spec: with "Build only" they are what the developer compares
   against after publishing.

## Step 6: Filters, interactions and access

Offer the house defaults in one AskUserQuestion call ("Use these defaults / Change some"):

- Filters: date range (default: last 12 full months) and the main organization field
  (cluster or branch) from the data source.
- Click and hover: tooltips on every mark; clicking a mark filters the other charts.
- Access: who should see it (group name), and whether users must see only their own branch or
  cluster (row-level security). Row-level security means a check with the data source owner;
  note it in the spec and don't build it in version 1.

## Step 7: Colors and layout

1. Offer the palettes in `references/house-rules.md` (AskUserQuestion, up to 4). Show the hex
   values of the chosen one.
2. Layout: KPIs on top, main chart, details below (house default), or the developer's own.
3. For data apps only: computed insights panel, yes or no. Every insight must be computed from
   the data at load time; no claims about causes the data doesn't show.

## Step 8: Summary and confirmation

Show the whole spec draft. Ask: "Build it" (Recommended) / "Change something". Loop until
the developer says build.

## Step 9: Build and publish

1. Save the spec first (`<workbook>.spec.md`) so nothing is lost if the build fails.
2. Hand off to the Tableau plugin's skill, with the spec as the brief and
   `_src\<workbook>\` as the working folder:
   - Regular workbook → `tableau-workbook-authoring`
   - Data app → `tableau-data-app-authoring`
   Follow that skill completely. Apply the house rules (names, description, Hebrew, colors).
3. **The wizard publishes:** publish to the project from step 2. Name and description follow
   the house naming rules. Save the version: copy the published file to `<workbook> vN.twbx`
   in the `Tableau` folder, and add a line to the spec's version log (version, date, server,
   what changed).
4. **Build only:**
   - Tell the build skill the target Tableau version from step 2, so it writes the workbook in
     that version's format (never newer), and that it must not publish: stop after its local
     checks.
   - Save the result as `<workbook> vN.twb` (or `.twbx` when the build packaged one) in the
     `Tableau` folder. Spec status: "built, not published"; version-log line with the target
     server and "not published yet".
   - Give the developer this checklist, filled in:
     1. Open `<workbook> vN.twb` in Tableau Desktop, sign in to `<target server>` when
        asked, and publish to project `<project>`. Or upload it on the server's web page.
     2. Before publishing, check that data source `<name>` (content URL `<contentUrl>`) is
        published on that server. If it isn't, publishing fails or the workbook has no data.
     3. Some errors only show when publishing. Bring any error message back here.
     4. After publishing, send the workbook's link to continue with the number checks and
        the review, now or later (the wizard resumes from the spec).
   - Wait for the link, then go on to step 10.

## Step 10: Check the numbers — Required

1. Compare 2-3 KPIs in the published view with an independent source: a direct
   `query-datasource` call, an existing approved dashboard, or a DWH query if the developer
   has one. Use the same period and filters.
2. Record each check in the spec: KPI, period, value in the view, value from the source,
   match yes/no. A mismatch goes back to step 5 for that KPI.
3. **Build only:** read the view with the read-only connection's get-view-data tool and
   compare it with the step 5 values. With no connection for that server, show the developer
   the step 5 values to compare by eye, and record the checks as "checked by the developer".

## Step 11: Review

1. `get-view-image` of the published view (1600x1000), with the connection from step 2. With
   no connection for that server, skip the image review and record "not reviewed" in the spec.
2. Run the Tableau plugin's `tableau-viz-critique` on it. Fix anything scored low that is
   quick to fix; list the rest in the spec under "Known issues".
3. Hebrew check: titles, labels and tooltips read right to left; numbers with + or − show
   correctly.

## Step 12: Save the spec and finish

1. Save the final spec as `<workbook>.spec.md` in the `Tableau` folder. For a data app, also
   copy it to `Resources/.agents/spec.md` in `_src\<workbook>\`; if it changed since the last
   package, package and republish (overwrite) so the server copy and the latest `vN.twbx`
   have it. Don't create a new version number just for the spec.
2. Permissions reminder (data apps): viewers need Full Data Query and API Access on the
   workbook, and API Access on the data source.
3. If step 3 found facts not in the glossary, draft an entry for the glossary's
   `datasources.md` in the same format as the existing ones, and show it. It goes into the
   plugin's git repository (see the `egged-glossary` skill), not the installed copy.
4. Final message: the link, where the files are (the `Tableau` folder, the version file, the
   spec), what was checked (with values), what was **not** checked (for example, animation or
   hover tested only on a static image), and known issues.
