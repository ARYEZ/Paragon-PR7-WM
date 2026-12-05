# Changelog

## 0.2.4

- **The header shows the PR7-WM mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.2.3

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.2.2

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.2.1

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.2.0

- **Open in PR7-HX** for binary files: File > Open in PR7-HX on a binary file compare, and in a folder compare's
  menu for binary files, when PR7-HX is installed (both files open there, ready for its File Compare).
- A message box asked through `_ask("say")` always goes through `_say`, whatever the answers hold.
- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.1.0

- First release: file and folder compare that works the way WinMerge works.
- File compare: lined-up texts, changed words marked, the location pane and the Diff pane; Copy to Right / Left, Copy
  All, typing in either side, Undo / Redo, saving that keeps each file's encoding and line endings.
- WinMerge's options: whitespace, blank lines, case, carriage return differences, word or character marks.
- Folder compare: five compare methods, filter masks, show choices, copy and delete (to the Recycle Bin).
- Generate Patch, Find, Go To, reload when a file changes elsewhere, binary files.
- "Compare in PR7-WM" in Explorer's menu (two items, or one now and one later) and WinMerge's command line.
- OBSIDIAN and AURORA finishes (one choice for the whole family), Check for Updates.
