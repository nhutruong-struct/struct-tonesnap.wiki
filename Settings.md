Open Settings by left-clicking the tray icon (or **right-click → Settings…**). Changes apply when you click
**Save Settings**, except the interface language preview and API keys (**Save Key** saves at once). New
settings apply from the next trigger.

| Section | Option | Default |
|---|---|---|
| Interface | Language: Automatic (follows Windows), Vietnamese, English | Automatic |
| Interface | Start ToneSnap when I sign in to Windows | Off |
| AI connection | Provider: Gemini, Groq, OpenRouter, Claude API | Gemini |
| AI connection | API key (one per provider) | none |
| AI connection | Model: free text with suggestions (Gemini, Groq, OpenRouter); Opus 5.5, Sonnet 5.5 or Haiku 4.5 (Claude) | `gemini-3.8-flash`, `openai/gpt-oss-20b`, `openai/gpt-oss-20b:free`, Opus 5.5 |
| AI connection | Effort (Claude, not Haiku): low, medium, high | Low |
| Popup trigger | Mode: Hotkey, Icon, Off (Auto: coming soon) | Hotkey |
| Popup trigger | Hotkey | `Ctrl+Alt+E` |
| Tones to show | Minimal, Concise, Natural, Polite, Formal, Friendly | Minimal, Concise, Polite |
| Tones to show | Explanation language: Vietnamese, English, none | Vietnamese |
| Context | Characters of context before and after the selection (0–3000) | 600 |
| Context | Read the screen with OCR when the app gives no context | On |
| Privacy | Mask sensitive data before sending | On |
| Privacy | My sensitive terms (one per line) | empty |
| Privacy | Preview what will be sent before sending | Off |
| Privacy | Blocked apps (one process name per line) | `keepass.exe`, `keepassxc.exe`, `1password.exe`, `bitwarden.exe`, `lastpass.exe` |

## Where settings are stored

`%APPDATA%\com.tonesnap.app\settings.json`. API keys are not in this file (see [[AI providers and API keys]]),
and the "start when I sign in" choice is kept by Windows.

If the file is damaged, ToneSnap keeps the readable fields, resets the others to their defaults, moves a broken
file to `settings.broken.json`, and opens Settings with a warning until you save.

## Blocked apps

Use the executable name as Task Manager's **Details** tab shows it, e.g. `keepass.exe`. In a blocked app,
ToneSnap reads nothing and the floating icon does not appear. Changes apply without a restart.
