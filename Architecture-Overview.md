# Architecture Overview

MailZen uses a local-first WPF and MVVM architecture with Outlook COM integration and optional local AI support through Ollama.

## System Picture

```mermaid
graph TD
    U[User] --> UI[MailZen UI]
    UI --> VM[MainViewModel]
    VM --> OCS[OutlookConnectorService]
    VM --> LP[LearnedProfile]
    OCS --> O[Outlook]
    LP --> VM
```

## Main Components

- `MainWindow.xaml`: primary UI shell
- `MainViewModel.cs`: app orchestration, commands, status, and workflow state
- `OutlookConnectorService.cs`: Outlook COM access, inbox scanning, category application, dataset export, and scoring
- `LearningService.cs`: learned profile persistence helpers
- `LearnedProfile.cs`: keep and delete feedback model
- `InboxReviewSession.cs`: saved snapshot of the latest inbox review run
- `OllamaClient.cs` and `OllamaSetupService.cs`: optional local AI support
- `DiagnosticLogger.cs`: diagnostic and crash logging

## Current Runtime Shape

- The visible UI is centered on the `Inbox Review` tab.
- Advanced export and CSV re-score actions remain available inside the same tab.
- Settings are exposed through the global gear overlay.
- Outlook is the primary review surface, not MailZen itself.

## Data Flow

```mermaid
graph TD
    A[Select one account] --> B[Scan Inbox plus scoring context]
    B --> C[Score target Inbox emails]
    C --> D[Apply MailZen categories]
    D --> E[Review in Outlook]
    E --> F[Sync final Inbox or Deleted outcome]
    F --> G[Update learned profile]
```

1. MailZen connects to Outlook and enumerates stores.
2. The user selects one account and runs inbox categorization.
3. MailZen gathers read Inbox, Sent Items, and Deleted Items in the same range as scoring context.
4. MailZen scores inbox mail and applies `MailZen:` categories only to the target Inbox review set.
5. The user reviews mail directly in Outlook.
6. MailZen compares the saved review session with current `Inbox` and `Deleted Items`.
7. The learned profile is updated and future scoring adjusts accordingly.

## Local Storage

MailZen stores runtime data under `%LOCALAPPDATA%\\EmailManage`.

Important files:

- `accounts\\<accountKey>\\learned_profile.json`
- `accounts\\<accountKey>\\inbox_review_session.json`
- `diagnostic.log`
- `crash.log`
- `dataset_defaults.json`
- `window_state.json`

## Source of Truth

For the full architecture and file map, use the repository manual:

- `Docs/MailZen_Architecture_and_User_Manual.md`
