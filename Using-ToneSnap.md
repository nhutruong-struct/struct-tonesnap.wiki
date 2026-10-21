## The basic flow

1. **Select** text in any app: a chat message, an email, a document, a web form.
2. **Trigger** ToneSnap: click the floating icon that appears next to the selection, or press `Ctrl+Alt+E`.
3. The **popup** opens next to the selection and the versions stream in, one row per tone.
4. **Apply** one: press its number (`1`–`9`) or click **Apply**. ToneSnap brings the original app back to the
   front and pastes the text over your selection. Your clipboard is restored afterwards.

If the field cannot be edited (for example a web page or a PDF), only **Copy** is offered and the number keys copy.

## Triggers

Choose the trigger in **Settings → Popup trigger**:

| Mode | What it does |
|---|---|
| **Icon** (default) | A small ToneSnap icon appears next to the pointer after you select text with the mouse; click it. The hotkey still works. |
| **Hotkey only** | Nothing appears by itself. Press the hotkey after selecting text. Default `Ctrl+Alt+E`. |
| **Off** | ToneSnap is paused, including the hotkey. |
| Auto | *Coming soon*: open the popup automatically after a selection ([issue #13](https://github.com/nhutruong-struct/struct-tonesnap/issues/13)). |

The floating icon never takes focus, so your selection stays. It hides when you click elsewhere, scroll, switch
windows, or after 6 seconds. It does not appear in blocked apps or password fields.

To change the hotkey, click the hotkey box in Settings and press a new combination (at least one modifier and
one key). Settings warns about combinations other apps are known to use, and shows an error if another app has
registered it. `Ctrl+Alt+Space` is avoided by default because Claude desktop's Quick Entry uses it;
`Ctrl+Alt+E` only shadows Word's euro-sign shortcut.

## The popup

- The header shows where the text came from ("Read directly" or "Via clipboard"), where the context came from
  (surrounding text, screen OCR, or none) and how many sensitive values were masked. A "Read-only – use Copy"
  chip appears when the field cannot be edited.
- Under it, the **options bar** has two switches: the **target language** (Vietnamese, English, Japanese) and the
  **mode** (Translate, Rewrite). The popup opens with the defaults from Settings. Choosing another value sends a
  new request at once and replaces the running one. The choice applies to this popup only; see [[Tones]] for what
  the modes do.
- One row per tone you chose, numbered, each with the new text. A row can be applied only once it is complete.
- The footer lists the keys. Once the answer is complete it shows the model and the timings (time to the first
  word, and in total).

### Keys

| Key | Effect |
|---|---|
| `1`–`9` | Apply that version (Copy when the field is read-only) |
| `Shift` + `1`–`9` | Copy that version |
| `R` | Ask again (a new request for the same text, with the language and mode on screen) |
| `Enter` | In preview mode: send |
| `Esc` | Close the popup |

The popup can be dragged by its header. Closing it in any way stops the request. Pressing the hotkey while the
popup is in front closes it, and so does switching to another app.

## Apply and Copy

- **Apply** pastes through the clipboard, then restores what you had on the clipboard. The pasted text is marked
  so it stays out of Windows clipboard history and cloud sync. The app must still have the text selected when it
  gets focus back; most do.
- If the original window cannot be brought back, the text is left on the clipboard and a notice asks you to press
  `Ctrl+V` yourself.
- **Copy** puts the text on the clipboard as a normal copy.

## How the text is read

ToneSnap first asks Windows UI Automation for the selection and the text around it (up to 600 characters before
and after, configurable). If the app does not expose its text, ToneSnap copies the selection with `Ctrl+C` and
restores your clipboard. If there is no surrounding text, it can read the screen around the selection with
Windows' own OCR, on the device, to give the model context. See [[Privacy]].

## Notices

| Notice | Meaning |
|---|---|
| Nothing is selected… | No selection was found. Select the text first, then trigger. |
| ToneSnap never reads password fields. | The focused field is a password box. |
| ToneSnap is turned off in *app* | The app is in your blocked apps list (Settings → Privacy). |
| Could not put the text back into the app… | Apply could not paste. The text is on your clipboard: press `Ctrl+V`. |
