(a little exercise in spec-driven development ;-) )

# Doppelturnier

A single page app to run a mixed doubles tournament (for example table tennis). It is one HTML file, runs in the browser without a server and needs no installation. The user interface is in German.

## Use it

Open `doppelturnier.html` in a browser (double click, `file://` is enough). Nothing is sent anywhere.

1. **Einstellungen:** enter the players of group A and group B (one name per line), choose whether there are enough tables, and set the points for a loss, a draw and a win.
2. **Runde 1 ... N:** one page per round with the matches and two score inputs per match. A round turns green in the menu when all results are entered, red otherwise.
3. **Tabelle:** current standings for all players, group A and group B.

## Features

- Every team has one player of each group. Every A/B pair plays together once (even group sizes), and the schedule tries to let everybody meet as opponents. The setup page shows how many pairings were reached.
- As many rounds as the larger group has players, everybody plays at most once per round, up to 16 tables per round (up to 32 players per group).
- The schedule is reproducible. A "Zufallswert" selects another variant.
- Limited tables: matches are called to a free table through a drop down on the round pages. A table counts as occupied until the result is entered, and a match with a player who is already playing cannot be called. An extra page "Tische" shows the matches per table.
- Configurable points per loss, draw and win (default 0, 0.5, 1).
- Configurable rule for equal standings points ("Bei Gleichstand"): shared place, or the higher score difference decides and then the scored points, or the scored points decide and then the score difference. If everything is equal the place is shared.

## Saving

- The state is saved automatically in the browser (`localStorage`) and restored after a reload or crash. The browser stores it per file path, so after moving or renaming the file use download and upload instead.
- "Zustand herunterladen" saves the state as a Markdown file, "Zustand hochladen" replaces the current state with such a file. The file can be edited by hand:

```markdown
---
version: 2
title: Weihnachts Doppel Turnier
seed: 1
tables: unlimited
points-loss: 0
points-draw: 0.5
points-win: 1
tiebreak: shared
---

# Gruppe A

- Anna
- Ben

# Gruppe B

- Cora
- Dirk

# Ergebnisse

Anna + Cora | Ben + Dirk | 6:4

# Tische

Anna + Cora | Ben + Dirk | 1
```

## More

See [REQUIREMENTS.md](REQUIREMENTS.md) for the requirements, the decisions made and the known limitations.
