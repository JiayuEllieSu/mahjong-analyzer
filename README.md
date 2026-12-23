# American Mahjong Analyzer

A C++17 command-line tool that analyzes 14-tile American Mahjong hands, ranks discards, and identifies useful draws.

## Which Tile Should I Discard?

In [Which Tile Should I Discard? Counting Completions in American Mahjong](docs/paper/Mahjong.pdf), I work through a hand where the best discard changes depending on whether I have one draw left or two.

[LaTeX source](docs/paper/Mahjong.tex) · [Example patterns](docs/paper/card.txt) · [C++ analysis code](hand_analyzer.hpp)

To reproduce the first row of the table in Section 5, run the following from the repository root.

```bash
make
./mahjong --patterns docs/paper/card.txt --all --lookahead --json \
  --hand "1B 1B 2B 2B 3B 3B 4B 4B 5B 5B RD E S W" \
  --visible "N N N"
```

Add one or two `J` tiles inside the `--visible` quotes for the other two rows.

## Build and test

```bash
make
make test
```

## Browser interface

Requires Python 3 (standard library only) and a C++17 compiler.

```bash
make web
```

Open http://127.0.0.1:8765 in your browser. Click tiles to add them to your hand
or to the visible pool, then remove them by clicking their rack entries.
Analysis updates automatically with 13 tiles (draw advice) or 14 tiles
(discard rankings), using the same C++ engine as the command-line interface.

For a different pattern file, build with `make` and run
`python3 web_server.py --patterns my_patterns.txt`. The server binds only
to the local computer and does not require a third-party service. Stop it
with Ctrl+C. By default, the browser uses demonstration patterns.

## Usage

```bash
./mahjong
```

Analyze a hand directly:

```bash
./mahjong --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B E"
```

Include visible tiles and show all discard options:

```bash
./mahjong --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B E" \
  --visible "8B J J J J" --all
```

Use custom patterns:

```bash
./mahjong --patterns my_patterns.txt --hand "..."
```

Get helpful draw recommendations from a 13-tile hand:

```bash
./mahjong --draws --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B"
```

Export structured results for scripts or a browser frontend:

```bash
./mahjong --draws --json --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B" > draws.json
./mahjong --json --all --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B E" > discards.json
```

JSON includes the unknown-pool size, closest pattern, missing-tile count, remaining requirements, and improving draws with available copy counts. The `improvement_percentage` assumes an equally likely draw from all unaccounted-for physical tiles, not the actual wall. Use `--all` to include every discard choice in JSON.

Run `./mahjong --help` for all options.

## Tile codes

- **Suits:** `1B–9B`, `1D–9D`, `1C–9C`
- **Winds:** `E S W N`
- **Dragons:** `RD GD WD`
- **Special:** `F` (flower), `J` (joker)

Enter exactly 14 tiles for discard analysis or 13 tiles with `--draws`. Codes are case-insensitive.

## Patterns

Each line in the pattern file defines a concrete 14-tile hand:

```text
Bamboo pungs with flowers | 2*F 3*5B 3*6B 3*7B 3*8B
```

Jokers can substitute only in groups of three or more. All permitted patterns must be explicitly listed.

## Discard rankings

Discards are ranked by:

1. Fewest tiles missing from a target pattern.
2. Most available improving tiles.

The analyzer also displays the tiles needed to complete a pattern and an estimated improvement percentage.

## Two-draw lookahead

Use the optional two-draw mode to estimate the chance of completing any listed
pattern within the next one or two self-draws:

```bash
./mahjong --lookahead --all --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B E"
./mahjong --lookahead --draws --json --hand "F F 5B 5B 5B 6B 6B 6B 7B 7B 7B 8B 8B"
```

Or enable **Two-draw lookahead** in the browser. When enabled, discard options
are ranked by two-draw completion probability, with the original ranking used
for ties. Without it, the previous behavior is unchanged.

For an unseen pool of N physical tiles, the engine enumerates possible first
draws weighted by their multiplicity. If the hand completes immediately, all
remaining second draws count as successes. Otherwise, it chooses the discard
with the most distinct winning copies in the remaining pool. The probability
is the number of successful ordered physical draw sequences divided by N(N-1).
With fewer than two available tiles, it uses the shorter horizon. Discarded
tiles never return to the pool, and overlapping patterns do not double-count
winning copies.

This is exact under the stated two-draw model, not a real-game win forecast.
It excludes calls, opponent actions and exposed-set restrictions. Completion
means matching any provided pattern, not necessarily an official card hand.
The optional JSON fields include the probabilities as percentages and integer
sequence counts for reproducibility.

## Unreachable patterns

The analyzer now checks **whether each pattern can still be completed** before
using it to recommend a discard. It counts exposed/discarded tiles supplied via
`--visible` and also treats the candidate discard as out of play. Singles
and pairs require natural tiles, while groups of three or more may use the
remaining jokers to cover natural-tile shortages.

For instance, if you hold the last East tile and a pattern requires an East
single, discarding East makes that pattern unreachable. A discard with no
reachable target patterns appears last and is marked `unreachable` (use
`--all` to see every option).

This is a **necessary availability check**, not a prediction of the wall:
opponents' concealed tiles and other gameplay constraints remain unknown.

**Note:** Probabilities assume a uniform pool of unseen tiles, not the actual wall. Opponent hands, exposed-set constraints, and other gameplay factors are excluded.
