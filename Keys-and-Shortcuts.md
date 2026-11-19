# ⌨️ Keys and Shortcuts

Everything happens while you hold **one key**: <kbd>Right ⌥ Option</kbd>.

| Keys | What happens |
|---|---|
| hold <kbd>Right ⌥</kbd> | record; let go to finish |
| <kbd>Right ⌥</kbd> + <kbd>A</kbd> | **lock**: keep dictating after you let go. Again to finish |
| <kbd>Right ⌥</kbd> + <kbd>Q</kbd> | switch to **German** (default) |
| <kbd>Right ⌥</kbd> + <kbd>W</kbd> | switch to **French** (default) |
| <kbd>Right ⌥</kbd> + <kbd>E</kbd> | switch to **English** (default) |
| <kbd>Right ⌥</kbd> + <kbd>R</kbd> / <kbd>T</kbd> | free; assign any language |
| <kbd>←</kbd> <kbd>→</kbd> (dashboard) | turn the card gallery |
| <kbd>Return</kbd> (while moving the orb) | keep the orb where it is |

The letters never reach your document.

---

## 🌐 Quick keys: switch language without stopping

Hold <kbd>Right ⌥</kbd> and tap a quick key. The language name shows under the orb, the recording in progress is transcribed in that language, and the choice stays until you change it. You can tap a quick key just to switch, without saying anything.

**Assign them** in the dashboard (**Settings → Keys**) or the menu bar (**Quick keys ▸**). From the command line:

```bash
.venv/bin/python flow.py --quick-key r=es    # R → Spanish
```

> ⏱️ The first switch away from English loads the multilingual model (a few seconds). After that, switches are instant.

## 🔒 Hands-free (locked) dictation

1. Hold <kbd>Right ⌥</kbd>, tap <kbd>A</kbd>, let go.
2. The orb's rim turns amber and a 🔒 shows.
3. Speak in sentences: a pause of about 0.7 s commits each one, cleaned up, and never touches it again.
4. Switch apps if you like: typing pauses and catches up when your field is back in focus.
5. Hold <kbd>Right ⌥</kbd> and tap <kbd>A</kbd> again to finish.

## 🗣️ Correct yourself out loud

| You say | You get |
|---|---|
| "Tuesday, actually no, Wednesday" | Wednesday |
| "… scratch that" | the last part removed |

(English; switch it off under **Settings → General → Self-corrections**.)
