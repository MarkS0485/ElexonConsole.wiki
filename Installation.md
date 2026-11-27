# Installation

## Windows installer
Download `ElexonConsole-<version>-win-x64-Setup.exe` from the [Releases page](https://github.com/MarkS0485/ElexonConsole/releases), run it, then open **ElexonConsole** from the Start menu. Setup installs for the current user and includes the .NET runtime. See [[Verifying the Installer]].

## From source
Install the .NET 10 SDK and use a UTF-8 terminal of at least 200 columns by 50 rows (the layouts are designed for 240x65). Internet access to Elexon Insights is required.

    dotnet run -c Release --project ElexonConsole

Smoke tests (fetch once, print a static render, exit):

    dotnet run --project ElexonConsole -- --once
    dotnet run --project ElexonConsole -- --screen 2 --unit T_MOWEO-1
    dotnet run --project ElexonConsole -- --screen 4 --date 2026-11-25 --period 20 --size 240x65

On Windows, `run.cmd` opens a maximised Windows Terminal; `run.ps1 -Fullscreen` goes true full screen.
