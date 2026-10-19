How ToneSnap behaves in common apps. Most apps have **not been verified yet**. Please help by testing an app you
use and filing an [app compatibility report](https://github.com/nhutruong-struct/struct-tonesnap/issues/new?template=app_compatibility.yml)
([issue #10](https://github.com/nhutruong-struct/struct-tonesnap/issues/10) tracks the table).

| App | Reads selection | Reads context | Apply | Notes |
|---|---|---|---|---|
| Slack (desktop) | ✓ UI Automation; indentation of multi-line text kept | ✓ surrounding text | ✓ | Message composer, tested 2026-10-08 |
| Google Docs (in Edge) | ✓ via clipboard | not yet verified | ✓ | Floating icon shows, tested 2026-10-08 |
| Microsoft Word | not yet verified | not yet verified | not yet verified | Apply pastes plain text, so formatting inside the selection is expected to be lost (not yet verified); a Word integration is planned ([#16](https://github.com/nhutruong-struct/struct-tonesnap/issues/16)) |
| Outlook | not yet verified | not yet verified | not yet verified | |
| Microsoft Teams | not yet verified | not yet verified | not yet verified | |
| Chrome (text boxes, rich editors) | not yet verified | not yet verified | not yet verified | |
| Edge | not yet verified | not yet verified | not yet verified | |
| PDF in Edge or Acrobat | not yet verified | not yet verified | Copy only expected (read-only) | |
| Notepad | not yet verified | not yet verified | not yet verified | Automated tests cover a standard Windows edit control; Notepad itself is not yet verified |

The source of truth is the compatibility table in
[docs/PLAN.md](https://github.com/nhutruong-struct/struct-tonesnap/blob/develop/docs/PLAN.md#compatibility-table-filled-during-phase-0).

## General behavior

- **Native Windows apps** usually expose their text through UI Automation: the selection, the text around it and
  whether the field is editable.
- **Electron and browser apps** vary. When the selection cannot be read directly, ToneSnap copies it with
  `Ctrl+C` and restores your clipboard.
- **Canvas-based editors** (Google Docs) draw their own text, so ToneSnap reads them through the clipboard and,
  for context, OCR.
- **Apply** pastes with `Ctrl+V`; it works when the app keeps the text selected while the popup is open.
