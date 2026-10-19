## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft Edge WebView2 Runtime. It is part of Windows 11 and most up-to-date Windows 10 PCs.
- An API key from one of the [[AI providers and API keys|supported providers]]. Gemini and Groq have free tiers.

## Install

1. Open the [latest release](https://github.com/nhutruong-struct/struct-tonesnap/releases/latest).
2. Download one of:
   - `ToneSnap_<version>_x64-setup.exe`: the normal installer (recommended);
   - `ToneSnap_<version>_x64_en-US.msi`: for managed or silent deployment.
3. Run it. The installers are **not code-signed yet**, so Windows SmartScreen may show *"Windows protected your
   PC"*. If you downloaded the file from the release page above, choose **More info → Run anyway**.

### Check the download (optional)

Every release lists SHA-256 checksums in `SHA256SUMS.txt`, and each installer has a build provenance
attestation that proves GitHub Actions built it from this repository:

```
gh attestation verify ToneSnap_1.0.0_x64-setup.exe --repo nhutruong-struct/struct-tonesnap
```

Only download ToneSnap from this repository's Releases page.

## First run

ToneSnap lives in the system tray. On the first run, the **Settings** window opens because no API key is stored
yet:

1. In **AI connection**, choose a provider and paste its API key, then click **Save Key**. See
   [[AI providers and API keys]].
2. Optionally pick the tones, the explanation language and the trigger. See [[Settings]].
3. Click **Save Settings**. The window hides; ToneSnap keeps running in the tray.

Then select some text in any app and press `Ctrl+Alt+E`. See [[Using ToneSnap]].

To start ToneSnap automatically, tick **Start ToneSnap when I sign in to Windows** in Settings.

## Update

There is no auto-update yet. To be notified of new versions, click **Watch → Custom → Releases** on the
[repository](https://github.com/nhutruong-struct/struct-tonesnap). Install the new version over the old one;
your settings and keys are kept (they are stored outside the program folder).

## Uninstall

Quit ToneSnap from the tray (**right-click → Quit ToneSnap**), then remove it from **Windows Settings → Apps →
Installed apps**.

Uninstalling may leave two things behind, which you can remove by hand:

- the settings file: `%APPDATA%\com.tonesnap.app\settings.json`;
- your API keys, in **Credential Manager → Windows Credentials**, under the name `ToneSnap`.

## Build from source

See [Getting started](https://github.com/nhutruong-struct/struct-tonesnap#getting-started) in the README (Rust,
Node.js 20+, pnpm, then `pwsh -File dev.ps1` or `pnpm tauri build`).
