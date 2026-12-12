# Verbal Chess opening explorer files

The opening explorer in [Verbal Chess](https://verbalchess.github.io/) reads
these files, published at **https://verbalchess.github.io/explorer/**. Anyone
else is welcome to use them too: they're plain JSON, readable from any web page.

For a position, they give the moves played in **Lichess rapid games where both
players were in the same 50-point rating bucket** (even a small rating gap
swamps the difference an opening makes), how often White and Black won, and
how the games stood at **move 15** by Stockfish. Draws aren't counted (about 3%
of rapid games). The games are from the [Lichess database](https://database.lichess.org/)
(CC0), analysed for [ChessVis](https://www.chessvis.com).

News about the programs: [henryfeldman.substack.com](https://henryfeldman.substack.com).
Questions or ideas: just email me.

## The files

| File | Holds |
| --- | --- |
| `index.json` | what the set is: version, date, how many positions, moves and games, the rating levels, the hash |
| `openings.json` | opening names by position key |
| `shards/ab/cd.json` | the positions whose key hashes to `abcd` (hex), 256 folders of 256 files |

**A position's key** is its FEN without the two move counters: board, side to
move, castling, and the en passant square only when a capture is possible
(as chess.js writes it).

**Its file:** the 32-bit FNV-1a hash of the key's UTF-8 bytes; `shard = hash &
0xffff`; the file is `shards/<shard >> 8>/<shard & 0xff>.json`, both two-digit
lower-case hex. In JavaScript:

```js
function shardPath(key) {
  let h = 0x811c9dc5
  for (const b of new TextEncoder().encode(key)) h = Math.imul(h ^ b, 16777619) >>> 0
  const s = h & 0xffff, hex = (n) => n.toString(16).padStart(2, "0")
  return "shards/" + hex(s >> 8) + "/" + hex(s & 0xff) + ".json"
}
```

A position with no entry has no moves in the set.

**A shard:** `{ "v": 2, "positions": { "<key>": [ row, ... ] } }`, with each row

```
[ uci, level, white wins, black wins, [bin, count, bin, count, ...] ]
```

- **level**: 0 Beginner (under 1200), 1 Beginner+ (1200–1399), 2 Intermediate
  (1400–1599), 3 Advanced (1600–1799), 4 Expert (1800–1999), 5 Master (2000+).
- **bins**: the games by Stockfish score at move 15, the non-zero ones only, 0
  to 14: 0 Black had already won, 1 Black six points or more ahead, 2–6 Black
  5 to 1 points ahead, 7 about equal, 8–12 White 1 to 5 points ahead, 13 White
  six or more ahead, 14 White had already won.
- The next position isn't stored: play the move on the FEN.

ChessVis's summary of a move: each bin's count as a percent of the move's games,
weighted −6, −6, −5, −4, −3, −2, −1, 0, 1, 2, 3, 4, 5, 6, 6, summed and divided by
100; then W++ (0.8 or more), W+ (0.4), = (above −0.4), B+ (above −0.8), B++.

## Two sets

- **Built-in** (published here): the moves with enough games to fit GitHub
  Pages' 1 GB, about 1.2 million positions (79 games or more a move, December 2026).
- **Full**: every move with 20 games or more, about 5 million positions, 2.4 GB.
  Not published for now.

## Publishing a new version

The files are built by `cli_build_explorer.php` (server repo) on the ChessVis
development server, where the data is, so GitHub can't rebuild them.

1. On the server: `php cli_build_explorer.php --out=data/explorer --full-min=20 --builtin-mb=900`,
   then `cd data/explorer/builtin && zip -qr ../explorer-builtin.zip .`
2. Here: **Releases → Draft a new release**, a tag such as `2026-12`, a title
   such as "198M games, December 2026", and attach `explorer-builtin.zip`.
3. Publishing the release starts the *Publish the explorer files* workflow
   on `main`, which unpacks the zip and publishes it to Pages (two runs show:
   one starts the other). *Run workflow* on the Actions tab publishes the
   latest release again.
