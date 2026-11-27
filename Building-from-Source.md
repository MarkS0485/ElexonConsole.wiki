# Building from Source

    dotnet build ElexonConsole.slnx -c Release

Open `ElexonConsole.slnx` in Visual Studio, or the folder in VS Code with the C# Dev Kit. Builds emit `ElexonConsole.xml` for IntelliSense.

## Windows installer
Install Inno Setup 6.3 or later, then from the repository root in PowerShell:

    .\installer\build.ps1 -Version 1.2.3

The setup executable is written to `artifacts/installer/`.

## CI
GitHub Actions builds and smoke-tests the CLI on Windows and Linux for pull requests and pushes to `main`. The installer workflow runs on `v*` tags or manual dispatch.

## Code layout
`Elexon/` client behind `IElexonApi` and hand-written DTOs; `Metrics/` pure calculations; `Data/` capture, index, tags, export; `UI/` feeds, panels, host and `UI/Screens/`.
