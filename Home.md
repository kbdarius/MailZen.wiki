# MailZen Wiki

MailZen is a Windows WPF desktop app for Outlook cleanup using category-based Inbox Review, Outlook-side user review, and relearn from final outcomes.

Current documented product version: `1.4.0`

This wiki is the quick-start layer for the project. The detailed technical reference and user manual live in:

- `Docs/MailZen_Architecture_and_User_Manual.md`

## Start Here

- [[Inbox Review Workflow]]
- [[Architecture Overview]]
- [[Advanced Tools]]
- [[Setup and Build]]
- [[Troubleshooting and Logs]]
- [[Versioning and Documentation Sync]]

## Product Direction

MailZen is currently centered on a single visible workflow:

1. Categorize Inbox with `MailZen: Keep`, `MailZen: Review`, `MailZen: Delete`, and `MailZen: Temp` (for short-lived transient emails)
2. Use read Inbox, Sent Items, and Deleted Items in the same range as scoring context
3. Review directly in Outlook
4. Sync the final Outlook outcome back into MailZen
5. Re-run categorization with the updated learning

## End-to-End Flow

```mermaid
graph LR
    A[Categorize Inbox] --> B[Review in Outlook]
    B --> C[Delete true junk]
    B --> D[Leave wanted mail in Inbox]
    C --> E[Sync Review + Relearn]
    D --> E
    E --> F[MailZen updates learning]
    F --> G[Run Categorize Inbox again]
```

## Quick Notes

- Categories are review aids, not the final truth.
- The final truth is where the email ended up after user review.
- `Inbox` means the user kept it.
- `Deleted Items` means the user deleted it.
- Items moved somewhere else are treated as unresolved in the current implementation.
