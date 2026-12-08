Dismas has two searches, and both understand the same syntax:

- the **album search**, at the top of the **Albums** and **Works** pages, which looks through the music folders;
- the **playlist search**, in the playlist pane, which looks through the playlist that's open.

Ctrl+F goes to the search of the part of the window you're in. Typing words is enough for most searches; the fields, flags and operators below narrow them down. Dismas lists every field too: open the main menu and choose **Search Syntax**. The rules of [smart playlists](Smart-playlists) are written in the same syntax.

> **Which version:** the search syntax came with 2026.11; earlier versions only search for plain words. [CHANGES.md](https://github.com/dachshund7/dismas/blob/main/CHANGES.md) says what each release added to it.

- [Plain words](#plain-words)
- [Looking in one field](#looking-in-one-field)
- [Numbers, lengths and ranges](#numbers-lengths-and-ranges)
- [Dates](#dates) and [The year: `year:`](#the-year-year)
- [Leaving out, OR, and parentheses](#leaving-out-or-and-parentheses)
- [Whether a track has a value: `has:`](#whether-a-track-has-a-value-has) and [Flags: `is:`](#flags-is)
- [What you've listened to](#what-youve-listened-to)
- [Classical music](#classical-music)
- [Folders: `path:`](#folders-path)
- [What the album search shows](#what-the-album-search-shows)
- [When a search has a mistake](#when-a-search-has-a-mistake)
- [Smart playlists](#smart-playlists)
- [In short](#in-short)

## Plain words

| Search | Finds |
|---|---|
| `abba arrival` | tracks with both words somewhere in their tags |
| `bjork` | Björk. Case and accents don't matter, so `dvorak` finds Dvořák too |
| `"dancing queen"` | the two words next to each other, in that order |
| `12" version` | a quote inside a word is looked for as it is, so this finds the 12" versions of singles |
| `"12\" version"` | a phrase with a quote in it: put a backslash before the quote |
| `brahms karajan` | Brahms conducted by Karajan: words are looked for in every tag, not only the title, the artist and the album |
| `cash -live` | Johnny Cash, leaving out the tracks with "live" in their tags |

Plain words also match inside longer words: `bach` finds Offenbach, and `live` finds "Oliver". The fields and flags below are for searches that need to be exact, such as `-is:live` to leave out live recordings.

Curly quotes, long dashes, double primes (″) and primes (′) match their plain counterparts, so `bach's` finds Bach’s, `"kyrie - christe"` finds Kyrie – Christe, `12"` finds 12″ and `7'` finds 7′.

## Looking in one field

Put the name of a field and a colon before a word to look for it only there.

| Search | Finds |
|---|---|
| `artist:queen` | tracks whose artist has "queen" in it, but not ABBA's "Dancing Queen", which `queen` alone finds |
| `title:"killer queen"` | a phrase in the title |
| `album:rumours` | the tracks of an album |
| `genre:rock` | every genre with "rock" in it: Rock, Hard Rock, Folk Rock |
| `genre:=rock` | only the genre Rock: `=` takes the whole value |
| `composer:bach` | J. S. Bach, but also C. P. E. Bach and Offenbach |
| `composer:="johann sebastian bach"` | only J. S. Bach |
| `lyricist:taupin` | the songs whose words Bernie Taupin wrote |
| `performer:"fleetwood mac"` | a band or another artist, as the **Performers** list shows them |
| `label:"harmonia mundi"` | the releases of a record label |
| `releasetype:live` | the tracks of live albums, as MusicBrainz types them; also `releasetype:compilation` |
| `media:vinyl` | tracks from a vinyl release, as MusicBrainz names the medium |
| `format:flac` | FLAC files; also `format:mp3`, `format:opus`, `format:vorbis`, and `format:mpeg-4` for M4A files |

Field names are in English, whatever the language Dismas is in, and their case doesn't matter: `Composer:Bach` works too.

## Numbers, lengths and ranges

| Search | Finds |
|---|---|
| `track:1..3` | the first three tracks of each disc: a range includes both ends |
| `track:>10` | the tracks after the tenth; `<`, `<=` and `>=` work too |
| `length:>10min` | tracks longer than 10 minutes |
| `length:3:00..4:00` | tracks of 3 to 4 minutes |
| `length:<90s` | tracks shorter than a minute and a half |
| `length:>1h` | tracks over an hour, such as a whole concert in one file |
| `track:1` | the first track of each disc |
| `disc:2` | the tracks on the second disc of each album |
| `bitdepth:24 samplerate:>=96000` | high-resolution files |
| `channels:>2` | surround sound |
| `bitrate:<192` | files below 192 kbps |

Lengths take `s`, `min` and `h`, as in `90s`, `5min` and `1h30min`, or minutes and seconds, as in `3:30`. Not `m`, which means months in dates: `length:5m` is a mistake, though at the end of a search it's left out while you type, on its way to `5min`.

## Dates

These fields take dates: `recorded:` (when it was recorded), `original:` (when it was first released), `released:` (when this release came out), `composed:` (when the work was composed), `added:` (when it was added to the library), `played:` (when you last listened to it) and `favorited:` (when you marked it with the heart). You can write a date as a whole year (`2026`), a month (`2026-10`) or a single day (`2026-10-31`), and the search finds everything within it.

| Search | Finds |
|---|---|
| `released:2026` | releases from 2026 |
| `released:2026-10` | releases from October 2026 |
| `recorded:1950..1959` | recordings made in the fifties |
| `original:<1970` | music first released before 1970 |
| `added:2026-10-31` | tracks added to the library on that day |

`added:` goes by when Dismas first found a file in a music folder, so an album ripped months ago and moved there today is added today. The files of a folder you add as a music folder keep the times they were made.

A date can also count back from now, in days (`d`), weeks (`w`), months (`m`) or years (`y`). On its own, it means "since then".

| Search | Finds |
|---|---|
| `added:-30d` | tracks added in the last 30 days |
| `released:-1y` | releases from the last year |
| `added:<-1y` | tracks added more than a year ago |
| `played:-30d..-7d` | tracks last heard between 30 and 7 days ago |

## The year: `year:`

`year:` takes a date too, but it looks at the best date a track's tags have: when it was recorded, or else when it was first released, or else the date of the release. So `year:<1960` finds old recordings even when the album is a reissue from last year, while `released:` finds the reissue by its own date.

| Search | Finds |
|---|---|
| `year:1977` | tracks from 1977 |
| `year:1970..1979` | the seventies: a range includes both ends |
| `year:<1960` | before 1960; `<=`, `>` and `>=` work too |
| `year:2000..` | 2000 and later; `year:..1999` is 1999 and earlier |
| `year:1965-03` | March 1965, and tracks dated only 1965, which might be from March |
| `year:1965-03-12` | that day, and tracks dated only March 1965 or only 1965, which might be from it |

A recording made over several sessions, which the tags give as `1959-11-02/1960-02-20`, is found in each year and month it spans. `year:` always looks at the same date, whichever way the albums are sorted, so a search keeps finding the same tracks.

### Which tags the dates come from

Taggers don't all write dates the same way, so each field reads the tags a date can be in. A track that has none of them doesn't match: `recorded:` never falls back to another date.

| Field | Reads |
|---|---|
| `recorded:` | RECORDINGDATE, which the [Work Hierarchy](https://github.com/dachshund7/work-hierarchy) plugin for Picard writes from MusicBrainz |
| `original:` | ORIGINALDATE or ORIGINALYEAR (TDOR or TORY in MP3 files), or the names other programs give it: ORIGINAL RELEASE DATE (foobar2000), ORIGYEAR (MusicBee, Mp3tag), ORIGINAL YEAR (Jaikoz, SongKong) and ORIGINALRELEASEDATE |
| `released:` | RELEASEDATE (TDRL), which few taggers write, or else the Date tag: DATE, TDRC or TYER in MP3 files, ©day in M4A files. Most taggers put the date of the release there, but some people put the year the music first came out |
| `composed:` | the dates MusicBrainz gives the composers of each work, which version 0.7 of the [Work Hierarchy](https://github.com/dachshund7/work-hierarchy) plugin writes. A work without a date takes the date of the work it's part of, or else the span of its parts' dates |
| `year:` | the date `recorded:` reads, or else `original:`'s, or else the Date tag, or else RELEASEDATE |

The album and playlist sorts use the same dates: **Released** sorts by the date `released:` reads, **Original Release** by the date `original:` reads, and **Recorded** by the date `year:` looks at, which is `recorded:`'s where a track has one. Where a track lacks its own date, a sort goes on to the others, so that every sort works in a library with only the Date tag; a search doesn't, except `year:`, so `year:` is the search that finds what **Recorded** sorts by.

## Leaving out, OR, and parentheses

| Search | Finds |
|---|---|
| `-is:live` | everything but live recordings |
| `NOT genre:christmas` | the same as `-genre:christmas` |
| `beatles OR kinks` | either |
| `(beatles OR kinks) year:1966` | either, in 1966. Without the parentheses, `beatles OR kinks year:1966` means The Beatles, or The Kinks in 1966 |
| `composer:(bach OR handel)` | a field before parentheses applies to each word in them |
| `-(genre:christmas OR title:christmas)` | leaves out Christmas music |
| `genre:!=pop` | everything but the genre Pop, the same as `-genre:=pop` |

Words next to each other must all match, so there's no need to type `AND` between them, though it works. `OR` and `NOT` only work in capitals: in lowercase they're words to look for, like any other.

## Whether a track has a value: `has:`

| Search | Finds |
|---|---|
| `-has:genre` | tracks without a genre, to tidy up their tags |
| `-has:year` | tracks without a date |
| `-has:mbid` | tracks without the MusicBrainz IDs that Picard and other taggers write |
| `-has:albumartist` | tracks without an album artist |
| `has:lyricist` | tracks that name who wrote their words |

A field that a track has no value for doesn't match, and `-` turns that around: `year:<2000` leaves out tracks without a year, while `-year:<2000` includes them, along with those from 2000 on.

## Flags: `is:`

| Search | Finds |
|---|---|
| `is:favorite` | tracks marked with the heart |
| `is:favorite-album` | tracks of the albums marked with the heart |
| `is:favorite-work` | tracks of the works marked with the heart, or of their marked recordings, with the arrangements that the **Works** page lists under them |
| `is:live` | live recordings, and every track of a release whose type is Live |
| `is:lossless` | files in a lossless format, such as FLAC; `-is:lossless` finds the others |
| `is:movement` | movements of a larger work |
| `is:arrangement` | arrangements of another work |
| `is:partial` | recordings of part of a work |
| `is:missing` | in the playlist search, tracks whose files are gone |

## What you've listened to

| Search | Finds |
|---|---|
| `plays:0` | tracks you've never played |
| `plays:>=10` | tracks you've played 10 times or more |
| `played:-7d` | tracks you've heard in the last week |
| `-played:-1y` | tracks you haven't heard in the last year, including those never played |
| `added:-30d plays:0` | tracks added in the last 30 days that you haven't heard yet |
| `plays:3.. played:<-61d` | the tracks that **Not Heard Lately** picks from: played 3 times or more, and last heard over 61 days ago |
| `plays@-26w:>=3` | tracks played 3 times or more in the last 26 weeks |
| `plays@-26w:1..` | the tracks that **Most Played** picks from: played in the last 26 weeks |
| `plays@-1y:0` | tracks you haven't played in the last year, including those never played |
| `favorited:2026` | tracks marked with the heart in 2026 |

`played:` is the last time you listened to a track for 30 seconds, or for half of it if it's shorter. `plays:` counts the times you listened to half of it, or to 4 minutes of a longer one, and `plays@` the plays of a time back from now, which it takes as dates do: `plays@-30d:`, `plays@-6m:`, `plays@-1y:`. That goes back a year at most, as Dismas keeps the time of each play for a year. These fields come from the play history, which you can stop keeping, or clear, in **Preferences**.

## Classical music

Many of these need the tags that Picard writes from MusicBrainz, with the [settings](Picard-settings) they need turned on. `form:`, `key:`, `composed:` and the other names of a work also need the [Work Hierarchy](https://github.com/dachshund7/work-hierarchy) plugin for Picard, and `key:` and `composed:` its version 0.7 or later.

| Search | Finds |
|---|---|
| `catalogue:bwv1047` | Bach's Brandenburg Concerto No. 2. Spaces and dots don't matter, so `catalogue:"BWV 1047"` is the same |
| `catalogue:bwv1046..1051` | all six Brandenburg Concertos |
| `catalogue:bwv` | every work with a BWV number |
| `composer:beethoven catalogue:op27` | both sonatas of Beethoven's op. 27, no. 1 and no. 2 |
| `catalogue:k525` | Mozart's Eine kleine Nachtmusik; `catalogue:kv525` is the same |
| `catalogue:zwv` | the works of Jan Dismas Zelenka, whom Dismas is named after |
| `catalogue:twv55:d` | Telemann's overture-suites in D: the letter after the colon is the key, as in TWV 55:D15 |
| `form:cantata` | cantatas; also `form:symphony`, `form:opera` and other kinds of work |
| `key:"b minor"` | works in B minor, and movements in it. The keys are in English, whatever the titles call them, so this finds Bach's "Messe h-Moll", and so does a plain search for `"b minor"` |
| `composed:1720..1730` | works composed in the 1720s, as MusicBrainz dates them. A work composed from 1726 to 1731 is found in each of those years |
| `form:symphony composed:1800..1899` | the symphonies of the 19th century |
| `work:trout` | Schubert's "Forellenquintett", found by its English name with the plugin |
| `movement:adagio` | movements with "adagio" in their name |
| `conductor:karajan composer:brahms` | Brahms conducted by Karajan |
| `ensemble:"berliner philharmoniker"` | an orchestra, a choir or another group |
| `soloist:rostropovich` | a soloist or another player |
| `performer:="mstislav rostropovich"` | a performer by their whole name; the role after it, as in "Mstislav Rostropovich (cello)", is left aside |
| `composer:bach role:cello` | Bach with a cellist |
| `people:britten` | Britten as anyone credited: the composer, the conductor or the pianist |
| `composer:bach is:arrangement` | arrangements of works by Bach |
| `arranger:ravel` | Ravel's arrangements, such as his orchestration of Pictures at an Exhibition. With version 0.7 of the plugin, the arranger of a whole work is found on each of its movements, even where Picard's Arranger tag leaves them out |
| `composer:beethoven recorded:<1960` | recordings of Beethoven made before 1960 |

`catalogue:` knows these catalogs: anh, b, bb, buxwv, bwv, cw, d, fp, fwv, gwv, h, hob, hwv, jw, k (or kv), l, lwv, m, mwv, op, rv, s, sv, swv, sz, trv, twv, w, wab, wd, woo, wq, wwv, z and zwv. It reads the numbers from the names of the works and the titles of the tracks, where MusicBrainz keeps them. A catalog number also works as a plain word: `bwv1047`.

## Folders: `path:`

| Search | Finds |
|---|---|
| `path:downloads` | tracks in a folder whose name starts with "downloads", wherever it is |
| `path:"new albums/2026"` | tracks in a folder "2026" inside a folder "New Albums" |
| `path:/media/usb` | tracks whose path starts with `/media/usb` |
| `path:~/music/new` | tracks in a folder whose name starts with "new", in the Music folder of your home folder |

`path:` looks for names from their start: `path:loads` doesn't find "Downloads".

## What the album search shows

- On the **Albums** page, an album shows when any of its tracks matches, and if only some do, its cover says how many. Playing or adding it takes the whole album, or only those tracks while **Take Only the Matching Tracks**, a button in the header bar, is on (Ctrl+T); the page is then called **Tracks**.
- On the **Works** page, the works show with the recordings that match.

So on the **Albums** page, `-is:favorite` still shows an album with one favorite track among others, while `-is:favorite-album` leaves out the albums marked with the heart.

In the playlist pane, **Play Matching Tracks**, the button beside the search, plays only the tracks it found, in place of the queue, and the toast that follows has an Undo.

## When a search has a mistake

A search with a mistake finds nothing, and a line under the search box says what's wrong:

| Search | What the line says |
|---|---|
| `track:abc` | track: takes a number, e.g. track:1..3 |
| `year:abc` | year: takes a date, e.g. year:2026-10 or year:-30d for the last 30 days |
| `length:5m rock` | length: takes a length, e.g. length:3:30 or length:>10min |
| `year:1990..1980 rock` | A range goes from the smaller value to the larger one |
| `is:loved` | is:loved isn't known; is: takes favorite, favorite-album, favorite-work, movement, arrangement, live, partial, lossless or missing |
| `plays@-2y:1..` | plays@ takes a time back from now of a year at most, e.g. plays@-26w:>=3 or plays@-1y:1.. |

A word before a colon that isn't the name of a field is looked for as text, so `Re: Bach` works. When it's close to a field's name, as in `composr:bach`, the line asks whether you meant `composer:`.

Something unfinished at the end of the search is left out while you type: `composer:`, `beatles OR`, the date in `year:19`, or the length in `length:3:` or `length:5m`, on its way to `5min`. A range at the end that goes the wrong way isn't a mistake either: `year:1990..1` is read as `year:1990..`, as it's on its way to `year:1990..1999`. That's why `length:5m` and the range in the table above are followed by another word.

## Smart playlists

The rules of smart playlists use the same syntax, with five more words, `sort:`, `pick:`, `per:`, `limit:` and `by:`, which choose which of the matching tracks play and in what order. [Smart playlists](Smart-playlists) has examples, the built-in rules, how the queue takes in new tracks, **Keep Going**, and how a rule differs from a search.

## In short

| Syntax | Meaning |
|---|---|
| `word` | the word is somewhere in the tags |
| `"two words"` | the words next to each other |
| `"a \"b\""` | a quote in a phrase, with a backslash before it; elsewhere in a word, a quote is text |
| `-word`, `NOT word` | leaves out what it finds |
| `a OR b` | either; words next to each other must all match |
| `(a OR b) c` | parentheses group terms |
| `field:word` | the field has the word in it |
| `field:=value` | the field is that whole value |
| `field:!=value` | the field isn't that value |
| `field:<n`, `<=`, `>`, `>=` | compares numbers, lengths and dates |
| `field:a..b`, `a..`, `..b` | a range, which includes its ends |
| `field:(a OR b)` | the field applies to each word in the parentheses |
| `plays@-26w:n` | the plays of a time back from now, up to a year |
| `has:field` | the track has a value for the field |
| `is:flag` | the track has the flag |

For the directives used in smart playlist rules (`sort:`, `pick:`, `per:`, `limit:` and `by:`), see [Smart playlists](Smart-playlists#in-short).

The fields:

| Field | What it looks at |
|---|---|
| `title` | the title |
| `artist` | the artist |
| `albumartist` | the album artist |
| `album` | the album, or its folder |
| `composer` | the composers |
| `lyricist` | the lyricists |
| `arranger` | the arrangers |
| `performer` | the performers, with their roles, the conductors and the artists |
| `conductor` | the conductors |
| `ensemble` | the orchestras, choirs and other groups |
| `soloist` | the soloists and other players |
| `role` | what the performers play or sing, such as piano |
| `people` | anyone credited, but not the titles |
| `work` | the work, at every level, with its other names |
| `movement` | the movement |
| `collection` | the collection the work is in |
| `form` | the kind of work, such as cantata or symphony |
| `key` | the key of the work or its movement, such as B minor |
| `composed` | when the work was composed, if MusicBrainz says |
| `catalogue` | a catalog number of the work, such as bwv1047, or a range: bwv1046..1051 |
| `genre` | the genre |
| `grouping` | the grouping |
| `label` | the record label |
| `catno` | the catalog number of the release |
| `releasetype` | the kind of release, such as live or compilation |
| `media` | the medium, such as CD or vinyl |
| `format` | the file format, such as FLAC |
| `mbid` | a MusicBrainz ID |
| `path` | the folders and the file, from the start of a name, or of the whole path |
| `year` | when it was recorded, or else first released, or else released: a year, a month or a day |
| `disc` | the disc number |
| `track` | the track number |
| `recorded` | when it was recorded |
| `original` | when it was first released |
| `released` | when this release came out: RELEASEDATE, or else the Date tag |
| `length` | how long it is, such as >10min or 3:00..5:00 |
| `samplerate` | the sample rate, in Hz |
| `bitdepth` | the bit depth |
| `bitrate` | the bitrate, in kbps |
| `channels` | the number of channels |
| `added` | when it was added to the library |
| `plays` | how many times it was played, for half of it or 4 minutes, all time; `plays@-26w` counts the plays of the last 26 weeks, or of another time back from now, up to a year |
| `played` | when it was last listened to, for 30 seconds, or for half of a shorter track |
| `favorited` | when it was marked with the heart |
