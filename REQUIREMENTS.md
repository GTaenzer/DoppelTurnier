# Weihnachts Doppel Turnier: Requirements

Status: 2026-12-09. Implementation: `index.html` (single file, no server needed).
Sections 1 to 7 are requirements stated by the user. Section 8 lists decisions made during implementation that still need confirmation.

## 1. General

- Single page app that runs in the browser without an HTTP server (opened via `file://`).
- Content and user interface are in German.
- Title: "Weihnachts Doppel Turnier".
- The first page contains inputs that determine the number of further pages.
- The other pages are sub pages that are activated through a side menu.

## 2. State, download and upload

- The state can be downloaded at any time.
- The state can be uploaded at any time. An upload overwrites the current state completely.
- The file format is text/Markdown so that it can be edited by hand and uploaded again.
- The current state is also saved automatically in the browser. If something crashes, the page loads the last saved state.

## 3. Pages and menu

- First page: setup with two player lists (group A, group B).
- One page per round. It shows the matches and has inputs for the results.
- One page with the current standings, containing three lists: all players, group A only, group B only.
- The number of round pages depends on the player lists on the first page.
- Menu colours for round pages: all results entered = green, not enough inputs = red.
- Results always reflect the current state (the standings include every result entered so far).

## 4. Tournament rules

- Players are split into two groups (A and B), entered as two lists on the first page.
- It is a doubles tournament (two teams of two players per match).
- Each member of group A plays against each member of group B.
- Each member of group A plays with (as partner of) each member of group B.
- Each member of a group plays against each other member of the same group.
- A match is never repeated in the same constellation. If constellations have to recur, the same match must not be repeated.
- Win = 1 point, draw (remis) = 0.5 points.
- Ties in the standings are fine (no tiebreaker needed).

## 5. Rounds, tables and schedule generation

- Up to 8 tables per round. A player can only play at one table per round.
- With 8 tables up to 16 players per group can play in each round. For the current size of 12 per group every player must be able to play in every round.
- A group size of 12 is enough for now, but it must not be hard coded as a limit.
- The number of rounds must not exceed the size of the larger group.
- Because of that cap the smaller group has to repeat some constellations. The choice of these repeats is random, so that all players play.
- Suggested approach (implemented): index shifting. The index of the partner and the index of the opponent are moved each round, in different directions.

## 6. Results input

- Each match has a result input on its round page.
- A round counts as complete (green) when every match of the round has a result.

## 7. Standings

- Points per player: win 1, draw 0.5, loss 0.
- Three lists: all players, group A, group B.
- The standings are always based on the results entered so far.

## 8. Decisions made in the implementation (please confirm)

- Teams are mixed pairs (one player of group A and one of group B). This is how "plays with" was interpreted.
- A result is two numeric scores per match (0 to 999). The higher score wins, equal scores are a draw. A match counts once both scores are entered.
- File format v2 (Markdown with front matter `version`, `title`, `seed`, sections `# Gruppe A`, `# Gruppe B`, `# Ergebnisse`, result lines such as `Anna + Cora | Ben + Dirk | 6:4`). The schedule is derived from the lists and the seed, it is not stored.
- Results belong to the two teams of a match, not to a round number, so they survive list edits as long as the match still exists.
- "Random" is a seeded random value ("Zufallswert", saved in the file, new variant via a button) so that the same lists always give the same schedule.
- Group limit: 16 players per group (2 per table times 8 tables). Names: up to 40 characters, no `|` or `+`, unique across both groups.
- Standings page is one page with three tables.
- Upload accepts `.md`, `.markdown` and `.txt` files up to 1 MiB.

## 9. Known limitations and open points

- Not every opposition pair can occur within the allowed number of rounds. The setup page reports how many were reached. For example 4 + 4 players in 4 rounds: either all A against B pairs or all same group pairs can be covered, not both. Typical result for 12 + 12: all partner pairs and all same group pairs, A against B 118 of 144.
- With an odd group size one player per group pauses per round, and not every partner pair is reached (for example 6 of 9 for 3 + 3).
- Not yet verified in a real browser: screens, menu colours, download and upload buttons, browser autosave. Logic was tested with Node.
- Open question: priority between "everyone plays every round" and "every pairing at least once" (currently the former, as required in section 5).
