Dismas has two searches, and both understand the same syntax:

- the **album search**, at the top of the Albums and Works pages, which looks through the music folders;
- the **playlist search**, in the playlist pane, which looks through the playlist that's open.

Ctrl+F goes to the search of the part of the window you're in. Typing words is enough for most searches. This page shows what else you can type. Dismas lists every field too: open the main menu and choose **Search Syntax**. The rules of [smart playlists](#smart-playlists) are written in the same syntax.

> **Which version:** the search syntax is new, and comes with 2026.11. Earlier versions only search for plain words. A month or a day in `year:`, as in `year:1965-03`, comes with 2026.11.2. The release after 2026.11.2 brings smart playlists of your own, `key:`, `composed:` and `plays@`, and looking for a quote inside a word, as in `12" version`, which earlier versions read as the start of a phrase.

## Plain words

| Search | Finds |
|---|---|
| `abba arrival` | tracks with both words somewhere in their tags |
| `bjork` | Björk. Case and accents don't matter, so `dvorak` finds Dvořák too |
| `"dancing queen"` | the two words next to each other, in that order |
| `12" version` | a quote inside a word is looked for as it is, so this finds the 12" versions of singles |
| `"12\" version"` | a phrase with a quote in it: put a backslash before the quote |
| `brahms karajan` | Brahms conducted by Karajan: words are looked for in every tag, not just the title, the artist and the album |
| `cash -live` | Johnny Cash, leaving out the tracks with "live" in their tags |

Plain words also match inside longer words: `bach` finds Offenbach, and `live` finds "Oliver". The fields and flags below are for searches that need to be exact, such as `-is:live` to leave out live recordings.

Some tags have a double prime, ″, in place of a quote, or a prime, ′, in place of an apostrophe. A search takes them as the same, so `12"` finds 12″, and `7'` finds 7′.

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
| `performer:"fleetwood mac"` | a band or another artist, as the Performers list shows them |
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

Lengths take `s`, `min` and `h`, as in `90s`, `5min` and `1h30min`, or minutes and seconds, as in `3:30`. Not `m`, which means months in dates: `length:5m` is a mistake.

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
| `-has:genre` | tracks without a genre, which is handy for tidying up tags |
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
| `is:favorite-work` | tracks of the works marked with the heart, or of their marked recordings, with the arrangements that the Works page lists under them |
| `is:live` | live recordings |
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
| `plays:3.. played:<-61d` | the tracks that Not Heard Lately picks from: played 3 times or more, and last heard over 61 days ago |
| `plays@-26w:>=3` | tracks played 3 times or more in the last 26 weeks |
| `plays@-26w:1..` | the tracks that Most Played picks from: played in the last 26 weeks |
| `plays@-1y:0` | tracks you haven't played in the last year, including those never played |
| `favorited:2026` | tracks marked with the heart in 2026 |

`played:` is the last time you listened to a track for 30 seconds or more. `plays:` counts every play, and `plays@` the plays of a time back from now, which it takes as dates do: `plays@-30d:`, `plays@-6m:`, `plays@-1y:`. That goes back a year at most, as Dismas keeps the time of each play for a year. These fields come from the play history, which you can stop keeping, or clear, in Preferences.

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

`catalogue:` knows these catalogues: anh, b, bb, buxwv, bwv, cw, d, fp, fwv, gwv, h, hob, hwv, jw, k (or kv), l, lwv, m, mwv, op, rv, s, sv, swv, sz, trv, twv, w, wab, wd, woo, wq, wwv, z and zwv. It reads the numbers from the names of the works and the titles of the tracks, where MusicBrainz keeps them. A catalogue number also works as a plain word: `bwv1047`.

## Folders: `path:`

| Search | Finds |
|---|---|
| `path:downloads` | tracks in a folder whose name starts with "downloads", wherever it is |
| `path:"new albums/2026"` | tracks in a folder "2026" inside a folder "New Albums" |
| `path:/media/usb` | tracks whose path starts with `/media/usb` |
| `path:~/music/new` | tracks in a folder "new" in the Music folder in your home folder |

`path:` looks for names from their start: `path:loads` doesn't find "Downloads".

## What the album search shows

- On the **Albums** page, an album shows when any of its tracks matches, and if only some do, its cover says how many. Playing or adding it takes the whole album, or only those tracks while the **Tracks** toggle beside the Sort button is on (Ctrl+T).
- On the **Works** page, the works show with the recordings that match.

So on the Albums page, `-is:live` still shows an album with one studio track among live ones. To leave out live albums, search for `-releasetype:live`.

In the playlist pane, the button next to the search plays only the tracks it found, in place of the queue, and the toast that follows has an Undo.

## When a search has a mistake

A search with a mistake finds nothing, and a line under the search box says what's wrong:

| Search | What the line says |
|---|---|
| `track:abc` | track: takes a number, e.g. track:1..3 |
| `year:abc` | year: takes a date, e.g. year:2026-10 or year:-30d for the last 30 days |
| `length:5m` | length: takes a length, e.g. length:3:30 or length:>10min |
| `year:1990..1980 rock` | A range goes from the smaller value to the larger one |
| `is:loved` | is:loved isn't known; is: takes favorite, favorite-album, … |
| `plays@-2y:1..` | plays@ takes a time back from now of a year at most, e.g. plays@-26w:>=3 or plays@-1y:1.. |

A word before a colon that isn't the name of a field is looked for as text, so `Re: Bach` works. When it's close to a field's name, as in `composr:bach`, the line asks whether you meant `composer:`.

Something unfinished at the end of the search, such as `composer:`, `beatles OR` or the date in `year:19`, is ignored while you type. A range at the end that goes the wrong way isn't a mistake either: `year:1990..1` is read as `year:1990..`, as it's on its way to `year:1990..1999`. That's why the range in the table above is followed by another word.

## Smart playlists

A smart playlist of your own has a name and a rule. The rule is a search of the library, and it can end with words that choose which of the tracks found it plays, and in what order: `sort:`, `pick:`, `per:`, `limit:` and `by:`. A search box ignores them.

To make one, press the **+** button by the smart playlists on the Playlists page. **Save Search as Smart Playlist…**, in the menu of the Albums and Works pages, starts one from what the page shows, and **Edit a Copy…**, in the menu of Recently Played, Most Played and Not Heard Lately, starts one from their rule. While you type a rule, the editor says what it finds, such as "20 of 143 albums · 21 hours", and **Examples** has rules to start from. **Open as a Search**, in the menu of a smart playlist, goes the other way: it searches the album pages for what the rule finds.

A smart playlist picks its tracks each time you open it or play it. **Play** puts them in place of the queue. Then, unless the rule has `limit:` or `per:`, the queue takes in the new tracks that come into the library and that the rule picks, such as an album you rip, until you play something else or choose **Stop Adding New Tracks** in the menu of the Queue's row.

| Rule | Plays |
|---|---|
| `is:favorite sort:-favorited by:track` | the tracks marked with the heart, the last marked first |
| `added:-1m sort:-added by:whole-album` | the albums added in the last month, the newest first |
| `-has:played by:album` | the tracks you've never played, album by album |
| `plays:0 added:-1y sort:added by:album` | what you haven't played yet of the tracks added in the last year, in the order the albums came in |
| `genre:rock sort:artist pick:-plays limit:50 by:track` | the 50 rock tracks you've played the most, in the order of their artists |
| `plays@-1m:1.. pick:-plays@-1m limit:50 by:track` | the 50 tracks you've played the most in the last month, the most played first |
| `composer:bach pick:shuffle limit:2h by:whole-work` | two hours of Bach's works, each whole and in order, picked as the shuffle picks, so more likely ones you haven't heard lately |
| `pick:played limit:2h by:whole-work` | two hours of the works you heard longest ago |
| `is:favorite-work sort:random by:whole-work` | the works marked with the heart, each whole, in any order |
| `catalogue:bwv1046..1051 sort:recorded by:whole-work` | each recording of the Brandenburg Concertos that you have, the oldest first |
| `pick:shuffle limit:1 by:whole-album` | an album, picked again each time you open the smart playlist. It takes the place of **Play a Random Album**, which earlier versions had in the menu of the Albums and Works pages |

The built-in smart playlists have rules too, which **Edit a Copy…** starts from:

| Smart playlist | Its rule |
|---|---|
| Recently Played | `has:played sort:played pick:-played limit:100 by:track`: the 100 tracks heard last, in the order you heard them |
| Most Played | `plays@-26w:1.. sort:-plays@-26w,played pick:-plays@-26w,-played limit:100 by:track`: the 100 tracks played the most in the last 26 weeks, the most played first. Of those played as often, the ones heard last are picked, and they play in the order you heard them, so a work you heard through keeps its movements in order |
| Not Heard Lately | `plays:3.. played:<-61d pick:-plays,played limit:100 by:track`: of the tracks played 3 times or more but not in the last 61 days, the 100 played the most, and of those played as often, the one heard longest ago first |

### What goes together: `by:`

| Rule | Takes as one |
|---|---|
| `by:work` | the matching tracks of a recording of a work, together and in order, and each other track on its own. A rule without `by:` takes this |
| `by:album` | the matching tracks of an album |
| `by:track` | each matching track on its own |
| `by:whole-album` | each album with a matching track, with all its tracks, as the Albums page plays it |
| `by:whole-work` | each recording of a work with a matching track, with all its tracks, as the Works page plays it |

`sort:`, `pick:` and `limit:` move what `by:` takes as one, so its tracks stay together and in order. In a library without works, `by:work` and `by:whole-work` take each track on its own.

A whole album or work is taken when any of its tracks matches, as the Albums page shows an album. So `-played:-1y by:whole-work` gives each work with a movement you haven't heard in the last year, even if you heard its other movements last week.

### The order: `sort:` and `pick:`

`sort:` is the order the tracks play in, and `pick:` the order they're picked in for `limit:`, when it isn't the order they play in. Both take the same keys:

| Key | Orders by |
|---|---|
| `album`, `artist`, `composer`, `title`, `file-name` | the names, as the playlist's Sort menu orders them. As the last key, `artist` puts each artist's albums in the order they were recorded |
| `recorded` (or `year`), `original`, `released` | the album's date, as the sorts **Recorded**, **Original Release** and **Released** go by it, see [which tags the dates come from](#which-tags-the-dates-come-from) |
| `composed` | when the work was composed, from the start of its span: 1726/1731 sorts as 1726 |
| `added`, `played`, `favorited` | when it was added, last heard, or marked with the heart |
| `plays`, `length`, `track`, `disc`, `bitrate`, `samplerate`, `bitdepth`, `channels` | the number |
| `plays@-26w` | the plays of the last 26 weeks, or of another time back from now, as `plays@` takes it |
| `shuffle` | the shuffle's order, which goes by what you've heard |
| `random` | any order |

- `-` before a key runs it the other way: `sort:-added` is the newest first. A key after a comma orders what the keys before it leave tied: `sort:-added,album`.
- `shuffle` and `random` go last, and without `-`.
- With only one of `sort:` and `pick:`, the other goes by the same keys. With neither, the tracks play in album order. So `pick:-plays limit:50 by:track` plays the 50 tracks played the most, the most played first, and `sort:album pick:-plays limit:50 by:track` plays the same tracks in album order.
- A key orders what `by:` takes as one, not the tracks inside it: with `by:album`, `sort:-added` puts the album added last first, and each album's tracks stay in order. The album order settles what's still tied, and always runs forward.
- What has no value for a key goes last, whichever way the key runs: with `pick:played`, the tracks you've never played come after all the others.
- When `by:` takes several tracks as one, `plays` and `plays@` go by the most played of them, `played` and `favorited` by the latest, `added` by the earliest, `length` by them all together, `recorded`, `original` and `released` by their album, and the other keys, such as `composed`, by the first track.
- `composer` puts each composer's works in the order of their catalogue numbers, whichever way the Works page sorts them, so that a rule picks the same tracks whatever the page shows.

### How many of each: `per:`

`per:` keeps at most one of what `by:` takes as one for each composer, artist, album artist, album or work, as they're picked. `per:composer=2` keeps two of each.

| Rule | Plays |
|---|---|
| `pick:shuffle per:composer limit:2h by:whole-work` | two hours of works, each by another composer, picked as the shuffle picks |
| `composer:bach pick:-plays per:work by:whole-work` | the recording you've played the most of each work by Bach, the most played first |
| `added:-1y pick:-added per:artist=2 by:whole-album` | the last two albums of each artist among those added in the last year, the newest first |

- `per:` takes `artist`, `albumartist`, `composer`, `album` or `work`. It goes by the first track of what `by:` takes as one, and by its first artist, album artist or composer, so a work by two composers counts for the first.
- What has no value for the key, such as a track without a composer, isn't counted, and is always kept.
- `per:work` counts a work and the arrangements the Works page lists under it as one.
- `per:` keeps them in the order of `pick:`, before `limit:` takes its share, so with `pick:shuffle` the ones it keeps change each time.

### How much: `limit:`

- `limit:20` takes 20 of what `by:` takes as one: 20 albums with `by:album`, 20 tracks with `by:track`.
- `limit:2h` takes two hours of them. It takes lengths as `length:` does, such as `90min` or `1h30min`. It goes through them in the order of `pick:`, and passes over one that would go past the limit, so a shorter one after it can still be taken. When none fits, the first comes alone.
- While a rule with `limit:` or `per:` plays, the queue doesn't take in new tracks as they come, as each would have to push out another.
- **Keep Going**, in the editor of such a rule, makes it endless instead: as the queue is about to end, the rule picks more of its tracks, among those the queue doesn't have, such as two more hours of works with `pick:shuffle limit:2h by:whole-work`. **Stop Adding New Tracks**, in the menu of the Queue's row, ends it, and so does playing something else. With Repeat All or Repeat Track the queue never ends, so nothing is added.

### How a rule differs from a search

A rule is read more strictly than a search, so that it keeps meaning what it meant when you saved it. The editor doesn't save a rule with a mistake, and the line under the rule says what's wrong:

| Rule | What the line says |
|---|---|
| `composer:` | This isn't finished. A search ignores it while you type, but a rule would keep it |
| `re: bach` | re: isn't a field. Put a word with a colon in quotes, as in `"re:" bach` |
| `composr:bach` | composr: isn't a field. A search looks for it as text and asks whether you meant `composer:` |
| `title:what?` | Put a value with “?” in quotes, as in `title:"what?"`. The same goes for `*`, `@`, `[` and `]` |
| `12" version` | Quotes go around a phrase… In a rule, a quote is written in a phrase, after a backslash: `"12\" version"` |
| `is:missing` | is:missing finds the queue's tracks whose files are gone, and a smart playlist only finds tracks in the library |
| `sort:shuffle,album` | sort: and pick: take … random and shuffle only go last, without “-” |
| `per:genre` | per: takes artist, albumartist, composer, album or work, and how many of each, e.g. per:composer=2 |
| `by:albums` | by: takes work, album, track, whole-work or whole-album |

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

In the rule of a smart playlist:

| Syntax | Meaning |
|---|---|
| `sort:key`, `sort:-key,key` | the order the tracks play in |
| `pick:key` | the order they're picked in for `limit:` |
| `per:key`, `per:key=2` | at most one, or two, of what `by:` takes as one for each composer, artist, album artist, album or work |
| `limit:20`, `limit:2h` | at most 20 of what `by:` takes as one, or two hours of them |
| `by:unit` | what goes together: `work`, `album`, `track`, `whole-work` or `whole-album` |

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
| `catalogue` | a catalogue number of the work, such as bwv1047, or a range: bwv1046..1051 |
| `genre` | the genre |
| `grouping` | the grouping |
| `label` | the record label |
| `catno` | the catalogue number of the release |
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
| `plays` | how many times it was played, all time; `plays@-26w` counts the plays of the last 26 weeks, or of another time back from now, up to a year |
| `played` | when it was last listened to, for 30 seconds or more |
| `favorited` | when it was marked with the heart |
