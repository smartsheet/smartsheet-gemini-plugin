---
name: smartsheet
description: |
  Work with Smartsheet through its MCP server — discover sheets, reports, and
  dashboards; read and analyze grid data; add, update, or delete rows and columns;
  build reports and dashboards; and generate charts from sheet data. Use when the
  user asks to "find my Smartsheet", "read this sheet", "update a row in Smartsheet",
  "add rows to my sheet", "search a sheet", "create a Smartsheet report", "build a
  Smartsheet dashboard", "chart my sheet data", "who is this sheet shared with",
  "show a cell's history", or references a smartsheet.com sheet/report/dashboard URL
  or ID. Always call get_resource_guide first. Do NOT use for Excel/.xlsx or CSV files, 
  Word or PDF documents, or non-Smartsheet data sources.
---

## Overview
Drives the Smartsheet MCP server to find Smartsheet assets, read and analyze sheet data,
safely modify rows and columns, and build reports, dashboards, sheets and charts.

## When to Use
- Finding or opening a sheet, report, or dashboard ("find my Q3 tracker")
- Reading, filtering, or summarizing grid data
- Adding, updating, or deleting rows or columns
- Creating a sheet, report, dashboard, workspace, or folder
- Searching within a sheet, reviewing cell history, or checking sharing
- Charting sheet data or adding a chart to a dashboard
- The user pastes a `smartsheet.com` link or a numeric sheet/report/dashboard ID

## When NOT to Use
- Excel (`.xlsx`/`.xlsm`) or CSV/TSV files → use **xlsx**
- Word documents, PDFs, or slide decks → use **docx** / **pdf** / **pptx**
- Non-Smartsheet data sources (Power BI, SharePoint lists, generic databases)

## Workflow

1. **Load the orchestration guide first.** Before calling any other Smartsheet
   tool in a session, call `get_resource_guide` with `intents` including
   `"smartsheet-intelligence"`. This returns the authoritative orchestration rules
   (tool sequencing, confirmation policy, output conventions). Follow them for the
   rest of the session.

2. **Load task-specific guides on demand.** When the user's request maps to a
   specific operation (for example risk detection, status reporting, workload
   analysis, data-quality audit, or bulk edits), call `get_resource_guide` again
   with the matching intent(s) in a single call before running those tools. Let the
   returned guide — not this file — dictate the exact steps.

3. **Locate the target asset.** Use `search` to find sheets, reports, dashboards,
   folders, or workspaces by name or content, or `browse_workspace` to explore a
   known workspace. If the user pasted a Smartsheet URL, pass it through as-is;
   never construct a URL from a numeric ID.

4. **Read before you analyze.** Load the relevant sheet data (per the guide's
   instructions) before drawing conclusions.

5. **Execute the task** following the loaded guide's procedure and output format.

## Output
- Plain business language; refer to each sheet/report/dashboard by its **exact
  name**, never a numeric ID.
- After a read: a short summary or a table.
- After a write: state exactly what changed and where, and share any permalink
  the tool returned.

## Guardrails
- **Always call `get_resource_guide` first in a session.**
- **Confirm before destructive, irreversible actions** — `delete_rows`,
  `delete_column`, `delete_discussion`, `delete_attachment` cannot be undone.
- **Never fabricate** sheet names, row values, IDs, or totals — report only what
  tools return; if a lookup is empty, say so.
- Respect batch limits; paginate large reads.