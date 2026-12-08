# Tableau servers

Update this file when a server's status changes. Last updated: 2026-12-08.

| Server | Tableau address | Version | Wizard publishes with | Read-only connection | Status |
|---|---|---|---|---|---|
| tst | `https://bi-tableau-test.egged.co.il` | 2026.3.2 | `TableauSelfHosted` (Tableau SelfHosted plugin, `https://bi-tableau-test.egged.co.il:3927/tableau-mcp`) | `tableau_tst` | ready |
| dev | `https://bi-tableau-dev.egged.co.il` | 2026.2.4 | none yet | `tableau_dev` | build only |
| prd | `https://bi-tableau.egged.co.il` | 2026.2.4 | none yet | `tableau_prd` | build only |

Versions were read on 2026-12-08 from each server's `/api/3.0/serverinfo`. The wizard reads
them again live in step 2.

## Status

- **ready:** a self-hosted Tableau MCP instance with publishing points at the server, and
  developers have it in Claude. The wizard can publish there, regular workbooks and data apps.
- **build only:** no MCP instance can publish to it yet. The wizard builds a regular workbook
  in the server's version format and saves it in the developer's `Tableau` folder; the
  developer publishes it. No data apps.

dev and prd are "build only" because of the connection, not the workbook: our MCP setup signs
each developer in with Tableau Server's OAuth, which needs the settings that come with
2026.3.2 (see the runbook). Data apps are tested only on 2026.3.2.

## Read-only connections

Some developers have stock Tableau MCP servers named `tableau_tst`, `tableau_dev` and
`tableau_prd`, which use a personal access token. They can list projects and data sources,
query data sources, and read view data and images, but can't publish. The wizard uses them
for servers it can't publish to (steps 2-3, 5, 10-11). A developer without one for the target
server gives the folder and data source names, and checks the numbers themselves.

## When dev or prd becomes ready

Follow "Adding dev and prd" in the runbook
(https://claude.ai/artifact/C8FF1DhYKVrxMQQBRX9mQ6), then update the row above with the MCP
server name and set the status to "ready".
