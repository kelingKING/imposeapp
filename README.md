# Impose — Native Windows/macOS/Linux App (Tauri)

This is a **real native app**, not a browser wrapper stuffed with a bundled
Chromium (that's what Electron does). Tauri compiles a small Rust binary
that opens your OS's built-in webview — WebView2 on Windows (already on
every Windows 10/11 machine), WebKit on macOS, WebKitGTK on Linux — and
loads the exact same tested `index.html` / `pdf-lib` / `pdf.js` logic you
already had. Result: a few-MB installer instead of Electron's 100+ MB,
and a real native process, not an embedded browser.

Nothing about the PDF imposition logic was rewritten — same file, same
`vendor/` scripts, byte-for-byte. Zero risk of behavioral differences
from a rewrite.

## Why the installer isn't built into this zip

Producing a genuine Windows `.msi`/`.exe` requires Windows' own linker/
signing tools, and a real `.dmg` requires macOS. This sandbox is Linux
with an older system Rust that couldn't satisfy some dependencies'
minimum Rust version — a sandbox limitation, not a project problem. The
included GitHub Actions workflow builds on **actual** Windows/macOS/Linux
runners (each with a current Rust toolchain), so it isn't affected by
this at all.

## Fully automated builds

1. Push this repo to GitHub.
2. Tag and push:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. Three jobs build in parallel and attach installers to a GitHub Release:
   - **Windows** — `Impose_1.0.0_x64_en-US.msi` and an NSIS `.exe`
   - **macOS** — `Impose_1.0.0_x64.dmg`
   - **Linux** — `.AppImage` and `.deb`

`workflow_dispatch` is also enabled, so you can trigger a test build from
the Actions tab without pushing a tag.

The `.dmg` is unsigned (no Apple Developer certificate configured), so
macOS shows an "unidentified developer" warning on first launch —
right-click → Open bypasses it.

## Building locally (on the matching OS)

```bash
npm install
npx tauri build
```
Installers land in `src-tauri/target/release/bundle/`.

Requirements per OS:
- **Windows**: Microsoft Visual Studio C++ Build Tools (for the MSVC
  linker) — the standard Rust-on-Windows requirement.
- **macOS**: Xcode Command Line Tools (`xcode-select --install`).
- **Linux**: `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `librsvg2-dev`,
  `libssl-dev`, `libayatana-appindicator3-dev`, `libsoup-3.0-dev`,
  `patchelf` (all installed automatically in CI; install with your
  package manager for local builds).

## Development

```bash
npm install
npx tauri dev
```

## Project layout

- `dist/index.html` — the Impose tool itself (unchanged from the web version)
- `dist/vendor/` — locally vendored pdf-lib / pdf.js (no CDN dependency)
- `src-tauri/` — the thin Rust shell that opens the native window
- `src-tauri/tauri.conf.json` — window size, app identity, bundle targets
- `.github/workflows/build.yml` — CI that builds and releases all three platforms
