# 🛠️ Troubleshooting

> 📄 **First stop:** the log at `~/Library/Logs/local-flow.log`. Every dictation, language switch and warning is in it.

<details>
<summary><b>Nothing happens when I hold Right-Option</b></summary>

- Check **Input Monitoring** for Sorph in System Settings → Privacy & Security.
- Is Sorph running? Look for the mic icon in the menu bar, or restart it:

```bash
launchctl kickstart -k gui/$(id -u)/com.localflow.dictation
```
</details>

<details>
<summary><b>It hears me but nothing is pasted</b></summary>

- Check **Accessibility** for Sorph.
- Was a text field in focus? If you heard the alert sound, the words are on the clipboard. See [[No Text Field]].
</details>

<details>
<summary><b>It writes in the wrong language</b></summary>

- The card in front of the dashboard (and the language field below it) is the language Sorph listens for. Turn to the right card, or tap a quick key while holding <kbd>Right ⌥</kbd>.
- The first switch away from English loads a model for a few seconds; speech in that moment can still use the old one.
</details>

<details>
<summary><b>"heard nothing" or "too short, ignored"</b></summary>

- Very short presses are ignored on purpose.
- Pick the right microphone under **Settings → General**. Sorph learns each microphone's level; a few normal dictations help.
</details>

<details>
<summary><b>The TV or music turns into words</b></summary>

Sorph keeps quiet passages only when it is sure they're speech, tuned to your voice on each microphone. **Music ducking** (Settings → General) also lowers whatever is playing while you speak.
</details>

<details>
<summary><b>Translate is slow the first time</b></summary>

The 2.5 GB model downloads once; progress shows in the menu bar and the dashboard. Until it's there, a dictation is written as spoken.
</details>

## Where things live

| What | Where |
|---|---|
| Settings | `~/Library/Application Support/LocalFlow/settings.json` |
| Log | `~/Library/Logs/local-flow.log` |
| Speech models | `~/.cache/huggingface` |

<details>
<summary><b>Uninstall</b></summary>

```bash
launchctl bootout gui/$(id -u)/com.localflow.dictation
rm ~/Library/LaunchAgents/com.localflow.dictation.plist
rm -rf /Applications/Sorph.app "$HOME/Library/Application Support/LocalFlow"
rm -rf sorph   # the cloned folder
```
</details>
