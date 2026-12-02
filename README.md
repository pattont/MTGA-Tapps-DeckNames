# Tapps Tracker deck names

This repository holds the opponent deck-names file that
[Tapps Tracker](https://tappstracker.com) downloads. Tapps uses it to name the deck
your opponent is playing from the cards they show during a game, such as
"Orzhov Lifegain" or "Mono-Red Aggro". It needs no account and no AI key.

The tracker's code lives in [MTGA-Tapps](https://github.com/pattont/MTGA-Tapps).
This repository only publishes the file.

## What is here

| File | What it is |
| --- | --- |
| `deck_names.json` | The deck-names file (schema 1): ladder deck lists for each Arena format's current meta period, naming rules, role card lists and colour cut-offs. |
| `SOURCES.txt` | Where the data comes from, with MTGOFormatData's licence. |

Both are rebuilt every day.

## How Tapps uses it

- The tracker downloads `deck_names.json` from this repository at most once a day:
  `https://raw.githubusercontent.com/pattont/MTGA-Tapps-DeckNames/main/deck_names.json`.
  It asks with the ETag of its last copy, so an unchanged file is not sent again.
- That request is all it sends. Nothing about your games, decks or account leaves
  your computer.
- Every copy of the app ships a copy of the file, so naming works offline and before
  the first download. If a download fails or doesn't pass the tracker's checks, the
  tracker keeps the last good copy.
- **Settings → Deck naming** turns the download off. Naming goes on with the copy
  you have.

## How it is made

A build script in the tracker's repository (`scripts/build_deck_names.py`) makes the
file every day. New ladder periods start on Tuesdays, and their lists fill in
through the week, so each day's file names more decks.

- **It checks its own work before publishing.** For each format, the names the new
  file gives must match the ladder's own names often enough on sample hands. A format
  must also not lose half its names compared with the last file. A format that fails
  keeps its previous lists, and a build that fails outright publishes nothing.
- **Only that daily build commits here.** Pull requests are not used.
- **Where to change things:**
  - To change a rule, add an alias or report a wrong name, open an issue or pull
    request on [MTGA-Tapps](https://github.com/pattont/MTGA-Tapps). The rules live in
    its `deck_rules/` folder.
  - To fix a single name in your own history, use the app: **Change** on a game page
    renames one match, and **Rename** on a matchup page renames a deck everywhere.

## Sources and thanks

- Ladder deck lists and archetype names: [untapped.gg](https://untapped.gg) ladder
  data.
- Naming rules and role card lists:
  [MTGOFormatData](https://github.com/Badaro/MTGOFormatData), under the MIT licence
  (the full text is in `SOURCES.txt`).
- Tapps's own rules and aliases from the tracker's `deck_rules/` folder.

Tapps Tracker is not affiliated with or endorsed by Wizards of the Coast,
untapped.gg or MTGOFormatData.
