# Scribe pace trainer

A browser page for practising exam dictation with a scribe. The speaker dictates, and a pretend writer copies at a set pace, so both can learn to work together before the real exam.

## Getting started
1. Open the page in Chrome or Firefox and press **How to** (the lightbulb in the top bar) for a 12-step tour. It starts only when pressed.
2. Press **Start speaking**, allow the microphone, and answer out loud, saying punctuation ("comma", "full stop", "new line").
3. Keep the bar beside Start speaking green. Press **Save page** to keep the page in a notebook.

![The How to tour on the spelling box step](docs/screenshots/tour-5-spelling-box.png)

Full guide: [USER_GUIDE.md](USER_GUIDE.md). A printable version is in [guide.html](guide.html) (open it and press Ctrl+P, then Save as PDF).

## Use it
Open the GitHub Pages link (or `index.html`) in Chrome or Firefox. Press **Start speaking** and allow the microphone. Firefox may download its own speech model the first time.

## Features
- Writer keeps a set pace (words per minute), with a pace bar beside Start
- Spoken punctuation, new lines, bullets and numbered lists
- Spelling box for hard words, remembered after one spelling
- Exam countdown timer
- Notebooks by subject and chapter, export/import, export as PDF
- How to tour (lightbulb button) and a Help guide (? button) listing all commands
- Light theme by default; Auto and Dark in one press

## Privacy
Notebooks stay in the browser on the device, and can be exported or deleted there. Speech recognition is handled by the browser (Chrome may send audio to Google to turn it into text).

See CHANGELOG.md for version history.
