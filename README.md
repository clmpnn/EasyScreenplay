# EasyScreenplay

[![Test and publish](https://github.com/clmpnn/EasyScreenplay/actions/workflows/pages.yml/badge.svg)](https://github.com/clmpnn/EasyScreenplay/actions/workflows/pages.yml)

A writing app for film scripts. It runs in the browser, formats every line
while you type, and keeps working without internet.

- Open it: https://clmpnn.github.io/EasyScreenplay/
- All keyboard shortcuts: [docs/keyboard.md](docs/keyboard.md)
- What changed: [CHANGELOG.md](CHANGELOG.md)

![The writing page with a short scene. Beside it, the format doctor has found "We see" and a verb that may be in the past, and says how to fix them.](assets/screenshot.png)

## What it does

- Formats scene headings, action, names, dialogue and transitions
- Estimates the page count and completes character names
- Checks the script with 35 rules and explains each finding
- Opens and saves Fountain, Final Draft (.fdx) and plain text
- Prints to PDF through the browser
- Reads the script aloud, with a voice for each character
- Includes a searchable guide to writing scripts
- Saves in your own browser, with a backup to one file

## How it is built

- Plain JavaScript, HTML and CSS, with no framework
- `build.py` joins the files in `src` into one `index.html`
- A service worker keeps a copy for use without internet
- 61 browser checks, written in Python with Playwright. GitHub runs them on every
  push, and publishes the site only if all of them pass.

If you have two minutes, these show the project best:

- [The 35 rules of the format check](src/js/40-doctor.js)
- [The checks for the published site](tests/test_pages.py), with the network turned off
- [The bugs that were found and fixed](CHANGELOG.md#fixed)

## Run it on your machine

    git clone https://github.com/clmpnn/EasyScreenplay.git
    cd EasyScreenplay
    python -m http.server 8000

Then open http://localhost:8000.

## Run the checks

    pip install playwright
    playwright install chromium
    python tests/test_app.py
    python tests/test_pages.py

## License

Copyright 2026 Claudia. All rights reserved. The code is public to read,
but it is not open source. See [LICENSE](LICENSE).
