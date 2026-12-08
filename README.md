# Tableau skills

Claude Code skills for Tableau work.

| Skill | What it does |
|---|---|
| `tableau-calc-master` | Write, debug, translate and optimize Tableau calculated fields (LODs, table calcs, sets, spatial). |
| `tableau-dashboard-blueprint` | Design a dashboard before building it: charts, layout, filters, colors, KPIs. |
| `viz-critique-pro` | Review and score a viz with a 7-domain rubric. |
| `tdsx-describe-fields` | Add field descriptions to a published datasource (download .tdsx, sample via VDS, inject, republish). |
| `egged-glossary` | Egged business terminology and measurement rules for DWH / Tableau data. |
| `new-workbook` | Egged's step-by-step wizard for creating a new workbook, dashboard or data app. |
| `tableau-data-app-preview` | Mock preview of a Tableau data app as a private Claude artifact, one tab per version, before publishing. From laviDrori0702/tableau-data-app-preview. |
| `doc-align` | Audit CLAUDE.md, wiki, memory and skill reference docs for stale, duplicate or misplaced facts; edits only approved fixes. From laviDrori0702/doc-align. |

## Install

Copy a skill folder into `~/.claude/skills/` (personal) or `<project>/.claude/skills/` (project):

```powershell
Copy-Item -Recurse skills\tableau-calc-master "$HOME\.claude\skills\"
```
