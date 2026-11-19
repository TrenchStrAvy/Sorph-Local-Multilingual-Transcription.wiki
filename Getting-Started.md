# 🚀 Getting Started

> **Needs:** macOS 13 or later (13.3 for Translate), Python 3.10 or later. Works on Intel and Apple Silicon.

## 1. Install

```bash
git clone https://github.com/TrenchStrAvy/Sorph-Local-Multilingual-Transcription.git sorph
cd sorph
./install.sh
```

The installer sets up a virtual environment, downloads the speech models, builds a **Sorph** app (so macOS privacy settings say "Sorph", not "Python"), puts **Sorph** in `/Applications` and Launchpad, and starts it at login. Running it again is safe.

| What | Size | When |
|---|---|---|
| Speech models, all 99 languages | 0.6 GB | at install |
| Python packages + translation runtime | ~0.2 GB | at install |
| Translation model (Gemma 3) | 2.5 GB | the first time you switch on **Translate** |

<details>
<summary><b>Installer options</b></summary>

| Flag | Effect |
|---|---|
| `--translate` | download the translation model now (for a Mac that will be offline) |
| `--no-translate` | never download it; Translate uses a smaller, rougher model |
| `--with-cleanup` | turn on the optional language-model cleanup pass |
| `--model NAME` | pre-download another Whisper model (`tiny.en`, `medium.en`) |
| `--no-service` | set up only; run `flow.py` from a terminal yourself |

</details>

## 2. Grant three permissions (once)

In **System Settings → Privacy & Security**, allow **Sorph**:

| Permission | Why |
|---|---|
| 🎙️ **Microphone** | to hear you (macOS asks on the first recording) |
| ♿ **Accessibility** | to paste, and to put the cursor back in the field you started in |
| ⌨️ **Input Monitoring** | for the Right-Option hotkey and the quick keys |

Then open **Sorph** from Launchpad.

## 3. Dictate

1. Click into any text field.
2. **Hold** <kbd>Right ⌥ Option</kbd> and speak. The glass orb appears and moves with your voice.
3. **Let go.** Your words are cleaned up (fillers out, capitals and punctuation in) and stay in the field.

> 💡 Speaking with no text field in focus (Finder, the Desktop)? See [[No Text Field]].

## Updating

```bash
curl -fsSL https://raw.githubusercontent.com/TrenchStrAvy/Sorph-Local-Multilingual-Transcription/main/update.sh | zsh
```

This keeps your permissions, settings, models and installer options.

**Next:** [[The Dashboard]] →
