# Troubleshooting and Logs

## Common Issues

### Outlook Disconnected

- Restart Outlook first
- Relaunch or reconnect MailZen after Outlook is fully open

### AI Unavailable

- Confirm Ollama is installed
- Confirm the local Ollama service is running
- Confirm the required model has been pulled

### `Sync Review + Relearn` Reports Unresolved Items

- Confirm the reviewed emails ended up in either `Inbox` or `Deleted Items`
- MailZen now tries exact `EntryID` matches first and then falls back to normalized sender, subject, and received time
- If a message was moved to another folder, the current implementation does not treat that as a reliable keep or delete signal

### Categories Visible but Formatting Not Applied

- Some Outlook store types do not reliably support view `AutoFormatRules`
- Category tags can still be applied even if custom formatting is not

### Long Runs or Slow Outlook Operations

- Large inboxes and COM-heavy operations can take time
- Check diagnostics before assuming the run is stuck

## Logs

Use the Settings panel to open the log folder.

Primary files:

- `diagnostic.log`
- `crash.log`

These should be collected first when reporting issues or investigating failures.
