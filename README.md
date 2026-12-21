# Nexus Chess 3D

A browser-based 3D chess prototype with legal chess rules, local play, AI opponent profiles, clocks, move history, hints, board themes, and PGN export.

## Run locally

The page imports Three.js and chess.js as browser ES modules from jsDelivr, so serve it over HTTP instead of opening `index.html` directly.

```bash
cd nexus-chess-3d
python -m http.server 8000
```

Then open http://localhost:8000 in a modern browser.

## Included

- 3D chessboard and procedurally-built 3D pieces (Three.js)
- Legal move validation through chess.js: check, checkmate, stalemate, castling, en passant, promotion, repetition, and draw rules
- Local two-player mode and single-player vs a lightweight search AI
- AI style presets inspired by the broad playing tendencies associated with Carlsen, Kasparov, Tal, Karpov, Fischer, Capablanca, and Polgár
- Three AI search levels, clocks with increments, undo, board flip/rotation, legal-move hints, sound toggle
- Move list, PGN copy/download, three board palettes, responsive layout

## Important limitations

The AI presets are hand-tuned evaluation profiles, not neural-network models trained on the named grandmasters' games. The built-in search is a lightweight educational engine, not Stockfish and not equivalent to a titled player. Online matchmaking, user accounts, ratings/Elo, chat, friends, tournaments, cloud saves, puzzles, and server-side anti-cheat require a backend and additional services; they are not implemented in this local prototype.

## Libraries

- Three.js 0.170.0 (CDN)
- chess.js 1.4.0 (CDN)
