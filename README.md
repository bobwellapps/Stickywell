<p align="center"><img src="docs/images/banner.png" alt="Stickywell" width="100%"></p>

# Stickywell

**Simple sticky notes for the Linux desktop**: quick coloured notes for reminders, to-do
lists and anything else you want to keep in sight. Type a note, drag it where you want it,
and it will still be there next time.

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/stickywell)

<p align="center">
<img width="32%" alt="stickywelscreenshotl" src="https://github.com/user-attachments/assets/193cd994-cd32-4008-9e54-62285f087446" />
<img width="32%" alt="Notes on the desktop" src="docs/images/screenshot-notes.png" />
<img width="32%" alt="Checklists" src="docs/images/screenshot-checklists.png" />

</p>

## Install

**Snap Store** (recommended: updates itself)

```
sudo snap install stickywell
```

The Snap Store can't update Stickywell while it's open, and hiding your notes doesn't close
it. To update straight away, choose **Quit Stickywell** from the `☰` menu first.

**AppImage**: download `Stickywell-x86_64.AppImage` from the
[Releases](https://github.com/bobwellapps/Stickywell/releases) page, then:

```
chmod +x Stickywell-x86_64.AppImage
./Stickywell-x86_64.AppImage
```

It needs a 64-bit distro from about 2022 or newer (glibc 2.35+). If it won't start, install
FUSE (`sudo apt install libfuse2`). To add it to your menu, use Gear Lever or AppImageLauncher.

**From source** (Python 3.10+):

```
pip install PyQt6
python3 stickywell.py
```

## Features

**Notes**
- As many notes as you like, in six colours.
- Drag notes anywhere on either monitor, resize them, and keep any note on top.
- Everything saves as you type and comes back where you left it.
- Select some text and move it to another note or a new one.

**Checklists**
- Click `☑` (or press Ctrl+L) to start a checklist, and Enter for each new item.
- Click a box to tick an item off; it's greyed and crossed out.
- Remove Ticked Items (right-click in a note) clears away what's done.

**Stays out of the way**
- Hide and show all notes with one click on the tray icon.
- The tray icon and the taskbar icon are both optional, so it can run with nothing showing.
- Run at startup.

**Your notes are safe**
- Import and export your notes as a backup file or as plain text.
- Clear All Notes asks first, keeps a backup copy, and can be undone.

**Fits your desktop**
- Menus follow your desktop theme: your colour scheme on KDE Plasma, light or dark and your
  accent colour on GNOME.

## Reporting problems

Please open an [issue](https://github.com/bobwellapps/Stickywell/issues). Say what you did,
what happened, and whether you use the snap or the AppImage.

## Licence

Copyright (C) 2026 bobwellapps

Stickywell is free software, released under the GNU General Public License, version 3 or
(at your option) any later version (GPL-3.0-or-later). See [LICENSE](LICENSE) for the full text.

The **Stickywell name and icon** are not covered by the licence and may not be used for other
projects, including modified versions (forks). See [TRADEMARKS.md](TRADEMARKS.md).
