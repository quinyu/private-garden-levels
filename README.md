# Private Garden levels and solutions

The levels of the puzzle games *Private Garden* (levels 01 to 150, and the special levels cho-muzu01 to
cho-muzu12), *Private Garden 2* (pg2-001 to pg2-231, and the lessons pg2-lesson01 to pg2-lesson12) and *Private
Garden 3* (pg3-001 to pg3-168, and the lessons pg3-lesson01 to pg3-lesson12), decoded from screenshots, each with its
best known solution: 585 levels, every one solved.

- `levels/NAME.txt`: a level.
- `solutions/NAME-solver.txt`: its best known solution, played through in the game. Its second line says how it was
  found and whether it is proven shortest.
- `solutions/NAME-WHAT.txt`: an alternative (a longer route, the hint's route, an earlier solution); its header says
  what it is an alternative to.

A move is one input: a whole glide or roll counts as one move.

`diagrams/NAME/`: the best solution drawn step by step (see Diagrams below).

`HANDBOOK.md`: the game's rules, the habits that make solving work, and the notation, for a reader learning the game.

## Diagrams

`diagrams/NAME/NAME-steps-1.png`, `-2.png`, ...: the level's best solution (`solutions/NAME-solver.txt`) drawn step by
step, six pictures a sheet (three on a wide board), every position replayed by the rules. The square alternates
(`solutions/NAME-square.txt`, `NAME-square-hole.txt`: routes made to clear a 2×2 square, mostly where the hint asks for
one and the best makes none; 54 files) are drawn beside them as `diagrams/NAME/NAME-square-steps-1.png`, ... and
`NAME-square-hole-steps-1.png`, ..., every sheet under an amber band saying it is a square alternate, how many squares
it clears, and the best solution's file and length. The first picture is the
start; then one picture for each run of one piece's moves, ended by a move that changes a piece's state (a merge, a
fall, freezing or thawing, a clear, a filled pit), showing the board after it.

- Title: the steps and the piece; under it each move's arrow and the cell it ended on (chess names), then what
  happened (merges, falls, what is gone, ground broken or filled).
- The moving piece's start is boxed in red; each move is a red arrow numbered with its step. A single going through a
  warp: an arrow into the entry warp, a dotted jump to the other warp, an arrow out of it. The pieces the run's last
  move cleared are outlined dashed where they stood.
- Girls: tiles in their colour (Mikan orange, Biwa cyan, Kurumi green, Momo pink, Karin pale yellow, Lemon white,
  Saya blue, Natsumi red; in Private Garden 1 brown-haired, blonde, dark-haired, pink-haired and tanned are drawn as
  Mikan, Biwa, Kurumi, Momo and Karin), numbered within their colour in reading order at the start (the legend under
  the first title says where each started); a pair's blocks joined by a bar. A fallen piece is drawn darker, a piece
  standing on one inset over it, a frozen girl with a pale blue rim.
- Other pieces: ♂ a boy (male), ⚣ a gay tile, ⚢ a lesbian tile, `car` a car, `GO` a box (a standing trampoline), grey
  and cyan discs balls and ice balls, black discs bombs showing their count.
- Ground: green wall, light grey outside, tan floor, pale blue ice, dark grey pit, damaged floor and ice in deeper
  shades marked with their stage (`1` to `6`), purple `@` a warp, yellow `^` a trampoline; `filled` marks a pit
  filled since the start.

## Level files

Sections, each under its own heading line, rows written from the top of the board down:

- `ground`: one character a cell. `#` wall, a space outside the board, `.` floor, `_` ice, `O` pit, `1` `2` `3`
  damaged floor (`3` the last stage, rubble), `4` `5` `6` damaged ice (`6` the last stage), `@` a warp (two in a
  level, sending a piece to each other), `^` a trampoline (Private Garden 3, pg3-002: standing in a pit, or a
  red-striped raised "GO" box that never moves, pg3-006; a single
  moving onto it is thrown 5 cells on, over anything, and comes down on the fifth, whatever it is, a wall or a
  standing piece cutting it short; a pair steps onto it as onto floor), `?` ground hidden under a piece that never moves.
- `pieces`: each piece its own letter on every cell it covers, `.` elsewhere. A piece wholly over pits is down in
  them (fallen); one with any block on ground is held up by it.
- `fallen` (pg2-114, pg3-001): a second grid like `pieces`, for a piece lying in a pit under another.
- `legend`: piece letters to kinds: `girl1` to `girl8` (one a colour), `male`, `car`, `ball`, `iceball`, `gay` (a
  gay tile), `lesbian` (a lesbian tile; `frozen-lesbian` one frozen), `trampoline` (Private Garden 3, pg3-004: a standing trampoline, a box that moves as a car and is a
  trampoline once moved into a pit), `bomb1` to `bomb35` (Private Garden 3: a bomb showing that count, written in moves files by the count, 1 to 9, then `a` to `z` for 10 to 35; it counts down with each of its
  own moves, and showing 1 it goes one cell, on ice or not, and explodes there, leaving a pit; into a pit, whatever its
  count, it explodes at once, the pit staying a pit).
- `hint` (Private Garden 2 and 3; Private Garden 1 has none): the designers' hint, for people, always the last
  section: nothing after its heading is part of the board. A `source:` line (where the text comes from and whether it
  was checked against the game's screenshot), then `ja:` and the Japanese as in the game, line for line, then `en:`
  and an English translation. Files are UTF-8.

Girl colours: girl1 brown-haired (in Private Garden 2 Mikan, orange frame), girl2 blonde (Biwa, cyan), girl3
dark-haired (Kurumi, green), girl4 pink-haired (Momo, pink), girl5 tanned (Karin, pale yellow); in Private Garden 3
also girl6 Lemon (white frame), girl7 Saya (blue) and girl8 Natsumi (red).

## Solution files

One move a line: the piece's kind letter, one of its cells as `x y`, and a direction `U` `D` `L` `R`.

- Kind letters: `F` girl1, `G` girl2, `K` girl3, `J` girl4, `N` girl5, `S` girl6, `T` girl7, `+` girl8, `~` a standing trampoline, `M` male, `C` car,
  `B` ball, `I` ice ball, `H` gay tile, `1` to `9` a bomb showing that count, `a` to `z` one showing 10 to 35.
- Cells: `x` the column from the left edge, `y` the row from the bottom edge, both counted from 0 at the grid's edge.
  With the walls on the edges, `x` is the chessboard file (A = 1) and `y` the rank: `3 6` is C6.
- Lines starting with `#` are comments. The first, `# level NAME, board HEX`, ties the file to its level's board.
- `# SAT prover, stage N ...` lines record each run of the SAT prover on the level (a formula asking whether a
  solution of at most T moves exists): the formula's size, the solver's answer and time, partial results too
  ("no answer in 1,800 s"); a level proven shortest that way says so in a `# Proven shortest ... by the SAT
  prover` line, with its checked proof's details.

Example, level 06 (5 moves): `F 3 6 D` moves the girl pair on C6-D6 down one cell.
