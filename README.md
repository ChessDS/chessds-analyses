# ChessDS analyses

Analyzed games and data behind analyses on [chessds.com](https://chessds.com). Each release holds the files of one analysis.

## AI Chess Championship Qualifiers 2026

Release [`ai-chess-championship-qualifiers-2026`](https://github.com/ChessDS/chessds-analyses/releases/tag/ai-chess-championship-qualifiers-2026): the 20 qualifier games of the [AI Chess Championship](https://aichesschampionship.com), played December 20–21, 2026 at 90+30, analyzed by ChessDS, in one PGN file. Event page: [chessds.com](https://chessds.com/event/AI%20Chess%20Championship%20Qualifiers%202026).

Each move carries:

- `[%eval]`: the engine evaluation (Stockfish 18), in pawns from White's side;
- `W:` `D:` `B:`: the chances of a White win, a draw and a Black win, by the ChessDS human-trained models;
- `XPA:` the move's XPA. XPA: expected score added per move (percentage points), compared with a modern grandmaster in the same position;
- the move symbols chessds.com shows (`!`, `?`, `??` and others).

Each game's headers carry `WhiteXPA` and `BlackXPA` (per move, with the game's total in parentheses) and, for a side with at least 20 scored moves, `WhiteXPAR` and `BlackXPAR`. XPAR: play quality compared to a modern human GM, on mid-2000s Elo scale.

The games come from [aichesschampionship.com](https://aichesschampionship.com), where they are published with replays and the organizer's own data.
