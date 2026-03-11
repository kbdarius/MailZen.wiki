# Inbox Review Workflow

This is the primary MailZen workflow in version `1.2.0`.

## Goal

MailZen categorizes inbox mail, the user reviews it in Outlook, and MailZen relearns from the final result.

## Step-by-Step

1. Open the `Inbox Review` tab.
2. Select exactly one Outlook account.
3. Choose the date range and whether read inbox email should be included.
4. Click `Categorize Inbox`.
5. Open Outlook and review the tagged inbox directly.
6. When finished, return to MailZen and click `Sync Review + Relearn`.
7. Run `Categorize Inbox` again when you want refreshed recommendations using the updated learning.

## Category Meanings

- `MailZen: Keep`: likely keep, but the user can still delete false keeps
- `MailZen: Review`: uncertain, user decides keep or delete
- `MailZen: Delete`: likely delete, but the user can still keep false deletes by leaving them in Inbox

## Best User Behavior

- Review mail in Outlook, not inside MailZen.
- Do not rely on manually changing categories as the teaching signal.
- The strongest feedback is the final location of the email after review.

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

The sync step currently matches reviewed messages using sender, normalized subject, and received time. Messages moved to folders other than `Inbox` or `Deleted Items` are reported but not learned from in the current version.
