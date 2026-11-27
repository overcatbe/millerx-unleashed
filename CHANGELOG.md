# Changelog

millerX Unleashed started from millerX 0.8.6: Unleashed 0.8.6 is millerX 0.8.6 plus what is
listed there, and later versions add what is listed above it. What changed in millerX itself: [millerX's CHANGELOG](https://github.com/overcatbe/millerx/blob/main/CHANGELOG.md).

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
