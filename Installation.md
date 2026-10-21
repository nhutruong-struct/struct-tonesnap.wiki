## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft Edge WebView2 Runtime. It is part of Windows 11 and most up-to-date Windows 10 PCs.
- An API key from one of the [[AI providers and API keys|supported providers]]. Gemini and Groq have free tiers.

## Install

1. Open the [latest release](https://github.com/nhutruong-struct/struct-tonesnap/releases/latest), or click
   **Download for Windows** on the [website](https://nhutruong-struct.github.io/struct-tonesnap/).
2. Download one of:
   - `ToneSnap_<version>_x64-setup.exe`: the normal installer (recommended);
   - `ToneSnap_<version>_x64_en-US.msi`: for managed or silent deployment.
3. Run it. The installers are **not code-signed yet**, so Windows SmartScreen may show *"Windows protected your
   PC"*. If you downloaded the file from the release page above, choose **More info → Run anyway**.

### Check the download (optional)

Every release lists SHA-256 checksums in `SHA256SUMS.txt`, and each installer has a build provenance
attestation that proves GitHub Actions built it from this repository:

```
gh attestation verify ToneSnap_<version>_x64-setup.exe --repo nhutruong-struct/struct-tonesnap
```

Only download ToneSnap from this repository's Releases page.

## First run

ToneSnap lives in the system tray. On the first run, the **Settings** window opens because no API key is stored
yet:

1. In **AI connection**, choose a provider and paste its API key, then click **Save Key**. The **Get Key** button
   opens the provider's key page. See [[AI providers and API keys]].
2. Optionally pick the trigger, the target language and mode, and the tones. See [[Settings]].
3. Click **Save Settings**. The window hides; ToneSnap keeps running in the tray.

Then select some text in any app and click the icon that appears, or press `Ctrl+Alt+E`. See [[Using ToneSnap]].

To start ToneSnap automatically, tick **Start ToneSnap when I sign in to Windows** in Settings.

## Update

ToneSnap installs new versions from the GitHub releases by itself. A release build checks one minute after it
starts and then every six hours. Choose what happens in **Settings → Updates**:

- **Update automatically** (default): the new version is downloaded in the background and installed once ToneSnap is
  idle, meaning no popup or Settings window is open and none was used in the last two minutes. ToneSnap then
  restarts by itself.
- **Ask before updating**: ToneSnap only says that a new version exists, in the tray menu and in Settings, and installs
  it when you click **Update & Restart**.

**Check for Updates** in Settings looks right away, and **Update & Restart** (also in the tray menu) installs at
once in either mode. Your settings and API keys are kept. The signature of every update is verified before it is
installed, and an update request carries only the app's version and platform, never your text.

If you installed with the `.msi`, updates need administrator rights, so ToneSnap always asks first, whatever the
setting says.

Version 1.0.0 has no updater: install version 1.1.0 or later by hand once, over the old one.

## Uninstall

Quit ToneSnap from the tray (**right-click → Quit ToneSnap**), then remove it from **Windows Settings → Apps →
Installed apps**.

- The `.exe` uninstaller has a **Delete the application data** checkbox. Tick it to remove your settings, the
  WebView data and every API key in Credential Manager. Leave it unticked to keep the settings and keys for a
  later reinstall.
- The `.msi` uninstaller removes only the program. Remove what is left by hand:
  - the settings: `%APPDATA%\com.tonesnap.app`;
  - the WebView data: `%LOCALAPPDATA%\com.tonesnap.app`;
  - your API keys, in **Credential Manager → Windows Credentials**, under the name `ToneSnap`;
  - the "start with Windows" entry, if you turned it on: untick it in Settings before uninstalling.

## Build from source

See [Getting started](https://github.com/nhutruong-struct/struct-tonesnap#getting-started) in the README (Rust,
Node.js 20+, pnpm, then `pwsh -File dev.ps1` or `pnpm tauri build`).
