Open Settings by left-clicking the tray icon (or **right-click → Settings…**). The window shows one section at a
time, chosen in the sidebar. Changes apply when you click **Save Settings**, except the interface language
preview, API keys (**Save Key** saves at once) and the update buttons. New settings apply from the next trigger.

| Section | Option | Default |
|---|---|---|
| Interface | Language: Automatic (follows Windows), Vietnamese, English | Automatic |
| Interface | Start ToneSnap when I sign in to Windows | Off |
| AI connection | Provider: Gemini, Groq, OpenRouter, Claude API | Gemini |
| AI connection | API key (one per provider) | none |
| AI connection | Model: free text with suggestions (Gemini, Groq, OpenRouter); Opus 5.5, Sonnet 5.5 or Haiku 4.5 (Claude) | `gemini-3.8-flash`, `openai/gpt-oss-20b`, `openai/gpt-oss-20b:free`, Opus 5.5 |
| AI connection | Effort (Claude, not Haiku): low, medium, high | Low |
| Popup trigger | Mode: Hotkey only, Icon, Off (Auto: coming soon) | Icon |
| Popup trigger | Hotkey | `Ctrl+Alt+E` |
| Language and tones | Default target language: Vietnamese, English, Japanese | Vietnamese |
| Language and tones | Default mode: Translate, Rewrite | Translate |
| Language and tones | Tones to show: Concise, Natural, Formal | all three |
| Context | Characters of context before and after the selection (0–3000) | 600 |
| Context | Read the screen with OCR when the app gives no context | On |
| Privacy | Mask sensitive data before sending | On |
| Privacy | My sensitive terms (one per line) | empty |
| Privacy | Preview what will be sent before sending | Off |
| Privacy | Blocked apps (one process name per line) | `keepass.exe`, `keepassxc.exe`, `1password.exe`, `bitwarden.exe`, `lastpass.exe` |
| Updates | Update automatically (when ToneSnap is idle) or Ask before updating | Update automatically |

The default target language and mode are only the starting point: the popup lets you change both for the
selection at hand, and that choice is not saved.

## Updates

The **Updates** section shows the running version and the status of the last check. **Check for Updates** looks
for a new version at once, and **Update & Restart** installs one that was found. See [[Installation]] for how
updating works.

## Where settings are stored

`%APPDATA%\com.tonesnap.app\settings.json`. API keys are not in this file (see [[AI providers and API keys]]),
and the "start when I sign in" choice is kept by Windows.

If the file is damaged, ToneSnap keeps the readable fields, resets the others to their defaults, moves a broken
file to `settings.broken.json`, and opens Settings with a warning until you save. Settings written by an older
version still load.

## Blocked apps

Use the executable name as Task Manager's **Details** tab shows it, e.g. `keepass.exe`. In a blocked app,
ToneSnap reads nothing and the floating icon does not appear. Changes apply without a restart.
