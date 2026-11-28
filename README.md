# millerX Unleashed

> **millerX Unleashed is now a setting in [millerX](https://github.com/overcatbe/millerx).**
> Since millerX 0.9.0 there is one program again: Settings → **Unleash** → **Clicks and drags** →
> **Unleashed** gives you everything below. This repository stays here for reference and gets no
> more releases; 0.8.8 was its last. Install millerX 0.9.0 or newer: its first start takes over
> your Unleashed settings, sort orders, trusted programs and own languages, with Unleashed chosen
> (as long as millerX has no settings of its own yet). Thank you for testing it, kgha and brobr!

**millerX without the safety net.** The same small, native Miller-column file browser as
[millerX](https://github.com/overcatbe/millerx), with one difference: you can act on any file or
folder **without opening it**, all in one window.

| | millerX | millerX Unleashed |
| --- | --- | --- |
| Right-click an item | selects it (its contents open to the right), the menu acts on it | only **holds** it (bold, underlined): the columns stay put, the menu acts on it |
| Drag an item | selects it, then carries it | carries it **without selecting**: the columns stay put |
| Drop deep down | two windows: middle-click a folder, drag between them | hold a folder under the drag for a moment and **it opens**: go down and drop inside |
| You see what you act on | always | not always |

**The trade-off, honestly:** Unleashed is faster, but you can act on things you can't see. A held
folder's menu can rename, cut or trash a folder you haven't looked into, and a jumpy mouse or a
slow compositor during a drag can open a folder you didn't mean and drop there. millerX makes you
select (and so see) everything you act on, and uses two windows for two places. If you want to
see everything you do, use millerX.

**Install both and decide.** They sit side by side: `millerx` and `millerx-unleashed`, each with
its own menu entry and its own settings (`~/.config/millerx-unleashed`), so changing one never
touches the other. Which design becomes
millerX 1.0 is up to the people who use them.

> **0.8.8:** everything from millerX 0.8.8: **Trusted programs** · **middle-click a file** to
> open it · the status line counts right after a multi-select · **Esc** unselects · optional
> **Git actions** with a small Commit window and green/red names · Settings got a **Programs** and a **Tools** tab.
>
> **0.8.7:** "Open as root…" is in a held folder's menu again.
>
> **0.8.6 (first release):** everything in millerX 0.8.6, plus right-click holds, drags carry
> without selecting, and folders open under a drag. What changed: [CHANGELOG](CHANGELOG.md).

## How Unleashed works

- **Right-click** an item that isn't selected: it is held, shown bold and underlined. The selection
  and the columns stay where they are. Its menu acts on it: Open, Open in new window, Open with,
  Cut, Copy, Paste into, Rename, Move to trash, Delete permanently, Open terminal here, Add to
  bookmarks, Copy path, Properties. When the menu closes, the hold is gone. A right-click on the
  selection works as in millerX.
- **Drag** an item that isn't selected (left or right button): it is carried without being
  selected, the columns stay put and the old selection comes back when the drag ends. A plain
  click (press and let go without moving) selects and opens as always.
- **Hold a folder under a drag** for 0.7 seconds and it opens, as if clicked: its column appears,
  and you can go on down and drop inside. The window stays where the drag took it. Two limits:
  the folder you are dragging never opens, and folders to the left of the column the drag
  started in don't open (that would close the column the drag came from); you can still drop on
  them.
- Everything else is millerX, below.

### Miller columns

Miller columns, also called *cascading lists*, show a tree one level per column:
pick a folder and its contents open in the next column to the right, while every
level above stays visible. You always see where you are and how you got there,
and moving up or sideways is a single click or arrow key.

The technique is credited to **Mark S. Miller**, who came up with it in 1980 at
Yale University; it was later used at Project Xanadu, Datapoint and NeXT.
millerX carries his name, and so does Unleashed.

![millerX (Unleashed looks the same): from the home folder through the columns into a gallery of holiday photos and an album](docs/tour.gif?v=082)

## What it does

- **Columns from `/`** to the current folder; ← → and the mouse move through them,
  the newest column always stays in view.
- **Preview** in the rest of the window: pictures (WebP, AVIF and HEIC too) fitted to the pane, a video's
  frame, a song's cover, the first
  page of PDFs, text, the contents of archives (zip, tar, 7z, rar, …), folder sizes counted in the background.
- **Gallery**: a folder's files as thumbnails under its details (files only: subfolders stay in
  the columns, so a folder full of folders just shows its details). Opens at once
  even with thousands of files, loads only what is on screen, and right-click gives each
  thumbnail its own menu (open, show in column, rename, trash, …). Select several with
  Ctrl/Shift+click, drag them out or copy them like rows. Videos show a frame, music its cover. Names under the
  thumbnails if you like (one line, cut in the middle so the extension stays). Four sizes: tiny,
  small, medium, large. Blender files show the picture saved in them.
- **Shared thumbnail cache** (`~/.cache/thumbnails`, like Thunar and the file dialogs),
  cleaned up automatically: files that are gone, unused for 180 days, above 1 GB.
- **Sorting per folder**: everything is sorted by name, so your eye learns where things are.
  A folder can have its own order (date, size, type, reversed), shown by a bar on top of
  its column and a ⇅ next to its name.
- **Archives**: right-click → Extract here (loose files get a folder of their own) / Extract
  to… (pick a folder), or Compress… to zip, tar.gz, tar.xz, tar.zst or 7z. In the background,
  with Cancel; hostile archives can't write outside the folder.
- **Resizable columns**: drag a divider for long names, double-click for the default width.
- **More windows**: Ctrl+N, Menu → New window, or middle-click a folder (a middle-click on a
  file opens it, like a double-click). Copy, paste and
  drag & drop work between them, e.g. one window above the other to compare two folders.
- **Open, Open with, Open terminal here** (your `$TERMINAL`, or the first of 17 known terminals).
  Open with → Set default picks the program a click opens that kind of file with (saved in
  `~/.config/mimeapps.list`, so Thunar and the file dialogs follow it too). Open with → Other
  application… offers every installed program, and Check file type shows in a terminal what
  `file` says the file really is, whatever its name says.
- **Git** (optional, off by default: Settings → Tools → Git): inside a repository the
  right-click menu (a held item's too) gets **Git ▸** Status, Log and Diff (in your terminal),
  Add, **Commit…** (a small window: the message, and exactly which files go in) and Revert… (asks
  first).
  A second switch, **Colour file names by their Git state**, makes new files green and changed
  ones red (a folder shows what's in it). millerX asks git about the folder you look at only,
  and stores nothing itself; a repository whose own config has filters or includes, which could
  make git run programs, stays uncoloured.
  Git actions run git as usual: in a repository you don't trust, its own settings (pager, diff
  tool, hooks, filters) can run programs, as with git in a terminal. Revert gives a changed file its
  committed version back; a file that was only added stays and is just taken out of Git again.
- **Checksums** (right-click → Checksums…): MD5, SHA-1 and SHA-256 in one read, a Copy button each,
  and a field to paste the checksum you were given: ✓ or ✗.
- **Cut, copy, paste**, compatible with Thunar's clipboard. A highlighted folder receives the paste.
- **Drag & drop** (Unleashed: without selecting, and folders open under the drag, see above):
  same file system moves, otherwise copies; Ctrl copies, Shift moves, Ctrl+Shift
  links. Drag with the right button (or hold Alt when dropping) and millerX asks: Copy here, Move
  here or Link here.
- **Compare** two files: select two, right-click → Compare. It opens meld, kdiff3, kompare or
  diffuse, whichever is installed, or your own tool (Settings → Programs → Compare with);
  with none of them it shows the differences itself (`diff -u`).
- **Links** show in italics with the link emblem, in the columns and the gallery.
- **Rename, new folder, new file, move to trash, delete permanently**, with a conflict dialog
  (skip, keep both, replace or merge, "do this for all").
- **Bookmarks**, shared with Thunar and the GTK file dialogs. The **Trash** is always the last
  line of the menu. It opens in a window of its own (close it and you are back) with the trash of
  every disk, sorted by name or with its buttons by size, newest or oldest deleted; the preview says where each item came from and when it was deleted, right-click puts items
  back, deletes them for good or empties the trash.
- **Search** (Ctrl+F): names with the typed text in, in this folder and every folder below it,
  upper/lower case alike, nearest first. Pick one to see it in the preview, Enter opens it in the
  columns, Escape goes back. Hidden files only when they are shown.
- **Computer column** (the computer button, Alt+/): all your disks with free space and a fill bar,
  USB sticks (one click mounts, right-click ejects), network shares and GVfs places (sftp://,
  smb://), and "Connect to server…". A disk opens to the right like any folder.
- **Type to jump**: type the first letters of a name; the same letter again goes to the next match.
- **Properties** with editable permissions, free space and folder totals. Several items selected:
  one window for all of them; a box with a dash means some have that permission, a click sets it
  for all.
- **Open as root** through polkit (`pkexec`): the password is asked by your polkit agent,
  millerX never sees it. A root window shows a red warning bar.
- **Highlight colour** of your own, chosen live in the settings, for millerX or for every
  GTK 3 program (a marked block in `~/.config/gtk-3.0/gtk.css`, removable again).
- **Languages:** English, German and Greek, following your system; Settings → Language can
  also pick English anyway. The Greek is looked after by rizitis, a native speaker. Only the language in use is ever
  loaded; each one is about 30 KB on disk.
- **More languages:** every new language, real or just for fun, is a download in
  [extras/languages](extras/languages/) (Wizard, Wienerisch, pirate, LOLCAT, …), so Unleashed
  doesn't grow with each one: it ships English, German and Greek only. Settings → Language → "Your own…" picks the file, checks it and
  adds it to the list. Or write your own: copy `/usr/share/millerx-unleashed/millerx.pot` to `NAME.po` and
  fill in the `msgstr` lines (empty ones stay English). Translators welcome: see
  [CONTRIBUTING](CONTRIBUTING.md#translations).
- Columns follow changes on disk. Names sort case-insensitive and naturally (file2 before
  file10), folders first (optional).

![The preview fits a picture into the rest of the window](docs/preview.png?v=082)

![The gallery: a folder's pictures under its details; the picked one lights up in the column too](docs/gallery.png?v=082)

![Search (Ctrl+F): every name with "morning" in it, here and below](docs/search.png?v=082)

![The Trash in its own window: sorted by newest, with where each item came from](docs/trash.png?v=083)

![The Computer column: disks, USB sticks and network, each with its free space](docs/computer.png?v=082)

The languages: Wizard (a download), German and Greek.

<p>
<img src="docs/wizard.png?v=082" width="32%" alt="Wizard: Banish to the Void, Read the runes, Add to sacred texts">
<img src="docs/german.png?v=082" width="32%" alt="German: the right-click menu of an archive">
<img src="docs/greek.png?v=082" width="32%" alt="Greek: the settings">
</p>

What changed in each version: [CHANGELOG](CHANGELOG.md).

## Security

Unleashed has everything from millerX 0.8.6, including the fixes from rizitis' security review: a
program or launcher asks before it runs, language files are checked, no previews as root, a
hardened build, and the optional **Recognise files by content**. Details:
[millerX's Security in 0.8.6](https://github.com/overcatbe/millerx#security-in-086).

> *"A sentience of impending doom that always follows reckless foolishness."*
> SCerovec, on why millerX asks first

**Trusted programs (0.8.8):** the question before a program, script or launcher runs has a
**Trusted** button: it runs it, and from then on without asking, as long as it is the same file
(its SHA-256 is remembered; changed, it asks again and says so). What your distribution
installed doesn't ask at all: **Trust system programs (owned by root)**, on by default, lets a
program, script or launcher run when it and every folder above it belong to root and only root
can change them (/usr, /opt…), on Linux's own disk file systems (a FAT stick, an ISO or a
network share mounted by root still asks, and so does a link whose folder isn't root's); your
own files still ask. Settings → Programs lists what you
trusted, ✕ forgets one, and has **Ask before running programs, scripts and launchers**, on by
default; off, everything runs at once without a question.

## What Unleashed isn't

Like millerX, Unleashed is a lightweight but fully functional file manager, built around Miller
columns. It leaves the same things out on purpose:

- **No tabs.** Even unleashed: open a second window instead (Ctrl+N or middle-click a folder); copy, paste and
  drag & drop work between windows.
- **Nothing running in the background.** No daemon, no service, no indexer. When you close
  millerX, it's gone.
- **No custom actions** (your own commands in the right-click menu), perhaps later.
- **No feature just because another file manager has it.** Ideas are welcome, but millerX goes
  its own way instead of copying Dolphin or Nautilus.
- **No new dependency without a good reason.** Optional helpers (ffmpeg, pdftoppm, Blender)
  stay optional: without them millerX shows an icon instead of a picture.

## Keys

| Key | Action |
| --- | --- |
| ← → | previous / next column |
| Backspace, Alt+↑ | up one level |
| Alt+Home, Alt+/ | home, file system root |
| Enter | open |
| F2 | rename |
| Delete, Shift+Delete | move to trash, delete permanently |
| Ctrl+C, Ctrl+X, Ctrl+V | copy, cut, paste |
| Ctrl+Shift+N | new folder |
| Ctrl+D | bookmark this folder |
| Ctrl+H | show hidden files |
| Ctrl+L | location bar |
| Ctrl+F | search here (Escape: back to the columns) |
| Esc | unselect everything in this column |
| Alt+Enter | properties |
| Ctrl+N | new window at this folder |
| Ctrl+, | settings |
| F5 | reload |
| Ctrl+Q, Ctrl+W | close |

Middle-click a folder, or right-click it → Open in new window, to open it in a second window. In
Unleashed the right-click doesn't open the folder in this window first. Middle-click a file to
open it.

In the gallery: Ctrl/Shift+click selects several thumbnails, Ctrl+A all. Enter opens one in its
column; Delete / Shift+Delete, Ctrl+C / Ctrl+X, F2, the Menu key and Alt+Enter work as in a column.

## What it needs

One program of about 170 KB (`millerx-unleashed`). Everything it links is already on any desktop that runs
GTK 3 programs:

```
millerx-unleashed
├── GTK 3            the window, columns and dialogs
│   └── GLib/GIO, Pango, Cairo, gdk-pixbuf   (come with GTK)
├── libarchive       looking into, unpacking and packing archives
└── libwebp          WebP pictures (optional: left out if it isn't there when building)
```

Programs it uses **if they are installed**, nothing breaks without them (Settings → Thumbnails →
Optional helpers shows which ones it found):

| For | Program | Without it |
| --- | --- | --- |
| PDF previews | `pdftoppm` (poppler) | the PDF's icon |
| AVIF, HEIC and other pictures, video frames, music covers | `ffmpeg` | the file's icon |
| Open as root | `pkexec` + a polkit agent | no root window |
| Compare two files | `meld`, `kdiff3`, `kompare` or `diffuse` (or your own, in Settings) | the differences as text (`diff -u`) |
| Blender files' pictures | `blender-thumbnailer` (comes with Blender; also found in `/opt/blender`, else the newest `/opt/blender-*`) | the .blend icon |
| USB sticks, Connect to server | gvfs / udisks2 | only disks already mounted |
| Open terminal here, Git's Status / Log / Diff | any terminal (`$TERMINAL` or one of 17 known) | a message saying none was found |
| Git actions (off by default) | `git` | no Git menu |

No Qt, no KDE or GNOME libraries, no Python, no thumbnailer service, nothing running in
the background. It works with any window manager or desktop on X11.

## Install

Packages for **Slackware**, **Debian/Ubuntu** and **Arch** are attached to every
[release](https://github.com/overcatbe/millerx-unleashed/releases). They install next to
millerX; you don't have to remove it.

- **Slackware**: the ready-built `millerx-unleashed-*_SBo.txz` (built on 15.0, runs on -current
  too): `installpkg millerx-unleashed-*.txz` as root. Or build it yourself: download the
  `.SlackBuild.tar.gz` and the source tarball, then as root:
  `./millerx-unleashed.SlackBuild && installpkg /tmp/millerx-unleashed-*_SBo.tgz`
- **Debian / Ubuntu**: `sudo apt install ./millerx-unleashed_*.deb`
- **Arch**: `sudo pacman -U millerx-unleashed-*.pkg.tar.zst`

### Build from source (any distro)

Needs GTK 3.22+, GLib/GIO 2.70+, libarchive, meson 0.60+ and ninja (on Slackware 15.0: with the
official patches, which bring meson 1.11). Optional: libwebp (WebP pictures;
found automatically when building), `pdftoppm` (poppler) for PDF previews, `ffmpeg` for
AVIF, HEIC and other pictures gdk-pixbuf can't read, polkit plus an
authentication agent for "Open as root".

```sh
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

Everything installs under its own name (`millerx-unleashed`: program, menu entry, icon,
translations, man page, polkit policy), so it never overwrites millerX.

The translations are built when `msgfmt` (gettext) is there, otherwise Unleashed is simply English.
To leave them out on purpose: `meson setup build --prefix=/usr -Dnls=disabled`.

## Settings

Menu → Settings (Ctrl+,), or `~/.config/millerx-unleashed/millerx.conf` (its own, millerX keeps
`~/.config/millerx`):

```ini
[look]
divider_color = auto     # auto = theme background 20 % lighter (dark) / darker (light), or #rrggbb
divider_width = 2        # 1-12
divider_style = solid    # solid | fade
preview_width = 340      # 200-900, the least the preview gets; it takes the rest
gallery_names = true     # a line with the name under each thumbnail
highlight_color = auto   # auto = the theme's, or #rrggbb
column_width = 230       # 120-600, where new folder columns start
recognise = name         # name (like other file managers) | content (the file you select or open)

[browse]
folders_first = true
show_hidden = false
ask_programs = true      # a program, script or launcher asks before it runs (what you trusted doesn't)
trust_system = true      # ...except root's own (owned by root, in folders only root can change)

[thumbnails]
show = local             # local (none in network folders) | always | never
size = medium            # tiny | small | medium | large (about 64, 100, 200, 400 px; at least 6, 4, 3, 2 per row)
max_mb = 1024            # cache size to shrink to, least used first
max_days = 180           # forget thumbnails unused this long
auto_clean = true        # once a day when millerX starts

[helpers]                # installed helpers can be switched off
ffmpeg = true            # video frames, music covers, AVIF/HEIC
pdftoppm = true          # PDF pages
pkexec = true            # "Open as root"
blender = true           # pictures saved in .blend files
git = false              # Git actions in the right-click menu, inside a repository
git_colours = false      # ...and file names coloured by their Git state
compare = auto           # Compare: auto (meld, kdiff3, kompare, diffuse) or your own command

[window]                 # written by millerX: where the last closed window was
```

**"Show in folder" from a browser:** while Unleashed runs, it answers it (D-Bus
`org.freedesktop.FileManager1`), unless another file manager already does, such as Thunar's
daemon. To have Unleashed started for it when none is running, put this into
`~/.local/share/dbus-1/services/org.freedesktop.FileManager1.service`:

```ini
[D-BUS Service]
Name=org.freedesktop.FileManager1
Exec=/usr/bin/millerx-unleashed --dbus
```

Folders with their own sorting are kept in `~/.config/millerx-unleashed/sorting.conf`, one per line
(`date`, `size`, `type` or `name`, a tab, `1` if reversed, a tab, the folder). The settings
list them too, to change or remove. Trusted programs are in `~/.config/millerx-unleashed/trusted`
(size, SHA-256 and path, one per line); Settings → Programs lists them.

![Settings](docs/settings.png?v=082)

## Testers

millerX and Unleashed are tested by the people of the
[LinuxQuestions thread](https://www.linuxquestions.org/questions/slackware-14/miller-columns-file-manager-4175768497/):
01micko, brobr, chrisretusn, dchmelik, FTIO, gmgf, gus3, kgha, Paulo2, pm_a_cup_of_tea,
random_guy, rizitis and SCerovec. Thank you!

## Bugs and wishes

Something about holding, dragging or folders opening under a drag: an
[issue here](https://github.com/overcatbe/millerx-unleashed/issues). Anything else (it's the same
in millerX): an [issue at millerX](https://github.com/overcatbe/millerx/issues), so both get the
fix. How to report a bug, suggest an idea or add a translation: [CONTRIBUTING](CONTRIBUTING.md).

## License

GPL-2.0-or-later, see [COPYING](COPYING).

millerX Unleashed is by the author of millerX. Forks are welcome; the names and the logos aren't
part of the license: a changed version needs another name and logo, see [NOTICE](NOTICE).
