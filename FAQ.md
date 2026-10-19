**Is ToneSnap free?**
Yes, and open source under the MIT License. The AI provider may charge you: Gemini and Groq have free tiers,
OpenRouter has free models, and the Claude API is paid.

**Do I need an account?**
No ToneSnap account. You need an API key from one provider. See [[AI providers and API keys]].

**Does my text go to ToneSnap's servers?**
There are none. The text goes only to the provider you choose, with sensitive values masked. See [[Privacy]].

**Can it work offline or with a local model?**
No. A local model was tried and removed (it needed a GPU and a multi-gigabyte download), so ToneSnap always
uses a cloud provider.

**Which languages can I select?**
English (it is improved) and Vietnamese or mixed Vietnamese/English (it is translated into English). Other
languages are not a goal. Explanations are in Vietnamese or English.

**Will it answer my question if I select one?**
No. A selected question is rewritten, never answered.

**Is it on macOS?**
Not yet; macOS support is planned ([issue #22](https://github.com/nhutruong-struct/struct-tonesnap/issues/22)).

**Why does Windows warn me when installing?**
The installers are not code-signed yet ([issue #25](https://github.com/nhutruong-struct/struct-tonesnap/issues/25)).
See [[Installation]].

**How do I update?**
Install the new version from the Releases page; there is no auto-update yet
([issue #26](https://github.com/nhutruong-struct/struct-tonesnap/issues/26)).

**Why `Ctrl+Alt+E` and not `Ctrl+Alt+Space`?**
Claude desktop's Quick Entry uses `Ctrl+Alt+Space`. You can choose any combination in Settings.

**Does it work in Word, Outlook, Teams…?**
Slack and Google Docs are tested; many apps are not verified yet. See [[App compatibility]].

**How can I help?**
Test an app and report it, suggest ideas in Discussions, or send code. See [[Contributing]].
