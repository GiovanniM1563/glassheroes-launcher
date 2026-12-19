# Glass Heroes Launcher

The Windows launcher for the Glass Heroes FiveM roleplay server: server status and one-click Play, graphics presets
with backup and Undo, display tips, and news.

## Download

**[Download the latest version](https://github.com/GiovanniM1563/glassheroes-launcher/releases/latest)**, unzip it
anywhere you can write to (for example your Documents folder), and open `GlassHeroesLauncher.exe`. It keeps itself up
to date after that.

Windows may say "Windows protected your PC" the first time, because the launcher isn't code-signed yet. Click
**More info**, then **Run anyway**.

It never injects anything into FiveM or GTA V. It only changes FiveM's own graphics settings files, and only while
FiveM is closed, after making a backup you can undo.

## What's in this repo

This repo only hosts what players' launchers download. The launcher's source code is kept elsewhere.

| File | What it is |
| --- | --- |
| `news.json` | The news shown in the launcher. Changes show up the next time a launcher opens (within a few minutes). |
| `update.json` | The newest version and where to download it, signed with the Glass Heroes release key. Launchers refuse it if it was changed or signed with another key. |
| Releases | The zip of each launcher version. |

## For staff: posting news

Edit `news.json` on GitHub and commit. Newest first, at most 12 are shown:

```json
{ "date": "2026-12-18", "tag": "City", "title": "Short title", "body": "One or two plain sentences." }
```

Never edit `update.json` by hand: it is made and signed by the release script, and an edited one is ignored by every
launcher.
