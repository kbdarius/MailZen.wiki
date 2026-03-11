# Setup and Build

## User Prerequisites

- Windows
- Microsoft Outlook with at least one configured profile or store
- Outlook data stores accessible to the current Windows user
- For AI features, Ollama installed locally with the required model available

## First Run

1. Launch MailZen.
2. Wait for Outlook connection to complete.
3. Open the settings gear and verify connection and AI status.
4. If AI is not ready, use the setup controls in Settings.

## Local Build

Preferred shortcut:

```bat
MailZen.bat
```

Equivalent publish command:

```powershell
dotnet publish src/EmailManage.App/EmailManage.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o bin/Release/single-file
```

## Output

- The published single-file executable is copied to the repository root as `MailZen.exe`

## Important Local Storage Paths

- `%LOCALAPPDATA%\\EmailManage\\diagnostic.log`
- `%LOCALAPPDATA%\\EmailManage\\crash.log`
- `%LOCALAPPDATA%\\EmailManage\\dataset_defaults.json`
- `%LOCALAPPDATA%\\EmailManage\\window_state.json`
- `%LOCALAPPDATA%\\EmailManage\\accounts\\<accountKey>\\learned_profile.json`
- `%LOCALAPPDATA%\\EmailManage\\accounts\\<accountKey>\\inbox_review_session.json`
