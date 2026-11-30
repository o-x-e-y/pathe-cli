# pathe-cli

**What's on at Pathé, without the app.** `pathe` reads the public programme of
every Pathé cinema in the Netherlands. It prints a day's programme, when and
where a film plays, and the strands that are easy to miss: In the Picture,
Pride Night, classics, ladies' night and opera. It also lists what's new and
what's coming soon. You can filter by cinema or by start and end time, and add
booking links. The output is Markdown you can paste into a chat or a note. No
account, no key: it reads the programme and never books.

```
$ pathe arthouse -c helmond --days 21
## In the Picture — Pathé Helmond

**zondag 13 september 2026** — Fuori
115 min · -12 jaar · OV · Drama
  18:45–21:00  —  zaal 1

**maandag 14 september 2026** — Primavera
110 min · -12 jaar · OV · Biografie, Drama
  19:00–21:10  —  zaal 3
```

## What it does

| command | |
|---|---|
| `pathe programme [date]` | the day's programme |
| `pathe film <titel>` | when and at what times one film plays |
| `pathe where <titel>` | which cinemas play it at all — one request |
| `pathe arthouse` | the In the Picture strand (Sunday and Monday, ~19:00, changes every two weeks) |
| `pathe pride` | Pride Night (Wednesdays, about monthly) |
| `pathe classics` | re-releases: they play briefly, so they get their own list |
| `pathe tagged <tag>` | any other strand: `ladiesnight`, `horrornight`, `operaencore`, ... |
| `pathe new` | what Pathé flags as new (roughly the last week's releases), next 7 days |
| `pathe upcoming` | coming soon |
| `pathe search <titel>` | find a title and its slug |
| `pathe info <titel>` | director, cast, Kijkwijzer, synopsis and a trailer for one title |
| `pathe cinemas` | all 31, with the formats each one has |
| `pathe cinema <slug>` | one cinema: address, halls, seats, services |

`pathe --help` documents the strands, the filters, the time flags and the date
syntax in full.

The commands that print screenings (`programme`, `film`, `tagged` and its
aliases, `new`) also take:

- `--links` — the booking URL at the end of each row, bare so it copies cleanly.
  The tool still books nothing; it prints the link Pathé hands out.
- `--starts-after HH:MM` and `--ends-before HH:MM` — `19:00`, `9:30`, `19`, or
  `24:00` for the end of the day, inclusive, on the screening's own day: a
  22:00–00:40 screening ends tomorrow and fails `--ends-before 23:30`. There is
  no `--starts-before` on purpose: when you are out depends on when the film
  ends, and a 90-minute film and a three-hour one differ exactly there. What
  the window drops is counted on the `gefilterd:` line.

```
$ pathe programme -c helmond --links --starts-after 21
```

## Notes

Favourite cinemas come from `~/.config/pathe/settings.json`:

    { "favorites": ["helmond", "tilburg-stappegoor"] }

They are what `-c` overrides and what `-f` selects. Entries resolve the same way
`-c` values do, so the bare name works. Order of precedence: `-c`, then
`PATHE_CINEMAS`, then this file, then the built-in four.

**No account, no key, no booking.** Every endpoint used is an unauthenticated
`GET` on `www.pathe.nl/api`. Nothing here can reserve a seat.

**Format is per screening, not per film.** The same title plays 4DX at 15:15 and
flat at 20:15, so IMAX / 4DX / 3D / ScreenX / Dolby are printed on the row, and
the header lists what the day offers. A `—` is a plain digital screening.

**Dubs and kids' films are filtered by default**, and what went is listed after
`gefilterd:`. A dub is recognised by its title — `(NL)`,
`(Nederlands gesproken)`, `(Nederlandse versie)` — and *not* by the `nlnl`
language code, because Dutch-language originals like André Rieu and Golden
Earring Live are `nlnl` too and should stay. `--include-dubs`, `--include-kids`
and `--all` turn the filters off; `pathe film` never filters, since asking for a
title by name means that title.

**Default cinemas** are Helmond, Eindhoven, Tilburg Centrum and Tilburg
Stappegoor. Override per call with `-c`, or globally with `PATHE_CINEMAS`.

**Caching.** Catalogue 6 h, showtimes 30 min, under `~/.cache/pathe`. A cold
four-cinema day costs ~5 s; the same query again is instant. `--no-cache` skips
it, `--clear-cache` empties it.

## JSON

`--json` works with every command, on either side of it, and prints the same
data as the Markdown: UTF-8, two-space indent, English keys, deterministic
order, a trailing newline. Empty results are still valid JSON, with empty lists.
It exists for composing with other tools; the Markdown is what you read.

A screening:

```json
{
  "date": "2026-09-13",
  "start": "2026-09-13T19:50",
  "end": "2026-09-13T22:35",
  "hall": "2",
  "formats": [],
  "version": "OV",
  "notes": ["met pauze"],
  "booking_url": "https://s.pathe.nl/nl/V0014S52519/booking"
}
```

`booking_url` is always there, with or without `--links`, and `null` when Pathé
has none. A film:

```json
{
  "slug": "fuori-52683",
  "title": "Fuori",
  "runtime_min": 115,
  "rating": "-12 jaar",
  "genres": ["Drama"],
  "directors": ["Mario Martone"],
  "strands": ["In the Picture"],
  "release": "2026-06-18",
  "coming_soon": false
}
```

The day-based commands nest them as `cinemas[] → films[]` (`days[]` for
`film`), each entry `{date, film, screenings}`. What the filters removed is
`filtered: {dubs, kids, outside_time_window}`; the other title matches `film`,
`where` and `info` mention are `also_found: [{title, slug}]`. Errors still go
to stderr with exit code 2.

    pathe --json programme -c helmond | jq -r '.cinemas[].films[].film.title'

## Install

```nix
{
  inputs.pathe-cli.url = "github:oxey/pathe-cli";

  # then either
  environment.systemPackages = [ inputs.pathe-cli.packages.${system}.default ];
  # or via the overlay
  nixpkgs.overlays = [ inputs.pathe-cli.overlays.default ];
}
```

```sh
nix run .            # without installing
nix develop          # dev shell; src/ is already on PYTHONPATH
pytest               # 289 tests, fully offline
```

## Why the fanout stays small

Pathé has no bulk-showtimes endpoint, and `?date=` on the cinema endpoint is
silently ignored. But `/api/cinema/<slug>/shows` returns the **entire** horizon
in one request, and every cell already carries its tags, language versions and
kids flag. So filtering happens on that matrix, before any showtime request, and
only surviving cells cost a round trip — no date is ever polled blindly. A
strand query like `arthouse` touches a handful of cells; `upcoming` needs no
fanout at all.
