# goldenfox-win-downloads

Public download mirror for the **Golden Fox** Windows build. The application source stays private; this repo carries the released installer and nothing else.

Golden Fox is its own browser, separate from Golden Falcon: it runs on the WebView2 runtime that ships with Windows 10 and 11.

## Downloads

Every build is on the [Releases](../../releases) page. The current one is the newest release at the top.

| Release | File | Notes |
| --- | --- | --- |
| 1.0.3 | `GoldenFox-1.0.3-win-x64.exe` | current, Windows 10/11 x64 |

Each release also carries the screenshots from its smoke test and the browser's `startup.log` from that run, so what the window looked like is part of the record.

## Installing

1. Download the `.exe`.
2. Windows SmartScreen will warn you because the file is not code-signed: choose "More info", then "Run anyway". On a work machine, Kaspersky may block it outright; that is the signature warning, not a detection.
3. Run it. It needs the WebView2 runtime, which Windows 10 and 11 already have; if it is missing, the installer will say so.

Windows 10 or 11, 64-bit only.
