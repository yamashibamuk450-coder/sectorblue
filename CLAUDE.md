# CLAUDE.md

Guidance for AI assistants (and humans) working in the **sectorblue** repository.

## What this project is

**SECTOR BLUE** is a browser-based telemetry dashboard for a sports/racing
session (the UI labels suggest cycling/skating/pump-track style riding). It is a
**single self-contained HTML page** that talks over **Web Bluetooth (BLE)** to an
**M5Stack ATOM** microcontroller advertising as `SECTOR_BLUE_ATOM`, and renders
live speed, GPS track, and lap history in the browser.

There is **no build step, no backend, and no package manager**. Everything runs
client-side in the browser directly from static files. Third-party libraries
(Leaflet) are loaded from a CDN at runtime.

The UI text is primarily **Japanese** (e.g. "ATOMと接続", "Googleドライブに保存",
"ラップ履歴"). Preserve the existing language when editing UI strings.

## Repository layout

```
.
├── index.html        # Minimal placeholder landing page ("Welcome to Logview")
├── Logview001.html   # The actual SECTOR BLUE BLE dashboard (the real app)
└── Logview001        # Byte-for-byte identical copy of Logview001.html (no extension)
```

- **`Logview001.html`** is the main application and the file you almost always
  want to edit.
- **`Logview001`** (no extension) is an exact duplicate of `Logview001.html`.
  They are kept in sync historically — if you change one, mirror the change into
  the other so they stay identical, or note explicitly why they diverge.
- **`index.html`** is currently just a placeholder ("Logview" welcome page with a
  hard-coded timestamp) and is not wired to the dashboard.

## How the app works (`Logview001.html`)

The page is a stack of dark-themed "cards". Key pieces:

- **BLE connection** — `connectBLE()` requests a device filtered by name
  `SECTOR_BLUE_ATOM`, connects to the Nordic UART Service, and subscribes to
  characteristic notifications.
  - Service UUID: `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
  - Characteristic (notify) UUID: `6e400003-b5a3-f393-e0a9-e50e24dcca9e`
  - These are the standard **Nordic UART Service (NUS)** UUIDs. The `...0003`
    characteristic is the TX (notify) channel from the device to the browser.
- **Telemetry packet format** — each BLE notification is a UTF-8 string with
  pipe-delimited fields:
  ```
  SPD|LAT|LON|EVENT|LAP
  ```
  - `SPD` — speed (displayed as-is in the `#speed` element, km/h)
  - `LAT`, `LON` — GPS coordinates (parsed as floats; `0` means "no fix", skipped)
  - `EVENT` — one of `""` (none), `PUMP`, `GOOD`, `LAP`
  - `LAP` — current lap number (used when `EVENT === "LAP"`)
- **Map** — [Leaflet](https://leafletjs.com/) 1.9.4 (from unpkg CDN) with
  OpenStreetMap tiles. A red polyline (`track`) grows with each GPS point; the map
  pans to follow the rider. Initial view is centered on `[34.777, 137.915]`
  (Toyohashi, Aichi, Japan) at zoom 18.
- **Voice feedback** — `speak(t)` uses the Web Speech API
  (`SpeechSynthesisUtterance`). It auto-selects `en-US` when the text contains
  digits or `s`, otherwise `ja-JP`. Events trigger spoken cues ("Pump!", "Nice!",
  "Lap N").
- **Lap history** — `LAP` events prepend a row (lap number + wall-clock time) into
  `#lap-list`.
- **Save (stub)** — `saveToDrive()` is a **placeholder**. It only shows an alert;
  the actual Google Drive / Google Apps Script (GAS) integration referenced in the
  comment is not implemented in this file.

## Development workflow

There is no toolchain to install. To work on the app:

1. **Edit** `Logview001.html` (and mirror into `Logview001`).
2. **Preview locally.** Because the page uses **Web Bluetooth**, **Web Speech**,
   and CDN resources, serve it over `http://localhost` (or `https`) rather than
   opening via `file://`. Any static server works, e.g.:
   ```bash
   python3 -m http.server 8000
   # then open http://localhost:8000/Logview001.html
   ```
3. **Test BLE features** in a **Web Bluetooth–capable browser** (Chrome / Edge /
   Chromium-based) on a device with Bluetooth. Web Bluetooth is **not** supported
   in Safari or Firefox. Full end-to-end testing requires the physical
   `SECTOR_BLUE_ATOM` device broadcasting NUS notifications; without hardware you
   can only verify layout and non-BLE code paths.
4. Web Bluetooth requires a **secure context** (`https://` or `localhost`) and a
   **user gesture** — the connection only starts from the button click.

### Testing / linting

There is currently **no test suite, linter, or CI configuration** in the repo.
When adding tooling, keep the zero-build, static-hosting nature of the project in
mind unless the user explicitly wants to introduce a build pipeline.

## Conventions & guidance for edits

- **Keep it dependency-light and build-free.** The project intentionally ships as
  plain static HTML with inline `<style>`/`<script>` and CDN libraries. Don't
  introduce a bundler, framework, or npm project unless explicitly requested.
- **Keep `Logview001` and `Logview001.html` identical** unless there's a stated
  reason to diverge.
- **Match the existing style**: inline styles on the dark card layout, Japanese UI
  strings, terse vanilla-JS (no framework), `async/await` for BLE calls.
- **Preserve the telemetry contract.** The `SPD|LAT|LON|EVENT|LAP` packet format
  and the NUS UUIDs are shared with the ATOM firmware (not in this repo). Changing
  them requires a corresponding firmware change.
- **Coordinates are latitude/longitude** in the order Leaflet expects
  (`[lat, lon]`); the packet delivers `LAT` then `LON`.

## Git & branching

- Default branch: `main`.
- Do development on the branch you were assigned for the task; commit with clear
  messages and push with `git push -u origin <branch>`.
- Do **not** open a pull request unless explicitly asked.
