ToneSnap reads text from other apps, so it is strict about what leaves your PC.

## What is sent, and where

- Only the **selection**, the **text around it** (or OCR text from the screen), the **app name**, the tones, the
  target language and the mode, in one request to **the provider you chose**:
  `generativelanguage.googleapis.com` (Gemini), `api.groq.com` (Groq), `openrouter.ai` (OpenRouter) or
  `api.anthropic.com` (Claude).
- Besides the provider, ToneSnap contacts only **GitHub**, to check for and download updates
  (`github.com` and its asset hosts). Those requests carry the app's version and platform, nothing else: never
  your text, settings or keys. No other host is ever contacted.
- **No telemetry**, no account, no ToneSnap server. User text is never logged or written to disk.
- The current session is kept in memory only, until the next one replaces it.

## Masking sensitive data

With **Mask sensitive data** on (default), these values are replaced by placeholders such as `[EMAIL_1]`
before sending, and put back on your screen when the answer arrives:

| Masked | Examples |
|---|---|
| Your own terms (Settings → Privacy) | project names, client names |
| API keys and tokens | `sk-…`, `ghp_…`, `github_pat_…`, `xox…-`, `AKIA…`, `AIza…`, JWTs, long random strings |
| Links | `https://…` |
| Email addresses | |
| Card numbers | 13–19 digits that pass the Luhn check |
| Vietnamese citizen ID (CCCD) | exactly 12 digits |
| Phone numbers | Vietnamese (`+84` or leading `0`) and international (`+…`) |
| IPv4 addresses | |

The popup shows how many values were masked. **Apply** and **Copy** always use the restored text.

Turn on **Preview what will be sent** to see exactly what the request will contain (masked), including the target
language and mode, and send it only when you press **Send** or `Enter`.

## What is never read

- **Password fields**: refused before anything is read.
- **Blocked apps**: password managers by default; add your own in Settings. Nothing is read and the floating
  icon does not appear.

## Screenshots and OCR

When an app gives no surrounding text, ToneSnap can capture a small area around the selection and recognize it
with Windows' own OCR engine **on your PC**. The image is processed in memory and discarded; only the
recognized, masked text can be sent. Turn it off with **Context → Read the screen with OCR**.

## The clipboard

- Reading a selection with `Ctrl+C` (only when UI Automation cannot) and **Apply** both restore your previous
  clipboard afterwards.
- Text ToneSnap pastes for you is marked so it stays out of clipboard history and cloud clipboard sync.
- When ToneSnap has to copy your selection with `Ctrl+C`, that copy is made by the app itself and may appear in
  Windows clipboard history like any copy.

## Your API key

Stored only in Windows Credential Manager. See [[AI providers and API keys]]. The `.exe` uninstaller deletes the
keys when you tick **Delete the application data**.

## Free tiers

Free tiers usually allow the provider to use your content to improve its products. For confidential text, use
a paid plan, add your sensitive terms, and consider preview mode.

The full rules are in
[docs/specs/privacy.md](https://github.com/nhutruong-struct/struct-tonesnap/blob/develop/docs/specs/privacy.md).
Found a privacy problem? Please report it privately, see
[SECURITY.md](https://github.com/nhutruong-struct/struct-tonesnap/blob/develop/SECURITY.md).
