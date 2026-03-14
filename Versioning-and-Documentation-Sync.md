# Versioning and Documentation Sync

MailZen uses a strict version-sync rule between the app and its main repository manual.

## Required Sync Points

For a release, keep these aligned:

1. `src/EmailManage.App/EmailManage.App.csproj` `<Version>`
2. `Docs/MailZen_Architecture_and_User_Manual.md` document header
3. The visible UI version surfaced by `MainViewModel.AppVersion`

## Wiki Rule

The wiki should reflect the same active product behavior as the current app and main manual.

That means:

- when workflow changes, update the related wiki page
- when setup changes, update `Setup and Build`
- when user steps change, update `Inbox Review Workflow`
- when architecture changes, update `Architecture Overview`

## Documentation Tooling Notes

- Personal editor settings such as local `.vscode` Markdown export configuration are not part of the tracked MailZen software version.
- Generated HTML exports and working screenshot captures are documentation artifacts, not release metadata.
- If Mermaid HTML export behaves differently across machines, verify the local VS Code Markdown tooling separately from the MailZen app version.

## Current Version

- App version: `1.4.1`
- Main manual version: `1.4.1`
- Wiki content target: `1.4.1`

## Release Checklist

1. Update the app version in the project file
2. Update the main manual header
3. Verify the UI shows the same version
4. Update the wiki pages affected by the release
5. Publish and smoke test
6. Tag the release in git
