## Error messages in the popup

| Message | What to do |
|---|---|
| **No API key yet** | Open Settings → AI connection, paste the key for the chosen provider and click **Save Key**. |
| **Invalid API key** | The provider rejected the key. Copy it again from the provider's console (no spaces) and save it. |
| **This key cannot use this model** | Your plan or key does not include this model. Choose another model, or check the provider's console. |
| **Model not found** | The model name is wrong or was retired. Pick one of the suggestions or check the provider's model list. |
| **Rate limited** | You hit the free tier's limit. Wait a few seconds and press `R`, or try later / another provider. |
| **The AI service is overloaded** | The provider is busy. Press `R` in a few minutes. |
| **The AI declined to process this text** | The model refused. Rephrase, or try another provider. |
| **The result was too long and got cut off** | Select a shorter passage. |
| **Connection error** | Check your internet connection. On a corporate network, make sure the provider's host is allowed (see [[AI providers and API keys]]). |

Errors with *Open Settings* take you straight to the right place. `R` retries.

## Nothing happens when I press the hotkey

- Is ToneSnap running? Look for its icon in the tray (it may be in the hidden icons, `^`).
- Is the trigger mode **Off**? Check Settings → Popup trigger.
- Another app may own the shortcut. Settings shows a banner when the hotkey could not be registered; choose
  another combination. Some apps grab keys in a way Windows cannot detect; a different combination usually helps.
- Is the app in your **blocked apps**? A notice says so.

## "Nothing is selected"

The app did not expose a selection and the `Ctrl+C` fallback copied nothing. Make sure the text is really
selected (highlighted) and the app's window is in front, then trigger again. If it keeps happening in one app,
please file an [app compatibility report](https://github.com/nhutruong-struct/struct-tonesnap/issues/new?template=app_compatibility.yml).

## The versions are in the wrong language, or too free

Every version is written in the **target language** shown in the popup's options bar, whatever language you
selected. Switch it there (or set the default in **Settings → Language and tones**). If the wording drifts too
far from your text, switch the mode from **Rewrite** to **Translate**.

## Apply did not replace my text

- The app lost the selection when the popup opened. Select again, and use **Copy** then `Ctrl+V` as a workaround.
- If ToneSnap could not bring the app back, it says so and leaves the text on the clipboard: press `Ctrl+V`.
- In Word, Apply pastes plain text, so formatting inside the selection is expected to be lost (not yet verified).

## The floating icon does not appear

- The trigger mode must be **Icon** (the default).
- It only appears after a mouse selection, not in blocked apps, password fields or ToneSnap's own windows, and
  not when Windows reports that nothing is selected.

## The update failed

**Settings → Updates** shows what failed (checking, downloading or installing) and the error. A failed check is
tried again after 30 minutes; a failed download or install after six hours. Check your internet connection, and
on a corporate network allow `github.com`, `objects.githubusercontent.com` and `release-assets.githubusercontent.com`.
You can always install the new version by hand from the
[Releases page](https://github.com/nhutruong-struct/struct-tonesnap/releases); your settings and keys are kept.

## SmartScreen blocks the installer

The installers are not code-signed yet. If you downloaded the file from the official
[Releases page](https://github.com/nhutruong-struct/struct-tonesnap/releases), choose **More info → Run anyway**.
See [[Installation]] to verify the download.

## Settings opened with a warning

The settings file had a problem. ToneSnap kept what it could and reset the rest; review the values and click
**Save Settings**. A damaged file is kept as `settings.broken.json` in `%APPDATA%\com.tonesnap.app\`.

## Still stuck?

Ask in [Discussions → Q&A](https://github.com/nhutruong-struct/struct-tonesnap/discussions/categories/q-a) or
open a [bug report](https://github.com/nhutruong-struct/struct-tonesnap/issues/new?template=bug_report.yml).
Never post your API key, and remove private text from screenshots.
