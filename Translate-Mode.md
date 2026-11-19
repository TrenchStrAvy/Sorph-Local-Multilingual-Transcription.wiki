# 🌍 Translate Mode

Speak one language, get text in another. **Any of the 99 spoken languages into any other**, plus 16 that can only be written (Irish, Zulu, Xhosa, Igbo, …).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TrenchStrAvy/Sorph-Local-Multilingual-Transcription/images/translate-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/TrenchStrAvy/Sorph-Local-Multilingual-Transcription/images/translate-light.png" alt="Spanish to English in the dashboard" width="100%">
</picture>

## How it feels

1. Pick **Translate** in the dashboard and a pair: *Spanish → English*.
2. Hold <kbd>Right ⌥</kbd> and speak Spanish. Your own words appear as you say them, so you can see what's being heard.
3. Let go. They're replaced by the English.

In locked dictation each sentence is translated in the background while you keep talking, so the swap at the end is quick.

## Under the hood

| | |
|---|---|
| **Model** | Gemma 3 (4B), run by Sorph itself with llama.cpp. No Ollama, nothing to start |
| **Download** | 2.5 GB, the first time you switch Translate on (or `./install.sh --translate`) |
| **Speed** | 1–3 s per sentence |
| **Memory** | about 4 GB while on; released after 15 idle minutes or when you switch it off |
| **Needs** | macOS 13.3 or later |
| **Fallback** | M2M100 (490 MB): faster, rougher, 84 languages. Used without Gemma, or if Gemma fails |

> ℹ️ Small languages come out rougher than large ones.

## From the command line

```bash
.venv/bin/python flow.py --translate-to ar     # write Arabic (saved)
.venv/bin/python flow.py --translate-to off    # plain dictation again
```
