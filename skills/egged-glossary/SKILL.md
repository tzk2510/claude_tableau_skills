---
name: egged-glossary
description: Egged (אגד) business terminology and measurement rules for public-transport data -- trips, licensed trips (נסיעות רישוי), מטלות, open trips, Egged vs Ministry of Transport clusters, electronic control (בקרה אלקטרונית), כל נתון, אי ביצוע, fines, exclusions (החרגות), the incident log, and garage maintenance (תחזוקה: כניסות למוסך, ניודים, פקודות עבודה, חלפים, עלויות תחזוקה, ימים במוסך). Use whenever writing or reviewing SQL, Tableau calculations, field or datasource descriptions, dashboards or analysis on Egged DWH / Tableau data, or when a question uses these Hebrew terms.
---

# Egged glossary

Egged's business definitions, written for answering data questions correctly.

## Files

- `org_knowledge.md` -- the definitions themselves, in Hebrew. **Read it before using any of
  the terms above.** It is the single source of truth: edit this file, never a copy.
- `datasources.md` -- verified facts about specific Tableau datasources (grain, traps,
  code values) learned while documenting them.

## How to use

1. Read `org_knowledge.md` and apply its rules unless the user's question says otherwise.
2. Keep the two cluster types apart (אשכול אגד vs אשכול משרד התחבורה), and keep the two
   אי ביצוע definitions apart (בקרה אלקטרונית vs כל נתון) -- their thresholds differ.
3. When drafting Tableau field or datasource descriptions (for example with the
   `tdsx-describe-fields` skill), use these terms as the glossary source. Organization-wide
   rules belong in `org_knowledge.md`; a datasource description holds only facts about that
   datasource.
4. If you learn a new verified fact about a datasource, add it to `datasources.md`. If a
   definition here turns out wrong, tell the user before changing `org_knowledge.md`.

## The Tableau AI agent uses the same file

`org_knowledge.md` is also the agent's organization knowledge file (`ORG_PROMPT_FILE`,
supported on the agent's `main` branch). In Docker, mount it into the container:

```
-v <path>/org_knowledge.md:/app/backend/org_knowledge.md:ro -e ORG_PROMPT_FILE=org_knowledge.md
```

The agent reads it once at start: restart the container after editing. The file is sent with
every question, so keep it short and limited to what data questions need.

Source: מילון מושגים אגד ערוך.docx (SharePoint, itmanagement_newv1 > DWH&BI > מילון ארגוני).
