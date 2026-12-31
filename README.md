# ChessDS analyses

Analyzed games and data behind analyses on [chessds.com](https://chessds.com). Each release holds the files of one analysis.

## World Rapid and Blitz 2026: model comparison

Release [`world-rapid-blitz-2026`](https://github.com/ChessDS/chessds-analyses/releases/tag/world-rapid-blitz-2026): forecasts of every move and result by the chessds.com site models, [ChessDS CHOMP](https://github.com/ChessDS/chessds-chomp) 1.1 and 1, HumanFish and [Toby 2](https://github.com/Yosha87/Toby), on the same games and positions.

- [`world-rapid-2026.zip`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-2026.zip): the World Rapid and Women's World Rapid Championships, December 26–28, 2026; 2,287 games, 230,642 scored positions.
- [`world-blitz-2026.zip`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-blitz-2026.zip): the World Blitz and Women's World Blitz Championships with their knockouts, December 29–30, 2026; 3,346 games, 327,008 scored positions.
- [`world-rapid-blitz-2026-scores.csv`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-blitz-2026-scores.csv): every score in one table, for each time control and each of the four events; [`world-rapid-blitz-2026-differences.csv`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-blitz-2026-differences.csv): the gaps between models, with 95% intervals.

Each zip holds the games with clocks, every model's forecasts, the score tables with intervals, the charts and `check.py`, which recomputes the scores. The games come from the event's Lichess broadcast (CC BY-SA 4.0); the forecasts and scores are CC BY 4.0. The [release page](https://github.com/ChessDS/chessds-analyses/releases/tag/world-rapid-blitz-2026) has the tables for each event.

## AI Chess Championship Qualifiers 2026

Release [`ai-chess-championship-qualifiers-2026`](https://github.com/ChessDS/chessds-analyses/releases/tag/ai-chess-championship-qualifiers-2026): the 20 qualifier games of the [AI Chess Championship](https://aichesschampionship.com), played December 20–21, 2026 at 90+30, analyzed by ChessDS, in one PGN file. Event page: [chessds.com](https://chessds.com/event/AI%20Chess%20Championship%20Qualifiers%202026).

Each move carries:

- `[%eval]`: the engine evaluation (Stockfish 18), in pawns from White's side;
- `W:` `D:` `B:`: the chances of a White win, a draw and a Black win, by the ChessDS human-trained models;
- `XPA:` the move's XPA. XPA: expected score added per move (percentage points), compared with a modern grandmaster in the same position;
- the move symbols chessds.com shows (`!`, `?`, `??` and others).

Each game's headers carry `WhiteXPA` and `BlackXPA` (per move, with the game's total in parentheses) and, for a side with at least 20 scored moves, `WhiteXPAR` and `BlackXPAR`. XPAR: play quality compared to a modern human GM, on mid-2000s Elo scale.

### The data files

Every value is the one chessds.com stores and shows; nothing is recomputed for the release. `decision_ply` is the position a move is chosen in (0 = White's first move) and joins the three tables.

- `…-games-json.zip`: each game's full analysis as the site serves it (`/api/game/<id>`): every position with its evaluation, result chances (`wdl`: the Player-aware view, from the players' records; `wdl_unaware`: the default view) and the analyzed candidates with their chance to be played, evaluation and result chances.
- `…-moves.csv`: one row per move: the move; `organizer_seconds` and `organizer_preset` from the organizer's own move file (seconds spent; an opening move set by the organizer); the evaluation after the move (`eval_cp` in centipawns from White's side, `eval_mate`, `eval_depth`); the result chances after it (`white_win`, `draw`, `black_win`, default view); the move's symbol; and `expected_loss`, `actual_loss` and `xpa`, in percentage points of expected score. Expected loss: predicted percentage points of expected score lost for a modern GM compared with the best move. `actual_loss`: what the move played lost, in the same units. `xpa` is expected loss minus actual loss. A move that XPA does not score (one legal move, or no counted candidate) has these three empty.
- `…-candidates.csv`: the analyzed candidates of each decision position: `move_prob`, the chance a human player makes the move by the ChessDS display model; the evaluation and result chances after it, in the default view and the Player-aware one; `played`.
- `…-legal_moves.csv`: every legal move of each decision position: `move_prob_display` (the display model's chance to be played), `move_prob_xpa` (the chance the XPA model gives, which expected loss is computed from), `eval_cp_depth10` (a depth-10 evaluation) and `policy_prob` (the policy network's prior); `played`.

The games come from [aichesschampionship.com](https://aichesschampionship.com), where they are published with replays and the organizer's own data.
