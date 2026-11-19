# 👩‍💻 Building from Source

## Run and test

```bash
.venv/bin/python flow.py                         # in a terminal, no service
.venv/bin/python -m unittest discover -s tests   # the test suite
```

Try the pipeline without a microphone:

```bash
say -o test.aiff "testing one two three"
.venv/bin/python flow.py --transcribe test.aiff
```

## Layout

| File | Role |
|---|---|
| `flow.py` | the pipeline: hotkey, recording, transcription, paste, the alert sound |
| `speech.py` | faster-whisper models (8-bit) |
| `focus.py` | remember the text field and put focus back before pasting |
| `overlay.py` | the glass orb (GPU) |
| `dashboard.py` + `ui/` | the dashboard: a web page in a native window |
| `menubar.py` | the menu bar icon |
| `translate.py`, `gemma.py` | Translate mode and its local model |
| `settings.py`, `languages.py` | saved choices and the language catalog |
| `muxpane.py` | the Muxpane hand-off |
| `install.sh`, `update.sh` | install and update |

## The dashboard

The dashboard is React, bundled once into `ui/dist/dashboard.js`, so installs need no Node.

```bash
cd ui
npm install
npm run build        # → ui/dist/dashboard.js
```

The website's live preview (`docs/app/`) uses the same bundle; copy it there after a build.

## Models

| Model | Languages | Speed | Use |
|---|---|---|---|
| `base` | all 99 | fastest | live preview (auto) |
| `small.en` | English | fast | **default** |
| `small` | all 99 | fast | other languages (auto) |
| `medium.en` / `medium` | English / all | ~3× slower | accuracy first |

Sorph is macOS-only by design: the orb, the hotkey and focus tracking are Cocoa, Quartz and Accessibility code.
