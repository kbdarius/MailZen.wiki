# Advanced Tools

The `Advanced Tools` section remains available for export, analysis, and backtesting even though MailZen is now centered on `Inbox Review`.

## Mode A: Extract from Outlook

Use this when you want a scored CSV or XLSX generated directly from Outlook.

Typical uses:

- dataset inspection
- offline analysis
- score auditing
- one-off export runs outside the normal inbox review loop

Core options:

- select one or more accounts
- choose date range and folder options
- optionally include Sent Items and Deleted Items in the extract
- optionally include read inbox email
- optionally apply `MailZen:` categories during the run
- optionally save an XLSX workbook

## Mode B: Re-score Existing CSV

Use this when you already have an exported dataset and want MailZen to apply the current scoring logic again.

Typical uses:

- compare scoring changes
- validate a revised scoring rule
- backtest learning effects against a saved dataset

Core options:

- browse to an existing CSV
- validate the file
- optionally apply Outlook categories
- optionally save XLSX output

## Relationship to Inbox Review

- `Inbox Review` is the operational day-to-day workflow
- `Advanced Tools` is for analysis, export, and backtesting

Both use the same core scoring engine in `OutlookConnectorService.cs`.
