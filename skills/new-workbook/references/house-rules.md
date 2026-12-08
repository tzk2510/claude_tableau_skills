# Egged house rules for Tableau

Defaults the wizard offers. **Status: draft (version 0.1).** Sections marked DRAFT still need
approval by the BI team; until then the wizard says "draft house rule" when it applies one.

## Colors — DRAFT

Egged's official brand palette is not set here yet. Until it is, offer these four:

| Palette | Use for | Colors |
|---|---|---|
| Tableau 10 (Recommended) | Categories (branches, clusters, vehicle types) | `#4e79a7` `#f28e2b` `#e15759` `#76b7b2` `#59a14f` `#edc948` `#b07aa1` `#ff9da7` `#9c755f` `#bab0ac` |
| Status | Good / warning / bad / no data | good `#59a14f`, warning `#f2b134`, bad `#e15759`, neutral `#bab0ac` |
| Single measure | One measure from low to high | Tableau "Blue" sequential; for "higher is worse", Tableau "Orange" |
| Dark (data apps) | Data apps with a dark theme | background `#0b0e1a`, text `#e8ebf5`, muted `#8a93b2`, accent `#ff4d6d`, amber `#f2b134`, teal `#1fa3a3` |

- At most 7 categories in one chart; group the rest as "אחר".
- Red means bad, green means good. Never use them for plain categories.
- Never use color as the only signal: add a label, an icon or a reference line.

## Fonts and text

- Regular workbooks: Tableau's default font (Tableau Book), titles 15-18 pt, body 9-11 pt.
- Data apps: `"Segoe UI", "Arial Hebrew", Arial, sans-serif`.
- Every chart has a title that says what it shows ("ניצולת לפי סניף, 12 חודשים אחרונים"),
  not a field name.

## Hebrew and right to left

- Default language for business users is Hebrew.
- Regular workbooks: align titles and text right; put filters on the right side.
- Data apps: `<html lang="he" dir="rtl">`; keep chart axes left to right; wrap numbers with a
  sign (+3, −2) in isolate marks (U+2066 … U+2069) so they don't flip.
- Months and weekdays in Hebrew (ינואר…, יום ראשון…). Dates as d בחודש yyyy, or dd/mm/yyyy.
- Percentages: 0 decimals for KPIs, 1 decimal only where differences are small.

## Layout

- Default: KPIs in one row on top (at most 4), the main chart below, details or a table last.
- Size: 1600 x 1000 fixed for desktop. Wall screen: 1920 x 1080. Phone: add a phone layout.
- Each KPI shows the value, the period, and the change against the previous period.
- A short "how to read this" line under each chart title when the chart is not a plain bar or
  line chart.

## Naming — DRAFT

- Workbook: `<subject> - <what it shows>`, for example `תחזוקה - ימים במוסך לפי מוסך`.
- No "test", "copy", "new", personal names or dates in names on prd.
- Every workbook and data source gets a description: purpose, data source, grain, owner.
- Calculated fields: Hebrew names that match glossary terms where one exists.

## Filters and interactions

- Default filters: date range (last 12 full months) and the main organization field.
- Exclude the current, incomplete month from trends, or mark it as partial.
- Tooltips on every mark, in the workbook's language, with the measure's full name.

## Permissions

- Viewers of a regular workbook: View on the workbook, and Connect on the data source.
- Viewers of a data app also need **Full Data Query** and **API Access** on the workbook,
  and **API Access** on the data source. Without them the app shows an error.
- Row-level security (users see only their own branch or cluster) is designed with the data
  source owner; the wizard records the need but doesn't build it.

## Before publishing to prd — DRAFT

- Built and approved on tst first.
- Numbers checked (wizard step 10) and recorded in the spec.
- Owner and support contact named in the description.
