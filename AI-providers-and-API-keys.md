ToneSnap sends the (masked) text to an AI provider that **you** choose, with **your own** API key. There is no
ToneSnap server and no local model.

## Providers

| Provider | Cost | Default model | Get a key |
|---|---|---|---|
| **Google Gemini** (default) | Free tier with daily limits | `gemini-3.8-flash` | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| **Groq** | Free tier with daily limits | `openai/gpt-oss-20b` | [console.groq.com/keys](https://console.groq.com/keys) |
| **OpenRouter** | Free models (about 50 requests a day without credits) | `openai/gpt-oss-20b:free` | [openrouter.ai/keys](https://openrouter.ai/keys) |
| **Claude API** | Paid | Claude Opus 5.5, effort low (Sonnet 5.5 and Haiku 4.5 also offered) | [console.anthropic.com](https://console.anthropic.com/settings/keys) |

> **Free tiers and your data.** Free tiers usually allow the provider to use what you send to improve its
> products. ToneSnap masks sensitive values first (see [[Privacy]]), but if your text is confidential, use a paid
> plan. Settings shows this warning next to the key field.

Free-tier limits and model names change often, so for Gemini, Groq and OpenRouter the model is a combobox: type
any model name, or pick one of the suggestions. If a model stops working, pick another suggestion or check the
provider's model list. For Claude, choose Opus 5.5, Sonnet 5.5 or Haiku 4.5, and an effort level (not available
for Haiku).

Quality and speed of the free models on ToneSnap's prompt have **not been measured yet**
([issue #11](https://github.com/nhutruong-struct/struct-tonesnap/issues/11)).

## Add or change a key

1. Open Settings (left-click the tray icon).
2. Go to **AI connection** and choose the provider.
3. Click **Get Key** to open the provider's key page in your browser, then paste the key in the key field and
   click **Save Key**. The key is saved immediately, separately from *Save Settings*.
4. Click **Save Settings** if you also changed the provider or the model.

Each provider has its own key, so you can switch providers without typing a key again. With a key stored, the
field reads "Saved (enter a new key to replace it)"; click **Remove** to delete it.

## Where keys are stored

Only in **Windows Credential Manager** (service `ToneSnap`), never in the settings file, logs or anything sent
elsewhere. To see or remove them: **Control Panel → Credential Manager → Windows Credentials**. The `.exe`
uninstaller removes them too when you tick **Delete the application data** (see [[Installation]]).

## Corporate networks

Requests use the Windows TLS stack, so ToneSnap works behind TLS-inspecting proxies (Netskope, Zscaler…) when
the company's root certificate is installed in Windows. The hosts contacted are the chosen provider's:
`generativelanguage.googleapis.com`, `api.groq.com`, `openrouter.ai` or `api.anthropic.com`; and GitHub, for
updates only: `github.com`, `objects.githubusercontent.com` and `release-assets.githubusercontent.com`.
