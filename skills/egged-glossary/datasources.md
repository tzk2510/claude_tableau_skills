# Verified datasource facts

Facts checked against the data, per datasource. Add a section for each new datasource.

## בקרה אלקטרונית + מטלות

- **Where:** `bi-tableau-dev`, site Self-Service BI (`Self-ServiceBI`), project מקורות מידע.
  Published with descriptions as `Verified בקרה אלקטרונית + מטלות` on 2026-11-03.
- **Source:** one Oracle table, `SELF_SERV.SES_MOT_ELECTR_CTRL_KOL_NATUN_MATALOT` on `dwhprd`.
  Extract refreshes daily in the morning. Data from 2021-01-01.
- **Grain:** one row per trip per operating day. Key = TRIP_ID + START_DATE. Unique for
  licensed trips (179 duplicates in 40.5M rows); not unique in מטלה rows and in
  "נסיעות שלא ברישוי".
- **Counting trips:** there is no trip-count measure. Tell the agent explicitly to use
  COUNT of 'מזהה נסיעה' (not COUNTD). Without that rule the agent answered "how many
  מטלות" with no number (2026-11-04). October 2026 had 32,135 מטלות.
- **מטלה rows** (~4%, SCHEDULE_CONTROL_STATUS = מטלה): split exactly into
  SCHEDULE_EXECUTION_STATUS ריקה / מנהלתית / שרות. Deviation is always -1 and the actual
  departure time copies the planned time. Exclude from any performance measure.
  TRIP_ID is -1 on every מטלה row, so COUNTD of it returns 1. Company is filled only for
  שרות מטלות: ריקה has חברה = Unknown and מנהלתית has it empty. Filtering by company therefore
  keeps only שרות מטלות (October 2026: 32,135 in total, 2,722 with חברה = אגד, 375 דרך אגד).
  Pattern per מטלה type: שרות has every line field (Egged and MOT). ריקה has an Egged makat,
  line description and distance, but company, MOT cluster and line type are Unknown. מנהלתית has
  no line at all. Branch and Egged cluster are filled for all three. Cause (confirmed from the
  view SQL, 2026-11-05): the מטלות part of the view (from DWH.FACT_POST_PLAN_ACTIVITY_M) takes
  company, MOT cluster and line fields from DWH.DIM_TRAFFIC_ACTIVITY by activity id + date. Empty-run
  activities exist there with company Unknown; administrative activity ids are not there at all.
  Branch comes from DIM_OPERATIONAL_ORG by POST_PLAN_ORG_ID, so it is always filled. Company could be
  derived from branch/cluster instead. The datasource description's "no line, company or distance"
  is too broad.
- **Two definitions of a licensed trip (October 2026):** by the electronic control (status not
  מטלה / נסיעות שלא ברישוי) = 590,447; by כל נתון ('סטטוס נסיעה - כל נתון' in בוצעו עפ"י הרישוי or
  the two "ברישוי ללא זיהוי ביצוע" values) = 573,038. The gap: 12,030 trips the control counts but כל
  נתון marks "בוצעו ואינן מוכרות ברישוי", and 5,379 control trips with an empty כל נתון status.
  Decided 2026-11-05: the electronic-control definition is the default (written into the
  datasource description, with a warning not to filter by 'סטטוס נסיעה - כל נתון' or by
  'רישוי או מעבר לרישוי').
- **Open trips:** 'נסיעה פתוחה' = 1 (or the calc 'כמות נסיעות פתוחות', no status filter). October
  2026: 3,804 licensed open trips as of 2026-11-05, 4,022 as of 2026-11-22 (the table is updated
  after the month ends, so recheck before quoting a month). Of the 3,804, only 3,218 had status
  אי ביצוע (546 were תקין). Top branches in October 2026 (2026-11-22): מלחה י-ם 471, חולון 396,
  קריות 386, חוף הכרמל 312, תל אביב 293.
- **TOP filter trap (2026-11-22, proven against VDS):** a TOP filter on 'סניף' plus another filter on
  'סניף' with "context" (for example excluding Unknown) makes VDS rank over all data and return the
  wrong branches with correct counts. Without "context" on that second filter the result is right.
  The agent's prompt tells it to set context on filters next to TOP; org_knowledge.md now has a rule
  against filtering the ranked field, and the code fix was reported to Lavi. Working
  definition (user, 2026-11-05, provisional): any trip flagged as open. The agent filtered to אי ביצוע.
- **Lines:** a line = 'מקט 5 - אגד' (651 in October 2026). The agent counted מקט 6 (1,159).
- **"רישוי או מעבר לרישוי" is wrong for מטלות:** the calc checks KOL_NATUN_TRIP_STATUS_ID = 4, but
  in מטלה rows that column holds post_plan_status_id (a different code list), so מטלות land in 'רישוי'.
- **Exclusions:** EVENT_INDICATOR = 1 means an incident-log event approved for exclusion
  (confirmed by the user). All such trips have SCHEDULE_CONTROL_STATUS = תקין, so remove
  them from both numerator and denominator when computing אי ביצוע.
- **חריגות vs החרגות (user, 2026-11-26):** חריגות = licensed trips (status not מטלה / נסיעות שלא
  ברישוי) with SCHEDULE_CONTROL_STATUS other than תקין AND EVENT_INDICATOR = 0. החרגות = trips with
  EVENT_INDICATOR = 1. The agent confused the two words.
- **START_TIME_DEVIATION** is in minutes (verified against the status bands). Positive = late.
- **Times** (PLAN_START_TIME, ACT_START_TIME_MOT) are HHMM numbers; values above 2359 belong
  to the previous operating day.
- **COMPANY_ID:** 1 = אגד; 8 = דרך אגד. "עוטף  ירוש" (double space) is its old name, same company
  (confirmed by the user 2026-11-05). Licensed trips carry only the old name (October 2026: 40,999);
  שרות מטלות carry "דרך אגד". The agent did not know this and answered "no data for דרך אגד".
- **MAKAT:** 5 = line, 6 = line + direction, 8 = line + direction + variant. Egged's and the
  Ministry's 5-digit line codes can differ for the same line.
- **Open issues seen in the datasource:** "פילטר על תאריך נסיעה" depends on a parameter;
  COMPANY_ID is set as a measure; the two גודל רכב fields have identical values.

## תחזוקה - כניסות ופקודות עבודה

- **Where:** `bi-tableau-dev`, site Self-Service BI, LUID 48cfeaa6-7f08-4db4-b585-de140588719b, 92 fields.
  Description written by Amit (purpose, defaults, grain, joins, traps). Used by the dashboard
  "Dashboard AI assistant".
- **October 2026 (checked 2026-11-23 through the agent):** 14,004 entries without cancelled ones
  (the dashboard KPI shows 14,006); total maintenance cost 36,737,584 ש"ח (parts 25.86M, labor
  10.14M, outside work 0.74M).
- **No fluids rows:** 'חלף/נוזל' has only the value 'חלפים' (checked July 2025 – November 2026), so
  'עלות נוזלים' is always empty, although the description says fluids are separate. A question
  "by cost type" gets "no data" for fluids; 'סה"כ עלות' still works (it uses ZN).
- **'אשכול' is not only Egged clusters:** it also holds מרחב צפון, מרחב ירושלים, רכב חוץ and אגפים,
  so a breakdown by אשכול looks messy. 'מוסך מבצע' gives a clean breakdown.
- **Starter questions that answer well (2026-11-23):** entries by 'מוסך מבצע'; average days in
  garage of Egged vehicles by 'מוסך מבצע'; total maintenance cost by 'מוסך מבצע'.

## FACT_DAILY_SUM_VEHICLE (DWH)

- **Where:** `bi-tableau-test` (tableau-tst), LUID 76b9973b-fe48-4dbb-92a4-ba44eaf8025e,
  contentUrl `FACT_DAILY_SUM_VEHICLEDWH`. Used by the data apps Fleet Pressure Spiral and
  Fleet Utilization HE (project דוחות משאבי אנוש), built 2026-12-07.
- **Grain:** one row per day × branch ('סניףI') × vehicle type × peak (בוקר / ערב). 'מצבת'
  (VEHICLE_SUM) repeats in both peak rows, so SUM over a day counts the fleet twice: divide by 2
  for "buses per peak".
- **'מצבת' has a dimension role** but holds a number; SUM works in queries.
- **מצבת זמינה = מצבת − BUS_IN_GARAGE (שהייה במוסך).** Utilization = DRISHA ÷ מצבת זמינה. The
  datasource's רזרבה תפעולית rule is 110%, i.e. utilization above ~91% means no reserve.
- **Coverage (checked 2026-12-07):** 2023 to about 2025-12-08; 19–22 branches per month.
- **Reference numbers:** network utilization 82% in 2023, 80% in 2025; Sunday is the busiest
  weekday (89%), Saturday 37%.
