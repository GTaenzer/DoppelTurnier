# Weihnachts Doppel Turnier: Requirements

Status: 2026-12-09. Implementation: `doppelturnier.html` (single file, no server needed).
Sections 1 to 8 are requirements stated by the user. Section 9 lists decisions made during implementation that still need confirmation.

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
- Points per player are configurable on the setup page: "Niederlage: X Punkte", "Unentschieden: Y Punkte", "Sieg: Z Punkte". Defaults: loss 0, draw 0.5, win 1.
- Ties in the standings are fine (shared place). Since 2026-12-17 this is the default of a setting, see section 8.

## 5. Rounds, tables and schedule generation

- Up to 16 tables per round (changed from 8 on request, anybody who needs more has to invest more). A player can only play at one table per round.
- With 16 tables up to 32 players per group can play in each round. For the current size of 12 per group every player must be able to play in every round.
- A group size of 12 is enough for now, but it must not be hard coded as a limit.
- The number of rounds must not exceed the size of the larger group.
- Because of that cap the smaller group has to repeat some constellations. The choice of these repeats is random, so that all players play.
- Suggested approach (implemented): index shifting. The index of the partner and the index of the opponent are moved each round, in different directions.

## 6. Not enough tables

- The setup page offers two options: 1. "Es stehen genug Tische zur Verfügung", 2. "Es stehen nur X Tische zur Verfügung" (X is an input).
- With option 2 an additional page is added. It shows which match is played on which table. Results can be entered there as well.
- Every round page gets a common part that shows which tables are in use (green = free, red = used).
- Every match on a round page has a drop down selector that connects the match to a table. This calls the match. The table is reserved (red) until the result of the match is entered.
- A match is never called twice.
- The drop down of a match only contains the tables that are available.
- The handling of the round pages stays the same (results can still be entered there).
- On the round pages a match is greyed out and cannot be called if a player of this match is already playing (greying out was preferred over marking it red).

## 7. Results input

- Each match has a result input on its round page.
- A round counts as complete (green) when every match of the round has a result.

## 8. Standings

- Points per player: loss X, draw Y, win Z (configured on the setup page, see section 4).
- Three lists: all players, group A, group B.
- The standings are always based on the results entered so far.
- "Bei Gleichstand" (equal standings points) is a setting on the setup page with three options:
  1. "Geteilter Platz" (default, as before).
  2. "Die höhere Punktedifferenz gewinnt. Danach die gewonnenen Punkte."
  3. "Die Anzahl der gewonnenen Punkte gewinnt. Danach die höhere Punktedifferenz."
- If all criteria of the chosen option are equal, the place is shared, as before. The option applies to all three lists.

## 9. Decisions made in the implementation (please confirm)

- Teams are mixed pairs (one player of group A and one of group B). This is how "plays with" was interpreted.
- A result is two numeric scores per match (0 to 999). The higher score wins, equal scores are a draw. A match counts once both scores are entered.
- File format v2 (Markdown with front matter `version`, `title`, `seed`, sections `# Gruppe A`, `# Gruppe B`, `# Ergebnisse`, result lines such as `Anna + Cora | Ben + Dirk | 6:4`). The schedule is derived from the lists and the seed, it is not stored.
- Results belong to the two teams of a match, not to a round number, so they survive list edits as long as the match still exists.
- "Random" is a seeded random value ("Zufallswert", saved in the file, new variant via a button) so that the same lists always give the same schedule.
- Group limit: 32 players per group (2 per table times 16 tables). Both limits come from one constant (`MAX_TABLES`). Names: up to 40 characters, no `|` or `+`, unique across both groups.
- Standings page is one page with three tables. The column and text use "Unentschieden" (formerly "Remis").
- Tie break: "Punkte" in the options 2 and 3 means the scores entered for the matches (for example the 6 and the 4 of 6:4), not the standings points. "Gewonnene Punkte" = sum of the own scores of all complete matches, "Punktedifferenz" = own scores minus the scores of the opponents. Please confirm this reading.
- Tie break places: players with identical criteria share the place and the next place is skipped (1, 1, 3). Inside a shared place the order is by name. The standings tables got two columns "Gewonnene Punkte" and "Punktedifferenz" (always shown), and a text line that names the active rule.
- Tie break in the file: front matter key `tiebreak` with `shared`, `diff-won` or `won-diff`; a missing key means `shared`, other values are rejected on upload. The label of option 3 was written with "gewonnenen" (grammar) instead of "gewonnen".
- Points: numbers from -99 to 99 with at most 2 decimals (comma or dot). Changing them recalculates the standings at once, entered results stay untouched. In the file: front matter keys `points-loss`, `points-draw`, `points-win` (missing keys mean the defaults).
- Tables: option 2 allows 1 to 16 tables. The call (match to table) is stored in the file in a section `# Tische` and the choice in the front matter (`tables: unlimited` or a number). Files without `tables` count as "enough tables".
- A called match keeps its table after its result is complete (history on the page "Tische"). Until the result is complete the call can be changed or withdrawn. A complete match cannot be called.
- If a table would be claimed by two open matches (for example after clearing a result), the latest call keeps the table.
- Calls that belong to a table number above the current number of tables are ignored until the number is raised again.
- The "Tische" page lists, per table, the matches that were called to it, in the order of the calls.
- "Already playing" means: the player is in another match that was called to a table and has no complete result yet (in this or any other round). The greyed out match shows which player is playing at which table. Without a limited number of tables nobody is "playing", so the check only exists in that mode.
- A greyed out match has a disabled drop down, so it cannot be called. Its result inputs stay usable. The rule is also enforced in the logic, not only in the user interface.
- A match that is already called keeps its drop down enabled so that its call can be withdrawn, even if it ends up in a clash (for example after a result was cleared or the file was edited by hand).
- Upload accepts `.md`, `.markdown` and `.txt` files up to 1 MiB.

## 10. Known limitations and open points

- Not every opposition pair can occur within the allowed number of rounds. The setup page reports how many were reached. For example 4 + 4 players in 4 rounds: either all A against B pairs or all same group pairs can be covered, not both. Typical result for 12 + 12: all partner pairs and all same group pairs, A against B 118 of 144.
- Large groups (up to 32 + 32): measured in Node, the schedule takes about 1 second to calculate (the setup page shows "Spielplan wird berechnet ..."). Coverage is a bit lower than for small groups, for example 32 + 32: all 1024 partner pairs, A against B 916 of 1024; 24 + 24: A against B 506 of 576 to 516 of 576 depending on the run. For odd group sizes a separate search makes sure everybody rests equally often. 192 schedules between 2 + 2 and 32 + 32 were checked for the rules in section 5.
- With an odd group size one player per group pauses per round, and not every partner pair is reached (for example 6 of 9 for 3 + 3).
- Not yet verified in a real browser: screens, menu colours, download and upload buttons, browser autosave. Logic was tested with Node.
- Open question: priority between "everyone plays every round" and "every pairing at least once" (currently the former, as required in section 5).
