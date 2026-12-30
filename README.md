# ChessDS analyses

Analyzed games and data behind analyses on [chessds.com](https://chessds.com). Each release holds the files of one analysis.

## World Rapid and Blitz 2026: model comparison

Release [`world-rapid-blitz-2026`](https://github.com/ChessDS/chessds-analyses/releases/tag/world-rapid-blitz-2026): forecasts of every move and result by the chessds.com site models, [ChessDS CHOMP](https://github.com/ChessDS/chessds-chomp) 1.1 and 1, HumanFish and [Toby 2](https://github.com/Yosha87/Toby), on the same games and positions.

- [`world-rapid-2026.zip`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-2026.zip): the World Rapid and Women's World Rapid Championships, December 26–28, 2026; 2,287 games, 230,642 scored positions.
- [`world-blitz-2026-day-1.zip`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-blitz-2026-day-1.zip): the first day of the World Blitz and Women's World Blitz Championships, December 29, 2026; 2,268 games, 220,975 scored positions. The rest of the event will be added.

Each zip holds the games with clocks, every model's forecasts, the score tables with intervals, the charts and `check.py`, which recomputes the scores. The games come from the event's Lichess broadcast (CC BY-SA 4.0); the forecasts and scores are CC BY 4.0.

### World Rapid 2026, open: the top 20 finishers' moves

How often the move played was the model's first choice (top 1) or among its first three (top 3), on the 9,841 moves the top 20 finishers played from their 11th move on, in positions with more than one legal move.

| Model | Top 1 ↑ | Top 3 ↑ |
|---|---:|---:|
| CHOMP 1.1 | 68.68% (6,759) | 92.38% (9,091) |
| CHOMP 1 | 68.60% (6,751) | 92.26% (9,079) |
| ChessDS site model | 68.43% (6,734) | 92.16% (9,069) |
| Toby 2 Standard, no clocks | 67.62% (6,654) | 91.76% (9,030) |
| Toby 2 Standard, with clocks | 67.60% (6,653) | 91.91% (9,045) |
| HumanFish, no clocks | 66.04% (6,499) | 90.81% (8,937) |
| HumanFish, with clocks | 65.88% (6,483) | 90.87% (8,943) |

Places come from the games: points, then Buchholz cut 1. On top 1, the gaps between CHOMP 1.1, CHOMP 1 and the site model are inside their 95% intervals. [`world-rapid-2026-top20.csv`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-2026-top20.csv) has the scores with intervals; [`world-rapid-2026-top20.py`](https://github.com/ChessDS/chessds-analyses/releases/download/world-rapid-blitz-2026/world-rapid-2026-top20.py) lists the players and recomputes everything from `world-rapid-2026.zip`.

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
