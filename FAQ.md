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

**Which languages can I use?**
The selection can be Vietnamese, English, Japanese or a mix. The versions are written in the target language you
choose in the popup: Vietnamese (default), English or Japanese. Other languages are not a goal.

**What is the difference between Translate and Rewrite?**
Translate stays close to the original: the same meaning, structure and sentence order. Rewrite writes it again
the way a native writer would, and may rephrase, reorder and fix mistakes. See [[Tones]].

**Why are there no explanations or lists of mistakes any more?**
They made every answer longer and slower, so since 1.1.0 each version is just the text.

**Will it answer my question if I select one?**
No. A selected question is translated or rewritten, never answered.

**Is it on macOS?**
Not yet; macOS support is planned ([issue #22](https://github.com/nhutruong-struct/struct-tonesnap/issues/22)).

**Why does Windows warn me when installing?**
The installers are not code-signed yet ([issue #25](https://github.com/nhutruong-struct/struct-tonesnap/issues/25)).
See [[Installation]].

**How do I update?**
ToneSnap updates itself from the GitHub releases. Choose automatic or ask-first in **Settings → Updates**, or
click **Check for Updates**. Version 1.0.0 had no updater, so install 1.1.0 or later by hand once. An `.msi`
install always asks before updating. See [[Installation]].

**Will updating erase my settings or keys?**
No. They are stored outside the program folder and the installer does not touch them.

**Why `Ctrl+Alt+E` and not `Ctrl+Alt+Space`?**
Claude desktop's Quick Entry uses `Ctrl+Alt+Space`. You can choose any combination in Settings.

**Does it work in Word, Outlook, Teams…?**
Slack and Google Docs are tested; many apps are not verified yet. See [[App compatibility]].

**How can I help?**
Test an app and report it, suggest ideas in Discussions, or send code. See [[Contributing]].
