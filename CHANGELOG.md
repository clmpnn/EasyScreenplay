# Changelog

Every change on the `main` branch is published. The newest changes come first.

## December 2026

- **The checks run before every release.** GitHub builds the page and runs both
  test files. If one of the 61 checks fails, the site stays as it was.
- Fixed a check that sometimes failed on a slow machine. It waited 0.9 seconds
  for the page to scroll to a section. Now it waits for the section itself.
- Removed setup scripts that were only needed once.

## September 2026, after 1.0.0

### Fixed

- **23 links in the guide went nowhere.** They pointed at sections that are not
  part of this app. Every link works now, and `tests/test_app.py` checks all of
  them.
- A link to a section, such as `/#format`, opened the writing page on top of that
  section. Now it shows the section.
- Turning auto-save off and on again left it off, although the message said that
  it was on. Everything typed after that was gone when the tab closed.
- Text typed into the story tools in the last seconds before the tab closed was
  lost. Now every field saves when the tab closes, and not only the script.
- Escape closed the writing page from anywhere. Clearing the search box of the
  guide also closed the script.
- The format check called "COP 1" and "COP 2" one name with a typing mistake.
  Names with a number are left alone now. For two names with one different letter,
  such as JIM and TIM, it says "look at this" and no longer "fix this".
- The format check never found names with an accent, such as ÉLODIE, in the action
  lines, so it always reported them.
- On some Windows keyboards, AltGr+2 and AltGr+3 changed the type of the line and
  did not type @ or #.
- A changed icon could stay hidden behind an old copy in the browser. The name of
  the saved copy now depends on every file in it.

### Changed

- A first visit to the website opens the guide, with a button that says "Write my
  first page". A copy opened from your own disk still opens on the writing page.
- The site works without internet, can be installed, and has its own 404 page.
- `tools/make_icons.py` draws the icons from one description. It needs nothing but
  Python.
- `tests/test_pages.py` serves the folder the way GitHub Pages does, turns the
  network off, and checks that the app still opens.
- Added a [license](LICENSE): all rights reserved.

## 1.0.0, 13 September 2026

The first release.

- The writing page: the keyboard shortcuts of Final Draft, a page count, capital
  letters where they belong, completed names, notes that never print, undo, and
  reading aloud with a voice for each character.
- The format check: 35 rules. Each finding names the rule, explains it, and leads
  to the line.
- Open and save Fountain, Final Draft (.fdx) and plain text. Print to PDF.
- Tools for the story: ideas, one-sentence summaries, characters, five beats and
  scene cards.
- Fifteen exercises with a score.
- A guide to writing scripts, with a search box.
- Saves in the browser, with a backup to one file.
