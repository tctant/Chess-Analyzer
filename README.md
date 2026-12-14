# Chess Analyzer

**Live demo: [chess-analyzer-seven.vercel.app](https://chess-analyzer-seven.vercel.app)**

A personal Chess.com analytics dashboard. Type a username, get every game they've ever played sliced into a dashboard with rating progression, opening performance, time-of-day breakdowns, a personal position explorer, and a per-game engine analyzer.

Built mostly because chess.com's own "stats" page only goes back 90 days and skips a lot of stuff I wanted to see.

![Dashboard screenshot](screenshot.png)

## What it does

Type a Chess.com username and you get:

- Total games, win rate, current ratings across blitz/rapid/bullet, plus rating change over the past year
- Rating progression line chart per time class, going back as far as the account has games
- Top openings table split by ECO + color, with W/D/L bars, time class and date filters, and click-to-drill into individual games
- Win rate by hour of day. The "do I actually play worse after midnight" question
- Win rate by time control and overall record by color
- Activity heatmap (day-of-week × hour) with all-time / year / month / week filters
- Timezone picker so every time-based chart is bucketed in your local time
- Searchable game log with filters for opponent, color, result, time class
- Position explorer: a board you move pieces around on, and for every position it shows how many of your games reached it, your W/D/L from there, what you (and your opponents) played next, and the most recent games from that position. Filter by color and time control, and the line is kept in the url so positions are linkable
- Click any game and you get a Stockfish-powered analyzer with eval bar, move list with per-move clock readings, an opening explorer (engine analysis from chessdb.cn), and a "play from here" sandbox

If the username isn't in the database yet, hit the Sync button and it'll pull every game from Chess.com's public API. Most accounts take a couple minutes the first time, then incremental sync after that.

## What the data shows

Using my own account (MooMooTNT, 9,574 games since 2013) as the example:

- Overall win rate is 49.8% (4,765 W / 535 D / 4,274 L), almost exactly even
- Rapid is my strongest time class at 2006, up 200 points in the past year, while blitz only moved +23
- The Scotch Gambit is my best frequent opening at 60.9% over 151 games
- The Sicilian Bowdler Attack (2...e6) is my worst at 42.0% over 112 games, so that's the line to fix
- Daily games have the highest win rate (56.6%), which makes sense with no clock pressure

## Deployment

The frontend is on Vercel and the backend is on Render. Render doesn't keep the SQLite file between deploys or restarts, so the backend re-syncs and rebuilds the position index when it starts up. The first load can take a bit while that happens.

## Running it locally

```
python -m venv .venv
.venv\Scripts\activate            # or source .venv/bin/activate on mac/linux
pip install -r requirements.txt
```

Open `fetch_games.py` and replace the email in `USER_AGENT` with your own. Chess.com asks API consumers to identify themselves so they can reach out if your client misbehaves.

Then in two terminals:

```
.\run.ps1                          # backend at :8000
.\run-frontend.ps1                 # frontend at :5173
```

Or use the VS Code "Start All" task which does both.

For the very first sync of a new user from the CLI:

```
python fetch_games.py MooMooTNT
```

You don't have to use the CLI - the Sync button in the UI does the same thing in a background thread - but the CLI is faster for the first big pull because there's no polling overhead.

## How it works

Backend is FastAPI in front of a SQLite database. One table for games, one for which months have been pulled per user, plus a position-moves index for the personal opening explorer.

Aggregations all live in `analytics.py` as plain functions that take `(conn, username)` and return JSON-shaped dicts. The api file is mostly thin endpoints around those - this kept the testing easy (see `test_analytics.py`, which builds an in-memory db with known counts and asserts every aggregation returns the right numbers).

Frontend is React + Vite + Recharts, no Redux, no fancy state library. The `/api/users/<u>/summary` endpoint returns the whole dashboard in one response so first paint is fast, and individual filter changes (year/month/week, time class) refetch only the affected card.

## Things that turned into real engineering problems

**Lichess explorer went down in February 2026.** Originally the opening explorer was a Lichess proxy. Their explorer infrastructure broke and stayed broken (see github lichess-org/lila #19610, still open). Switched the engine tab to chessdb.cn which serves engine analysis with expected score per move. Kept the lichess key around in the api so the frontend can show a "this tab is unavailable" state instead of just hiding it - if/when lichess comes back, flipping the switch is one line.

**Stockfish in the browser via blob worker.** The plan was to load Stockfish 16 lite as a Web Worker. Turns out Workers can only load same-origin scripts directly, and Stockfish is on a CDN. The fix is to fetch the script as text, wrap it in a Blob URL, and hand that to `new Worker()`. Standard pattern but took a while to find. The lite build is ~600KB and runs ~700K nodes/sec on a modern laptop, plenty for the 12-22 depths the UI exposes. Multi-threaded builds need cross-origin isolation headers I didn't want to commit to.

**Chessground is fussy about sizing.** The board renders into a div, but its internal wrappers don't inherit container dimensions cleanly. If you don't force `width: 100%; height: 100%` on the right nested elements, the board collapses to 0×0 in a flex container and you spend an hour wondering why the pieces are invisible. There's CSS in `styles.css` specifically for this.

**Personal opening explorer needed its own index.** For the "what have I played from this position" tab, querying live by replaying every game's PGN was way too slow (~9,500 games × full mainline replay every time someone clicked an explorer move). So `position_index.py` builds a `position_moves` table once: one row per ply for the first 25 moves of every game (both sides' moves, plus the final position if the game ended early), with the user's color and the result. With the right index it's a single GROUP BY. Counts are per game, not per ply, so a threefold repetition doesn't triple-count. The indexer is idempotent, tracks indexed games by URL, and runs automatically after every sync. If the explorer page finds unindexed games it builds the index in a background thread and the page shows progress until it's done.

**Timezone bug in the heatmap.** Initially the heatmap used the server's local time, which meant if you moved the backend it would suddenly show different hours. Fixed by sending the viewer's timezone from the frontend (the picker in the header), so the hour-of-day and heatmap charts are bucketed in local time. Date filters compute their cutoff in unix seconds so timezone doesn't affect which games are included, only how they get bucketed for display.

**Clock data on PGNs.** chess.com PGNs annotate every move with `{[%clk H:MM:SS]}` - the clock reading at the time the move was played. Parsing those out lets the move list show per-move clock + time spent, with CSS tints for long thinks and time scrambles. Not all PGNs have them (daily games don't), so the move list checks for any clock data at all and switches layout if there's none.

**The "Undefined" opening filter.** Chess.com tags some games with `eco: "Undefined"` when their database doesn't recognize the opening. These were dominating the top-openings table because there were so many of them. Filtered out at the SQL level, not in JS - want to count them out of the totals too.

## Files

```
├── api.py              ← fastapi endpoints, opening explorer proxy
├── analytics.py        ← all the aggregation functions
├── fetch_games.py      ← chess.com api -> sqlite
├── sync_jobs.py        ← background sync threads + status table
├── position_index.py   ← personal opening explorer index builder
├── test_analytics.py   ← correctness checks against a fake db
├── requirements.txt
├── run.ps1
├── run-frontend.ps1
└── frontend/           ← react + vite app
```

## Stack

- FastAPI + SQLite for the backend, no ORM, just sqlite3 with named parameters
- React 18 + Vite for the frontend
- Recharts for the charts
- chessground (the lichess board library) + chess.js for the analyzer
- Stockfish 16 lite as a Web Worker for engine analysis
- chessdb.cn for the opening engine view

## Sanity-check it

If something looks off, you can poke at the raw db:

```sql
sqlite3 chess_data.db
-- how many games per user
SELECT username, COUNT(*) FROM games GROUP BY username;

-- win rate as white for a given user
SELECT
    SUM(CASE WHEN white_result = 'win' THEN 1 ELSE 0 END) * 1.0 / COUNT(*) AS win_rate_white
FROM games
WHERE white_username = 'moomootnt';

-- top openings by frequency
SELECT eco, COUNT(*) AS n
FROM games
WHERE username = 'moomootnt'
GROUP BY eco
ORDER BY n DESC
LIMIT 10;
```

Or run the analytics module directly for a json dump:

```
python analytics.py moomootnt
```

And `python test_analytics.py` builds an in-memory db with games whose results are known and asserts every aggregation returns the expected numbers. Run that before touching anything in `analytics.py`.
