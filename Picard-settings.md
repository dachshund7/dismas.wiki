Dismas only reads tags, so what it can show depends on how your music was tagged. Any tagger will do, but [MusicBrainz Picard](https://picard.musicbrainz.org) writes nearly everything Dismas uses, such as the composers, conductors, soloists and works. The settings that matter are below, by the names they have in Picard 3; all but the plugin are under **Options → Options… → Metadata**.

> **The one to check first:** turn on **Use track relationships**. It's off by default, and most of what's below depends on it.

## Settings to check

| Setting | Picard's default | Use | What it gives you in Dismas |
|---|---|---|---|
| **Use track relationships** | Off | On | The composers, lyricists, arrangers, conductors, performers and work of each track. Without it most tracks have none of these, so the **Composers** and **Performers** lists, the **Works** page and searches such as `conductor:` have little to show |
| **Use release relationships** | On | On | The credits that MusicBrainz gives a whole release rather than each recording |
| **Use standardized instrument credits** | On | On | The same name for an instrument on every album, so `role:piano` finds every pianist, whatever a release calls the instrument |
| **Use standardized vocal credits** | On | On | The same for voices, such as soprano vocals |

## Composer names in Latin letters

MusicBrainz names some composers in the script of their language, such as Валентин Сильвестров or Пётр Ильич Чайковский, and Picard writes those names unless it translates them. Dismas doesn't translate or merge names, so a composer tagged in two scripts shows up twice in the **Composers** list.

To have them in Latin letters, use the **Translations** group on the Metadata page:

1. Under **Translate names when available:**, turn on **Artist names**.
2. Check **Preferred locales:**, which is English unless you've changed it.
3. Turn on **Use artist sort name for translation**.

The third one is the one that's easy to miss. MusicBrainz sends no aliases for the composers linked to works, which Picard would otherwise translate from, so without this setting their names stay as they are. With it, a name in another script is taken from the composer's sort name: "Tchaikovsky, Pyotr Ilyich" gives "Pyotr Ilyich Tchaikovsky". Names already in Latin letters don't change.

If **Ignore name translation for these language scripts:** is on, make sure it doesn't list the scripts you want translated.

## The Work Hierarchy plugin

For classical music, the [Work Hierarchy](https://github.com/dachshund7/work-hierarchy) plugin writes more about each track than Picard does alone, and Dismas reads it in preference to the plain work and movement tags. It needs Picard 3 and **Use track relationships**. It replaces the Work & Movement plugin, so disable that one if you have it.

To install it, go to **Options → Plugins** in Picard, click **Install plugin…**, and on the **URL** tab enter this address, leaving **Ref** empty:

```
https://github.com/dachshund7/work-hierarchy
```

Picard warns that the plugin is unregistered, as it isn't in Picard's plugin registry. Use its latest version, as older ones write less of the following:

| With the plugin | What you get in Dismas |
|---|---|
| Works at any depth | An opera number under its opera and act, and tracks that hold several movements |
| Recording dates | Albums and recordings go by the year they were recorded, rather than the year of a reissue |
| Other names of a work | `work:trout` finds Schubert's "Forellenquintett" |
| The kind of work | `form:cantata` |
| Arrangements | The **Works** page marks them, and `is:arrangement` finds them |
| Keys | `key:"b minor"`, and a plain search for `"b minor"`, find Bach's "Messe h-Moll": the keys are in English, whatever the titles call them |
| When works were composed | `composed:1720..1730`, and the **Works** page shows the years beside each work, and can sort a composer's works by them |
| Writers | A work's writers, credited with the words and the music together, count as its composers, so a song or a show credited to its writer is listed under the writer |
| The arrangers of each work | **Track Information** names the orchestrator of a suite on each of its movements, and `arranger:` finds them, even where Picard's Arranger tag leaves them out |
| Sections of a work without movements | Each track of Liszt's Sonata in B minor, which MusicBrainz doesn't divide into movements, is a movement of the sonata, named after the section its title gives, and the **Works** page lists the recording with the sonata's others, rather than apart from them |

The last five need version 0.7 of the plugin, and Dismas 2026.12. For more ways to search by these tags, see [Classical music](Search-syntax-examples#classical-music).

Dismas reads the plugin's tags from FLAC, Ogg, Opus, MP3, M4A, AIFF, WAV, Monkey's Audio, WavPack and Musepack files, and, from the release after 2026.12 on, DSF and DSDIFF files.

## After changing a setting or updating the plugin

A setting, or a new version of the plugin, only applies to what Picard loads from then on, not to the files you've already tagged. To update those, load the albums in Picard, select them, choose **Refresh** (Ctrl+R) and then **Save**.

Dismas never writes to your files, so this is always done in Picard. Dismas then sees the changed files by itself, or you can press F5 to scan the music folders. If Picard also renames or moves files as it saves them, they keep their places in your playlists, their plays and their favorites, on the filesystems that [Renamed or moved files](Playlists#renamed-or-moved-files) lists.
