Dismas keeps its own playlists in `~/.local/share/dismas` (or `~/.var/app/io.github.dachshund7.Dismas/data/dismas` for the Flatpak), and never writes to your music folders unless you ask it to export a playlist there. This page covers exporting playlists for phones and music servers, keeping exported copies up to date, importing playlists and how Dismas handles moved files.

> **Which version:** relative paths, path mapping, **Keep a Copy in the Export Folder** (for saved playlists) and **Find Missing Tracks** came with 2026.11.2. **Keep a Copy in the Export Folder** for smart playlists and automatic tracking of renamed or moved files come with 2026.12.

- [Exporting playlists](#exporting-playlists)
- [Keeping copies up to date](#keeping-copies-up-to-date)
- [Importing playlists](#importing-playlists)
- [Missing tracks and moved files](#missing-tracks-and-moved-files)

## Exporting playlists

Choosing **Export…** in a playlist's or [smart playlist's](Smart-playlists) menu writes an M3U8 file with an `#EXTINF` line for each track (giving its length, artist and title), so other players can show track names even for files they can't find.

### Relative paths (default)

By default, Dismas writes relative paths whenever a track is under the playlist's folder or in the same music folder — climbing out of the playlist's folder with `../` when needed. For example, a playlist exported to `Music/Playlists/Baroque.m3u8` refers to `Music/Bach/01.flac` as:

```text
../Bach/01.flac
```

This lets the playlist work wherever the music folder is copied, synced or mounted, which is what phones and servers such as Navidrome expect. In the Flatpak, paths are compared outside the sandbox so relative paths work there too. Tracks outside the playlist's music folder are written with absolute paths instead.

### Absolute paths and path mapping

Some servers, such as Plex and Jellyfin, expect absolute paths in playlists rather than relative ones. To write every track with an absolute path:

1. Open **Preferences** (`Ctrl+,`).
2. Under **Exported Playlists**, turn on **Absolute Paths**.

If another machine, container or device knows a music folder by a different path than your computer does:

1. Under **Music Folders**, expand that music folder's row.
2. Enter the other path in **Path in Exported Playlists** and apply it.

If you enter a Windows path such as `D:\Music`, Dismas writes that folder's tracks with backslashes.

### Common setups

| Target | Settings to use |
|---|---|
| Phone or Navidrome (synced music folder) | Leave **Absolute Paths** off, and export (or set **Export Folder**) to a `Playlists` folder inside your music folder |
| Plex or Jellyfin (e.g. Docker mounting music at `/music`) | Turn **Absolute Paths** on, and set the music folder's **Path in Exported Playlists** to `/music` |
| Windows player or Android player needing absolute paths | Turn **Absolute Paths** on, and set **Path in Exported Playlists** to e.g. `D:\Music` or `/storage/emulated/0/Music` |

### CUE sheets in exported playlists

Tracks from CUE sheets are written in the format Strawberry uses (the audio file after a line with the track's number). Dismas and Strawberry read them back as the exact same tracks; other players play the whole audio file, and Dismas tells you how many CUE-sheet tracks were in the export.

## Keeping copies up to date

Rather than exporting a playlist again by hand after every edit, Dismas can keep an `.m3u8` copy up to date in an export folder — for example, a `Playlists` folder inside your music folder that you sync to a phone or point a music server at. Writing playlists inside a music folder doesn't trigger a library scan.

To set it up:

1. Open **Preferences** (`Ctrl+,`) and under **Exported Playlists**, choose an **Export Folder** (any local folder outside Dismas's own data folder).
2. On the **Playlists** page, open the menu of a saved playlist or a [smart playlist](Smart-playlists) and turn on **Keep a Copy in the Export Folder**.

How kept copies behave:

- **Saved playlists** are written again a few seconds after each change.
- **Smart playlists** are written again after each scan that changed the music folders, after each change to their rule, and every few minutes while play stats change (for rules that read them). Rules that pick at random (`shuffle` or `random`) don't offer kept copies, as they would rewrite a different list every time.
- **Renaming and deleting:** renaming the playlist renames its copy, and deleting the playlist removes its copy. Characters disallowed on FAT/exFAT drives and Windows (`" * : < > ? | \`) are replaced with `_` in the copy's file name.
- **No accidental overwrites:** Dismas is the only writer of a kept copy and never reads changes back from it. If another program (such as a phone app synced through Syncthing) edits the copy after Dismas wrote it, Dismas refuses to overwrite it and shows a warning with a **Replace** button if you want Dismas's version back.
- **Stopping:** turn off **Keep a Copy in the Export Folder** in a playlist's menu, or press **Stop Keeping Copies** (the clear button next to **Export Folder** in Preferences) to stop keeping copies of all playlists.

## Importing playlists

You can import M3U and M3U8 playlists from the Playlists page, or open one directly with Dismas from a file manager or the command line.

- If a track isn't at the exact path written in the playlist — for instance, on a playlist from another computer or Windows — Dismas looks for it in your music folders by the end of its path.
- Differences in Unicode normalization (such as accented letters in playlists exported from Apple Music) and Windows legacy text encodings are handled automatically.
- CUE-sheet tracks exported by Dismas or Strawberry are read back as individual tracks.
- **Flatpak note:** the document portal hides which folder an imported playlist file lives in, so Dismas can only resolve tracks given by absolute paths or by matching path endings inside your music folders.

## Missing tracks and moved files

When a track's file disappears — for example, because an external drive is unplugged or a folder was renamed — Dismas keeps the track in its place in the queue and in saved playlists, greyed out, rather than dropping it.

### Automatic tracking of renamed or moved files

In 2026.12, when you rename or move a file within your music folders on a filesystem that preserves file numbers (inodes) across renames — **ext4, Btrfs, XFS, F2FS, bcachefs and ZFS** — Dismas follows it automatically after the next scan:

- The queue, saved playlists, their unshuffled orders and their resume points update to the new path, and kept copies are written again.
- Play counts, listen history and favorites (tracks, recordings and albums) move to the new path too.
- Moving a whole music folder on the same drive is followed the same way once you point **Music Folders** in Preferences to its new location.

#### Play history backups

Because play history and favorites can't be rebuilt from your audio files, Dismas keeps safety copies of `plays.db` beside it in `~/.local/share/dismas` (or `~/.var/app/io.github.dachshund7.Dismas/data/dismas` for the Flatpak):

- `plays-before-moves.db`: saved once before the very first time any plays move.
- `plays-before-large-move.db`: saved before each move of 200 tracks or more at once (such as moving a whole music folder); the next large move replaces it.

Both files stay until you choose **Clear History…** in Preferences.

### Find Missing Tracks

If files moved across drives, on a filesystem without stable file numbers (such as FAT/exFAT or NTFS), or before 2026.12, choose **Find Missing Tracks** in a playlist's menu on the **Playlists** page.

Dismas looks for missing tracks in three steps:

1. Known renames tracked by the library.
2. Matching path endings inside your music folders (as when music moved to another drive).
3. A unique match by folder name and file name in the library (as when an artist folder was renamed; if two albums share the same folder and file name, neither is guessed).

Tracks it finds are put back in their places in the playlist. For name-based matches, play history stays with the old files, since matching by name is a guess.
