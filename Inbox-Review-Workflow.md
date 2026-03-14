# Inbox Review Workflow

This is the primary MailZen workflow in version `1.4.1`.

## Goal

MailZen categorizes inbox mail, the user reviews it in Outlook, and MailZen relearns from the final result.

## Visual Flow

```mermaid
sequenceDiagram
    participant U as User
    participant M as MailZen
    participant O as Outlook

    U->>M: Choose account and date range
    U->>M: Click Categorize Inbox
    M->>O: Score Inbox and apply categories
    U->>O: Review by MailZen category
    U->>O: Delete junk and leave wanted mail
    U->>M: Click Sync Review + Relearn
    M->>O: Check Inbox and Deleted Items
    M-->>U: Update learning summary
```

## Step-by-Step

1. Open the `Inbox Review` tab.
2. Select exactly one Outlook account.
3. Choose the date range and decide whether read Inbox email should also be tagged for review.
4. Click `Categorize Inbox`.
5. MailZen uses read Inbox, Sent Items, and Deleted Items in the same date range as scoring context, then tags the target Inbox emails.
6. Open Outlook and review the tagged inbox directly.
7. When finished, return to MailZen and click `Sync Review + Relearn`.
8. Run `Categorize Inbox` again when you want refreshed recommendations using the updated learning.

## Category Meanings

- `MailZen: Keep`: likely keep, but the user can still delete false keeps
- `MailZen: Review`: uncertain, user decides keep or delete
- `MailZen: Delete`: likely delete, but the user can still keep false deletes by leaving them in Inbox
- `MailZen: Temp`: transient/one-time emails (verification codes, shipping confirmations, device-auth notices). No manual action needed - MailZen auto-expires these as Delete after the configured TTL (default 48 h).

## Temp Email TTL

MailZen: Temp emails expire automatically. The TTL is set in **Settings > General** under "Temp Email Expiry". After that many hours, Sync Review + Relearn re-tags them as `MailZen: Delete`. The default is 48 hours.

## Best User Behavior

- Review mail in Outlook, not inside MailZen.
- Do not rely on manually changing categories as the teaching signal.
- The strongest feedback is the final location of the email after review.
- Leave the read-Inbox checkbox off when you want MailZen to tag only unread mail, but remember the app still uses read Inbox, Sent Items, and Deleted Items as scoring context for that run.

## What MailZen Learns From

- If the email is still in `Inbox`, MailZen treats that as `Keep`
- If the email is now in `Deleted Items`, MailZen treats that as `Delete`
- If the email was moved somewhere else, MailZen currently treats it as unresolved and does not guess

## Why This Works

This keeps the workflow Outlook-first:

- users review in the tool they already live in
- MailZen learns from the actual keep/delete outcome
- users do not need a second review surface or manual relabeling step

## Current Limitation

The sync step now tries exact `EntryID` matches first and then falls back to normalized sender, subject, and received time. Messages moved to folders other than `Inbox` or `Deleted Items` are still reported but not learned from in the current version.
