# Tagging and Export


`t` opens a one-line note (Enter saves, Esc cancels; the display keeps refreshing). Each tag records local and UTC
time, settlement date and period, the note and a window (default 30 minutes before and after; `--before`, `--after`).

    ElexonConsole tags
    ElexonConsole export --tag <n|all> --out <dir> [--data <dir>]
    ElexonConsole export --from 2026-11-26T18:00:00Z --to 2026-11-26T19:00:00Z --out <dir>

Export re-downloads FREQ, BOALF, BOAV, FUELINST, INDO/ITSDO, DISEBSP, SYSWARN and LOLPDRM, writes raw JSON plus a flat
CSV per dataset, copies the capture lines fetched within the window plus 5 minutes, and writes `manifest.json` (tag,
note, window, datasets, endpoint URLs, record counts).
