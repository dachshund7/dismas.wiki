Dismas keeps its playlists in `~/.local/share/dismas`, or in `~/.var/app/io.github.dachshund7.Dismas/data/dismas` for the Flatpak. It writes to your music folders only when you export a playlist there, or keep a copy of one there.

- [Exporting playlists](#exporting-playlists)
- [Keeping copies up to date](#keeping-copies-up-to-date)
- [Importing playlists](#importing-playlists)
- [Missing tracks and moved files](#missing-tracks-and-moved-files)

## Exporting playlists

**Export…**, in the menu of a playlist or a [smart playlist](Smart-playlists) on the **Playlists** page, writes an M3U8 file with an `#EXTINF` line for each track, giving its length, artist and title, so that other players can show the tracks' names even for files they can't find.

### Relative paths

A track in the same music folder as the playlist is written with a path relative to the playlist's folder, going up from it with `../` where needed. A playlist exported to `Music/Playlists/Baroque.m3u8` gives `Music/Bach/01.flac` as:

```text
../Bach/01.flac
```

So the playlist works wherever the music folder is copied, synced or mounted, as phones and servers such as Navidrome expect. In the Flatpak, the paths are compared as they are outside the sandbox, so relative paths work there too. A track outside the playlist's music folder is written with its absolute path.

### Absolute paths and path mapping

Some servers, such as Plex and Jellyfin, expect absolute paths. To write every track with its absolute path, turn on **Absolute Paths** under **Exported Playlists** in **Preferences** (Ctrl+,).

If another computer, a container or a phone knows a music folder by another path than yours does, expand the folder's row under **Music Folders** in **Preferences**, and enter that path in **Path in Exported Playlists**. For a Windows path, such as `D:\Music`, the folder's tracks are written with backslashes.

### Common setups

| Exported for | Settings |
|---|---|
| A phone or Navidrome, with the music folder synced | Leave **Absolute Paths** off, and export, or choose the **Export Folder**, to a `Playlists` folder in the music folder |
| Plex or Jellyfin, in a container that mounts the music at `/music` | Turn on **Absolute Paths**, and set the music folder's **Path in Exported Playlists** to `/music` |
| A player on Windows or Android that needs absolute paths | Turn on **Absolute Paths**, and set **Path in Exported Playlists** to the path it knows, such as `D:\Music` or `/storage/emulated/0/Music` |

### CUE sheets in exported playlists

A track of a CUE sheet is written as Strawberry writes it: a line with the track's number, then the audio file. Dismas and Strawberry read it back as the same track; other players play the whole audio file, and Dismas says how many tracks of CUE sheets the playlist has.

## Keeping copies up to date

Dismas can keep an `.m3u8` copy of a playlist up to date in an export folder, such as a `Playlists` folder in your music folder that you sync to a phone or that a music server reads. Writing the copies doesn't make Dismas scan the music folders.

1. In **Preferences** (Ctrl+,), under **Exported Playlists**, choose an **Export Folder**: a folder on your computer, outside Dismas's own data folder.
2. On the **Playlists** page, turn on **Keep a Copy in the Export Folder** in the menu of a saved playlist or of a [smart playlist](Smart-playlists) you made.

- **Saved playlists** are written again 3 seconds after each change.
- **Smart playlists** are written again after each scan that changed the music folders and after each change to their rule, and, for a rule that goes by what you've listened to, at most every 5 minutes while that changes. A rule that picks at random (`shuffle` or `random`) has no copy, as it would write another list each time.
- **Renaming and deleting:** renaming a playlist renames its copy, and deleting it deletes its copy. The characters that FAT and exFAT drives and Windows don't take in file names, `" * : < > ? | \`, are written as `_` in the copy's name.
- **Changes made elsewhere:** Dismas never reads a copy back. If another app changes the copy after Dismas wrote it, such as a phone app syncing it back through Syncthing, Dismas doesn't write over it, and says so, with a **Replace** button that writes Dismas's version.
- **Stopping:** turn off **Keep a Copy in the Export Folder** in a playlist's menu, or click **Stop Keeping Copies**, the button beside **Export Folder** in **Preferences**, for every playlist at once.

## Importing playlists

M3U and M3U8 playlists are imported from the **Playlists** page, or opened with Dismas from a file manager or the command line.

- A track that isn't at the path the playlist gives, as in a playlist from another computer or from Windows, is looked for in your music folders by the end of its path.
- Names in another Unicode form, as in playlists exported from Apple Music, and in the Windows-1252 encoding are read as well.
- The tracks of CUE sheets that Dismas or Strawberry exported are read back as tracks.
- In the Flatpak, the document portal hides the folder that the playlist is in, so Dismas finds only the tracks that it gives by absolute paths, or by the ends of paths in your music folders.

## Missing tracks and moved files

When a track's file is gone, because a drive is unplugged or a folder was renamed, the track stays in its place in the queue and in saved playlists, grayed out, until its file is back.

### Renamed or moved files

A file renamed or moved within your music folders is followed after the next scan, when:

- the music folder is on ext2, ext3, ext4, Btrfs, XFS, F2FS, bcachefs or ZFS, which keep a file's inode number when it's renamed;
- the filesystem gives the file's creation time, which Dismas checks with the inode number;
- in the Flatpak, the file is in the Music folder: a folder added in **Preferences** is reached through the document portal, which gives neither.

Then:

- The queue, the saved playlists, their orders from before a shuffle and their resume points go to the new path, and their kept copies are written again.
- The file's plays and favorites (as a track, a recording and an album) go with it.
- A music folder moved on the same drive is followed too, once you choose its new place under **Music Folders** in **Preferences**.

#### Copies of the play history

The plays and the favorites can't be read again from your music files, so Dismas keeps copies of `plays.db` beside it before moving them:

- `plays-before-moves.db`, made before the first time any plays move.
- `plays-before-large-move.db`, made before each later move of 200 tracks or more at once, such as a whole music folder. Each one replaces the one before.

Both stay until you choose **Clear History…** in **Preferences**.

### Find Missing Tracks

For files moved to another drive, on a filesystem that isn't listed above, such as FAT, exFAT or NTFS, or before Dismas 2026.12, choose **Find Missing Tracks** in a playlist's menu on the **Playlists** page. It looks for each missing track in three ways:

1. The renames that the library knows of.
2. The end of its path, in your music folders, as when the music moved to another drive.
3. Its folder's name and its file name, in the library, as when an artist's folder was renamed. When two files have the same names, neither is taken.

The tracks it finds go back in their places in the playlist. Those found by their names keep their plays with the old path, as a match by name is a guess.
