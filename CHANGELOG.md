# Changelog

millerX Unleashed started from millerX 0.8.6: Unleashed 0.8.6 is millerX 0.8.6 plus what is
listed there, and later versions add what is listed above it. What changed in millerX itself: [millerX's CHANGELOG](https://github.com/overcatbe/millerx/blob/main/CHANGELOG.md).

## 0.8.8 (2026-11-28)

Everything from [millerX 0.8.8](https://github.com/overcatbe/millerx/blob/main/CHANGELOG.md),
the LinuxQuestions wishes:

- **Trusted programs**: the question before a program, script or launcher runs has a
  **Trusted** button; what you trusted runs without asking while it stays the same file
  (SHA-256). What your distribution installed (owned by root, in folders only root can change)
  doesn't ask at all, also after updates (**Trust system programs**, on by default; not on sticks,
  ISOs or network shares mounted by root, nor for links whose own folder isn't root's). Settings →
  Programs lists what you trusted and has **Ask before running programs, scripts and
  launchers** (on by default). Thanks, SCerovec!
- **Middle-click a file to open it.** Thanks, SCerovec!
- **The status line counts right** after a multi-select ("/boot: 28 items, 3 selected"), and
  **Esc unselects**. Thanks, random_guy!
- **Settings has two new tabs**: **Programs** (Recognise files, Run, Compare with) and **Tools**
  (parts of Unleashed that are off until you switch them on; Git is the first).
- **Git actions** (a tool, off by default): Status, Log, Diff, Add, Commit… (a small window
  with the message and exactly which files go in) and Revert… (keeps a file that was only added),
  also in a held item's menu.
  Thanks, random_guy!
- **Git colours** (a second switch there, off by default): new files green, changed ones red, a
  folder shows what's in it. millerX asks git about the shown folder only and again a moment after
  a change or a commit; a repository whose own config has filters or includes stays uncoloured,
  so browsing into a strange repository can't make git run anything. Thanks, random_guy!
- **Your `$TERMINAL` is understood.** Running a script, Check file type and Git's Status, Log and
  Diff used xterm's `-e` for every `$TERMINAL`; xfce4-terminal (`-x`), gnome-terminal, GNOME
  Console and Ptyxis (`--`), kitty and foot (the command just follows) and WezTerm (`start --`)
  now get their own way, from their manuals. One function does it for all three now.
- **Clearer messages in a root window** (thanks, brobr). Trash there goes to root's own trash
  (/root/.local/share/Trash), and the status line now says so; where root has no trash at all
  (/home, /boot, /var or another disk: GLib refuses), the question explains it before offering to
  delete. A copy GLib stops with "Cannot retrieve attribute standard::type" now says why: the file
  is on a mount only its own user may open (sshfs, a phone, a network share).
- The template for your own languages (`millerx.pot`) has every string again.
- README: a list of the testers. Thank you all!

## 0.8.7 (2026-11-27)

- **Open as root on a held folder.** A right-click on a folder that isn't selected holds it, and
  its menu had no "Open as root…", so people never found it (thanks, LQ). It is back in that
  menu, as in millerX (and still in ≡ → "Open this folder as root…").

## 0.8.6 (2026-11-27)

First release.

- **Right-click holds instead of selecting.** A right-click on an item that isn't selected holds
  it (bold, underlined); the selection and the columns stay where they are, and the menu acts on
  the held item: Open, Open in new window, Open with, Cut, Copy, Paste into, Rename, Move to
  trash, Delete permanently, Open terminal here, Add to bookmarks, Copy path, Properties.
- **Drag without selecting.** Dragging an item that isn't selected (left or right button)
  carries it without selecting it; the columns stay put and the old selection is back after the
  drag. A plain click selects and opens as always.
- **Folders open under a drag.** Hold a folder under a drag for 0.7 seconds and it opens, so a
  drop can go deep down in one window. Not the dragged folder itself, and not to the left of the
  column the drag started in.
- **Installs next to millerX:** `millerx-unleashed` with its own menu entry, icon, translations,
  man page and polkit policy.
- **Its own settings:** `~/.config/millerx-unleashed` (settings and folder sorting),
  `~/.local/share/millerx-unleashed/languages` (your own languages), `~/.cache/millerx-unleashed`.
  Changing one program never touches the other. Shared with every GTK program, as before:
  bookmarks, the thumbnail cache and the optional highlight block in `gtk.css`.
- **English, German and Greek only.** The joke languages Wizard and Wienerisch are downloads in
  [extras/languages](extras/languages/), like pirate and LOLCAT (Settings → Language → "Your
  own…").
