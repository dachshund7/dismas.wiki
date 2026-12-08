A smart playlist picks its tracks from your library by a rule, each time you open it or play it. The rule is written in the [search syntax](Search-syntax-examples), and can end with words that choose which of the matching tracks play and in what order: `sort:`, `pick:`, `per:`, `limit:` and `by:`.

> **Which version:** **Recently Played**, **Most Played** and **Not Heard Lately** came with 2026.11, and smart playlists of your own with 2026.12. [CHANGES.md](https://github.com/dachshund7/dismas/blob/main/CHANGES.md) says what each release added to them.

- [Making and editing one](#making-and-editing-one)
- [Examples](#examples)
- [The built-in smart playlists](#the-built-in-smart-playlists)
- [How the queue follows a smart playlist](#how-the-queue-follows-a-smart-playlist)
- [What goes together: `by:`](#what-goes-together-by)
- [The order: `sort:` and `pick:`](#the-order-sort-and-pick)
- [How many of each: `per:`](#how-many-of-each-per)
- [How much: `limit:`](#how-much-limit)
- [How a rule differs from a search](#how-a-rule-differs-from-a-search)
- [Where rules are kept](#where-rules-are-kept)
- [In short](#in-short)

## Making and editing one

A smart playlist of your own starts from one of these:

- **New Smart Playlist**, the button beside the smart playlists on the **Playlists** page.
- **Save Search as Smart Playlist…**, in the menu of the **Albums** or **Works** page, which starts from what the page shows, with the composer or performer picked beside the search, and the favorites when **Show Only Favorite Albums** (or Tracks, or Works) is on.
- **Edit a Copy…**, in the menu of **Recently Played**, **Most Played** or **Not Heard Lately**, which starts from its rule.

As you type a rule, the editor checks it and says what it finds, such as "20 of 143 albums · 21 hours", with the names of the first ones. **Examples** has rules to start from, and **Search Syntax**, in the main menu, lists every field and directive. A smart playlist can also have a description, which its row on the **Playlists** page shows in place of the rule.

The menu of a smart playlist of your own, on the **Playlists** page, has:

- **Play**, which plays the tracks the rule picks now, in place of the queue, with an Undo.
- **Open as a Search**, which searches the **Albums** or **Works** page for what the rule matches, without its `sort:`, `pick:`, `per:`, `limit:` and `by:`.
- **Edit…**, to change its name, its rule, its description or **Keep Going**.
- **Export…**, which saves the tracks it picks now as an M3U8 file.
- **Keep a Copy in the Export Folder**, which keeps such a file up to date, unless the rule picks at random (`shuffle` or `random`); see [Playlists](Playlists#keeping-copies-up-to-date).
- **Delete…**, which moves the smart playlist's file to the trash. Its tracks stay where they are.

## Examples

| Rule | Plays |
|---|---|
| `is:favorite sort:-favorited by:track` | the tracks marked with the heart, the last marked first |
| `added:-1m sort:-added by:whole-album` | the albums added in the last month, the newest first |
| `-has:played by:album` | the tracks you've never played, album by album |
| `plays:0 added:-1y sort:added by:album` | what you haven't played yet of the tracks added in the last year, in the order the albums came in |
| `genre:rock sort:artist pick:-plays limit:50 by:track` | the 50 rock tracks you've played the most, in the order of their artists |
| `plays@-1m:1.. pick:-plays@-1m limit:50 by:track` | the 50 tracks you've played the most in the last month, the most played first |
| `composer:bach pick:shuffle limit:2h by:whole-work` | two hours of Bach, each work whole and in order, picked as the shuffle picks, so more likely what you haven't heard lately |
| `has:work pick:played limit:2h by:whole-work` | two hours of the works you heard longest ago |
| `is:favorite-work sort:random by:whole-work` | the works marked with the heart, each whole, in any order |
| `catalogue:bwv1046..1051 sort:recorded by:whole-work` | each recording of the Brandenburg Concertos that you have, the oldest first |
| `pick:shuffle limit:1 by:whole-album` | an album, picked again each time you open the smart playlist. It takes the place of **Play a Random Album**, which the menu of the **Albums** page had before 2026.12 |
| `has:work pick:shuffle per:composer limit:2h by:whole-work` | two hours of works, each by another composer, picked as the shuffle picks |

## The built-in smart playlists

**Recently Played**, **Most Played** and **Not Heard Lately** pick their tracks from the library by rules too, which **Edit a Copy…** starts from:

| Smart playlist | Its rule | Plays |
|---|---|---|
| **Recently Played** | `has:played sort:played pick:-played limit:100 by:track` | the 100 tracks heard last, in the order you heard them |
| **Most Played** | `plays@-26w:1.. sort:-plays@-26w,played pick:-plays@-26w,-played limit:100 by:track` | the 100 tracks played the most in the last 26 weeks, the most played first. Of those played as often, the ones heard last are picked, and they play in the order you heard them, so a work you heard through keeps its movements in order |
| **Not Heard Lately** | `plays:3.. played:<-61d pick:-plays,played limit:100 by:track` | of the tracks played 3 times or more, but not in the last 61 days, the 100 played the most, and of those played as often, the one heard longest ago first |

As they pick from the library, they leave out the tracks played from outside your music folders, and those in folders that are left out or unavailable.

## How the queue follows a smart playlist

**Play** puts the tracks of a smart playlist of your own in place of the queue. What happens next depends on whether its rule has a `limit:` or a `per:`.

### Without `limit:` or `per:`: taking in new tracks

While the queue follows such a smart playlist, the new tracks in your music folders that its rule matches, such as an album you rip or download, join the queue:

- They go at the end of the queue, or, while the queue is shuffled or plays in the rule's `shuffle` or `random` order, they're mixed in after the playing track.
- A file you tag again, or rename as you tag it, joins the queue once the rule matches it and didn't before. A track you removed from the queue stays out.
- When more than 300 tracks come at once, as when you add a music folder, they wait, even across a restart, until you add them with **Add** in the toast that says they've come, or with **Add *n* New Tracks** in the menu of the Queue's row on the **Playlists** page.
- A playlist saved from such a queue takes in the new tracks at its end too, even while other tracks play in the queue.

### With `limit:` or `per:`: Keep Going

A rule with a `limit:` or a `per:` doesn't take in new tracks, as each would have to push another one out. Instead, **Keep Going**, in the smart playlist's editor, makes it endless:

- As the queue is about to end, the rule picks more of the tracks the queue doesn't have yet, such as two more hours of works with `composer:bach pick:shuffle limit:2h by:whole-work`.
- **Play**, after the queue ended, even after a restart, picks more and goes on, and starts the queue over only when the rule has nothing left to pick.
- With **Repeat All Tracks** or **Repeat the Current Track**, the queue never ends, so nothing is added.
- If you add all the tracks of such a smart playlist to the queue while the queue is the selected playlist, with **Add to Queue** or **Play Next** where its tracks show, it picks more tracks once those in the queue have played, whether the queue followed another endless smart playlist or none.

### Telling picked tracks apart, and stopping

While the queue follows a smart playlist, each track its rule put in has a sparkle at the end of its row, with "Picked by “…”" in its tooltip and for screen readers, which tells it apart from the tracks you added.

The queue stops following when you:

- choose **Stop Adding New Tracks** in the menu of the Queue's row or of the playlist pane's title, or **Stop** in the toast about new tracks;
- play something else, remove all its tracks with **Remove All Tracks**, or remove the last track that the rule put in (Undo puts back the tracks and the following);
- delete the smart playlist, or change its rule.

A playlist saved from the queue stops following with **Stop Adding New Tracks** in the menu of its row or of the pane's title, when you remove all its tracks with **Remove All Tracks**, and when the smart playlist is deleted or its rule changes.

## What goes together: `by:`

| Rule | Takes as one |
|---|---|
| `by:work` | the matching tracks of a recording of a work, together and in order, and each other track on its own. A rule without `by:` takes this |
| `by:album` | the matching tracks of an album |
| `by:track` | each matching track on its own |
| `by:whole-album` | each album with a matching track, with all its tracks, as the **Albums** page plays it |
| `by:whole-work` | each recording of a work with a matching track, with all its tracks, as the **Works** page plays it, and each matching track that isn't part of a work, on its own. With `has:work`, only works |

`sort:`, `pick:`, `per:` and `limit:` act on what `by:` takes as one, so its tracks stay together and in order. In a library without works, `by:work` and `by:whole-work` take each track on its own.

A whole album or work is taken when any of its tracks matches, as the **Albums** page shows an album. So `-played:-1y by:whole-work` gives each work with a movement you haven't heard in the last year, even if you heard its other movements last week.

## The order: `sort:` and `pick:`

`sort:` is the order the tracks play in, and `pick:` the order they're picked in for `per:` and `limit:`, when it isn't the order they play in. Both take the same keys:

| Key | Orders by |
|---|---|
| `album`, `artist`, `composer`, `title`, `file-name` | the names, as the playlist's **Sort** menu orders them. As the last key, `artist` puts each artist's albums in the order they were recorded |
| `recorded` (or `year`), `original`, `released` | the album's date, as the sorts **Recorded**, **Original Release** and **Released** go by it; see [which tags the dates come from](Search-syntax-examples#which-tags-the-dates-come-from) |
| `composed` | when the work was composed, from the start of its span: 1726/1731 sorts as 1726 |
| `added`, `played`, `favorited` | when it was added, last heard, or marked with the heart |
| `plays`, `length`, `track`, `disc`, `bitrate`, `samplerate`, `bitdepth`, `channels` | the number |
| `plays@-26w` | the plays of the last 26 weeks, or of another time back from now, up to a year |
| `shuffle` | the shuffle's order, which goes by what you've heard |
| `random` | any order |

- `-` before a key runs it the other way: `sort:-added` is the newest first. A key after a comma orders what the keys before it leave tied: `sort:-added,album`.
- `shuffle` and `random` go last, and without `-`.
- With only one of `sort:` and `pick:`, the other goes by the same keys. With neither, the tracks play in album order. So `pick:-plays limit:50 by:track` plays the 50 tracks played the most, the most played first, while `sort:album pick:-plays limit:50 by:track` plays the same tracks in album order.
- A key orders what `by:` takes as one, not the tracks inside it: with `by:album`, `sort:-added` puts the album added last first, and each album's tracks stay in order. Album order settles what's still tied, and always runs forward.
- What has no value for a key goes last, whichever way the key runs: with `pick:played`, the tracks you've never played come after all the others.
- When `by:` takes several tracks as one, `plays` and `plays@` go by the most played of them, `played` and `favorited` by the latest, `added` by the earliest, `length` by them all together, `recorded`, `original` and `released` by their album, and the other keys, such as `composed`, by the first track.
- `composer` puts each composer's works in the order of their catalog numbers, whichever way the **Works** page sorts them, so that a rule picks the same tracks whatever the page shows.

## How many of each: `per:`

`per:` keeps at most one of what `by:` takes as one for each composer, artist, album artist, album or work, as they're picked. `per:composer=2` keeps two of each, and it takes up to 1000.

| Rule | Plays |
|---|---|
| `has:work pick:shuffle per:composer limit:2h by:whole-work` | two hours of works, each by another composer, picked as the shuffle picks |
| `composer:bach has:work pick:-plays per:work by:whole-work` | the recording you've played the most of each work by Bach, the most played first |
| `added:-1y pick:-added per:artist=2 by:whole-album` | the last two albums of each artist among those added in the last year, the newest first |

- `per:` takes `artist`, `albumartist`, `composer`, `album` or `work`. It goes by the first track of what `by:` takes as one, and by its first artist, album artist or composer, so a work by two composers counts for the first.
- What has no value for the key, such as a track without a composer, isn't counted, and is always kept.
- `per:work` counts a work and the arrangements the **Works** page lists under it as one.
- `per:` keeps them in the order of `pick:`, before `limit:` takes its share, so with `pick:shuffle` the ones it keeps change each time.

## How much: `limit:`

- `limit:20` takes 20 of what `by:` takes as one: 20 albums with `by:album`, 20 tracks with `by:track`.
- `limit:2h` takes two hours of them. It takes lengths as `length:` does, such as `90min` or `1h30min`. It goes through them in the order of `pick:`, and passes over one that would go past the limit, so a shorter one after it can still be taken. When none fits, the first comes alone.
- With **Keep Going**, a rule with a `limit:` or a `per:` picks more as the queue is about to end; see [With `limit:` or `per:`: Keep Going](#with-limit-or-per-keep-going).

## How a rule differs from a search

A rule is read more strictly than a search, so that it keeps meaning what it meant when you saved it. The editor doesn't save a rule with a mistake, and the line under the rule says what's wrong:

| Rule | What the line says | Why, and what to write |
|---|---|---|
| `composer:` | This isn't finished | A search leaves it out while you type, but a rule would keep it |
| `re: bach` | re: isn't a field | A word with a colon goes in quotes: `"re:" bach` |
| `composr:bach` | composr: isn't a field | A search looks for it as text, and asks whether you meant `composer:` |
| `title:what?` | Put a value with “?” in quotes | `title:"what?"`. The same goes for `*`, `@`, `[` and `]` |
| `12" version` | Quotes go around a phrase; to search for a quote, put a backslash before it in a phrase, e.g. "12\\" single" | `"12\" version"` |
| `is:missing` | is:missing finds the queue's tracks whose files are gone, and a smart playlist only finds tracks in the library | |
| `-sort:title` or `bach OR by:album` | sort:, pick:, per:, limit: and by: apply to the whole smart playlist, so they can't be after “-” or NOT, or among terms with OR | |
| `sort:shuffle,album` | sort: and pick: take a field with numbers or dates, album, artist, composer, title or file-name; random and shuffle only go last, without “-” | `sort:album,shuffle` |
| `per:genre` | per: takes artist, albumartist, composer, album or work, and how many of each, e.g. per:composer=2 | |
| `by:albums` | by: takes work, album, track, whole-work or whole-album | `by:album` |

## Where rules are kept

Each smart playlist of your own is a `.rule` file, of JSON, beside your saved playlists, in `~/.local/share/dismas/playlists/`, or in `~/.var/app/io.github.dachshund7.Dismas/data/dismas/playlists/` for the Flatpak. Saved playlists and smart playlists share their names: no two can have the same one.

## In short

| Syntax | Meaning |
|---|---|
| `sort:key`, `sort:-key,key` | the order the tracks play in |
| `pick:key` | the order they're picked in for `per:` and `limit:` |
| `per:key`, `per:key=2` | at most one, or two, of what `by:` takes as one for each composer, artist, album artist, album or work |
| `limit:20`, `limit:2h` | at most 20 of what `by:` takes as one, or two hours of them |
| `by:unit` | what goes together: `work`, `album`, `track`, `whole-work` or `whole-album` |

For the search terms, operators and all 44 fields you can use in a rule, see [Search syntax examples](Search-syntax-examples#in-short).
