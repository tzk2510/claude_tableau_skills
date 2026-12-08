# Spec template

The wizard fills this in step by step and saves it as `<workbook>.spec.md` in the project's
`Tableau` folder, in step 9 and step 12. Keep the headings;
write "not decided" rather than leaving a section out. No passwords, tokens or personal data:
anyone who can download the workbook can read a data app's spec.

```markdown
# <Workbook name>

- **Status:** draft | built, not published | published | checked
- **Owner:** <name or team>
- **Last updated:** <yyyy-mm-dd>, by the new-workbook wizard version <plugin version>

## Purpose
<One sentence: the decision it supports and the first question it answers.>

- Audience: <...>
- How often: <...>
- Language: <Hebrew RTL | English | both>
- Screen: <desktop | desktop and phone | wall screen>

## Files
- Project folder: <projects folder>\<project>\Tableau
- Versions: <workbook> v1.twbx, v2.twbx, ...
- Working folder: _src\<workbook>\

## Where
- Server: <tst | dev | prd> (<Tableau address>), Tableau <version>
- Who publishes: <the wizard | build only, published by the developer>
- Read with: <TableauSelfHosted | tableau_dev | ... | none>
- Project: <name> (<project ID>)
- Output type: <regular workbook | data app>
- Published link: <URL, after publishing>

## Data sources
| Name | ID | Content URL | Grain | Date range | Traps |
|---|---|---|---|---|---|
| <...> | <LUID> | <contentUrl> | <one row per ...> | <from - to> | <for example, measure repeats per peak> |

## KPIs and business logic
| KPI | Definition (fields, aggregation, filters) | Glossary term | Threshold or target | Test value (period) |
|---|---|---|---|---|
| <...> | <...> | <...> | <value, source: glossary or developer> | <value (month yyyy)> |

## Filters, interactions and access
- Filters: <...>
- Click and hover: <...>
- Access: <group>; row-level security needed: <yes/no, details>

## Look
- Palette: <name and hex values>
- Layout: <...>
- Insights panel (data apps): <yes/no>

## Number checks (step 10)
| KPI | Period | In the view | From the source | Source used | Match |
|---|---|---|---|---|---|

## Review (step 11)
- Score and main findings: <...>
- Known issues: <...>
- Not checked: <for example, hover and animation in a real browser>

## Version log
| Version | Date | Server and project | What changed |
|---|---|---|---|
| v1 | <yyyy-mm-dd> | <tst / project name> | First version |

## Decisions
- <yyyy-mm-dd>: <decision and why>
```
