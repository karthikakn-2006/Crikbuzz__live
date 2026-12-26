# Krikbuzz Live

A live cricket match centre demo: ball-by-ball scoring, over predictions, fan chat and an optional AI helper.

> All teams, players and results are **simulated**. Real matches are shown separately, and only when `CRICKET_API_KEY` is set.

## Features
- Live score and commentary over WebSocket (one ball every 2.5 seconds), with replay of missed balls after a reconnect
- Predict the next over: `0-5`, `6-10` or `11+` runs (10 points if right, 3 for an adjacent bucket), with a leaderboard
- Fan chat with rate limiting and abuse filtering
- "Ask the match" questions and innings summary
- Voice commentary for real matches (English, Tamil, Hindi, depending on the browser)
- Mini cricket game on the Home page
- Saved login, wicket / four / six alerts while the app is open in a background tab, and Web Push alerts for wickets (needs login and notification permission)
- Real match list and questions about real matches (needs `CRICKET_API_KEY`)

## Pages
Menu order:

| Page | What it shows |
|---|---|
| Home | Dashboard: Live, Upcoming and Results counts, next matches, real live score, star players and the mini game |
| Matches | Real live, upcoming and finished matches |
| Live | Real live scores and updates |
| Chat | Fan chat |
| AI bot | Questions about real matches |
| Simulation | Practice match with scoreboard, ground, stats, predictions, leaderboard and match chatbot |

All pages use the dark green background from the login page, with light boxes that grow to fit their text. The Live, Upcoming and Results counts need `CRICKET_API_KEY`; without it they show a dash.

## Tech stack
Node.js, Express 5, `ws` (WebSocket), built-in `node:sqlite`, `web-push`, optional Redis, and a single-file HTML/CSS/JS front end

## How to run (Windows PowerShell)
1. Install Node.js 22.13 or newer, then unzip the project.
2. Open PowerShell **inside the project folder** (the one that has `server.js`).
3. Install packages: `npm install` (if PowerShell blocks it, use `npm.cmd install`).
4. Create the `.env` file. Paste this one line and enter your keys when asked:

```powershell
$c = Read-Host "Cricket key"; $l = Read-Host "Groq key"; $s = [guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N"); "CRICKET_API_KEY=$($c.Trim())", "LLM_API_KEY=$($l.Trim())", "SECRET=$s" | Set-Content -Encoding ascii .env
```

5. Start the server: `npm start`
6. Open http://localhost:3000. Keep the PowerShell window open. Stop with `Ctrl + C`.

**Check real matches:** open http://localhost:3000/api/cricket
- `Set CRICKET_API_KEY ...`: the server did not get the key. Check the `.env` file.
- `Could not refresh ...`: wrong key, no internet, or the daily limit is used up.
- `.env: not found`: the file is missing or was saved as `.env.txt`.

Never upload `.env` to GitHub. On Render, add the same three names under **Environment**.

## Quick start (macOS, Linux)
Needs **Node.js 22.13 or newer**.

```bash
npm install
npm start
```

Open http://localhost:3000

After updating the files, press `Ctrl + F5` in the browser to load the new design.

## Settings
All are environment variables, and all are optional.

| Name | Purpose | Default |
|---|---|---|
| `PORT` | Server port | `3000` |
| `CRICKET_API_KEY` | cricketdata.org key for real matches | on |
| `CRICKET_LIVE_SECONDS` | Refresh gap while a real match is live | `180` |
| `DB` | SQLite file path | `krikbuzz.db` |
| `SECRET` | Signs login tokens. Set it so logins survive a restart | random on each start |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Creates an admin account (if the email is not already registered) | karthikakn07@gmail.com |
| `LLM_API_KEY` | Turns on AI features | on |
| `LLM_MODEL` | AI model name | `openai/gpt-oss-20b` |
| `AI_COMMENTARY` | Set to `0` to turn AI commentary on | on with a key |
| `LLM_URL` | Any OpenAI-compatible chat completions URL | Groq |
| `AI_GAP_SECONDS` | Minimum gap between AI commentary calls | `20` |
| `CRICKET_API_URL` | Cricket API base URL | `https://api.cricapi.com/v1` |
| `REDIS_URL` | Shares broadcasts and rate limits between instances | on |
| `LEADER_URL` | Makes this instance a WebSocket hub that forwards to the first one | on |

With an AI key the app uses template commentary, keyword-based answers and a word-list chat filter.

## Tests
```bash
npm test            # unit tests, no server needed
npm run test:api    # API contract test, start the server first
```
To test another server, set `URL`, for example `URL=https://your-app.example npm run test:api`.

## API
| Method and path | Purpose | Login |
|---|---|---|
| `GET /api/health` | Health check | No |
| `POST /api/auth/signup`, `/api/auth/login` | Create account, log in | Yes |
| `GET /api/auth/me` | Check a saved login | Yes |
| `GET /api/matches` | Current score | Yes |
| `GET /api/matches/demo/balls?since=0` | Balls after a sequence number | Yes |
| `GET /api/matches/demo/summary` | Innings summary | Yes |
| `GET /api/matches/demo/leaderboard` | Prediction points | Yes |
| `POST /api/matches/demo/predictions` | Predict the next over | Yes |
| `GET`, `POST /api/matches/demo/chat` | Read, send chat | To send |
| `POST /api/matches/demo/ask` | Ask about the match | Yes |
| `POST /api/matches/demo/simulate` | Bowl one ball | Admin |
| `GET /api/push/key` | Public key for push alerts | Yes |
| `POST /api/push/subscribe` | Save a push subscription | Yes |
| `GET /api/cricket` | Real matches | Yes |
| `POST /api/cricket/ask` | Ask about real matches | Yes |

Live updates: `ws://localhost:3000/ws?matchId=demo&since=0`

## Files
| File | Contents |
|---|---|
| `server.js` | REST API, WebSocket hub, match simulator |
| `index.html` | Full app; waits for the server before loading |
| `logic.js` | Scoring rules |
| `logic.test.js`, `api.test.js` | Unit and API tests |
| `sw.js`, `manifest.json` | Basic installable web app (PWA) |
| `render.yaml` | Render deployment |
| `ARCHITECTURE.md` | Design notes |

## Push to GitHub
**In the browser:** create a repository named `krikbuzz-live`, click **uploading an existing file**, drag in all the files from inside the project folder, then **Commit changes**. Do not upload `.env`, `node_modules` or `krikbuzz.db*`.

**With Git**, replacing `YOUR-USERNAME`:

```bash
git init
git add .
git status        # .env and node_modules must NOT be listed
git commit -m "Krikbuzz Live"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/krikbuzz-live.git
git push -u origin main
```

## Deploy on Render
GitHub stores the code. GitHub Pages cannot run this app, because it needs the Node server.

1. Sign in to render.com with GitHub.
2. Choose **New → Blueprint** and pick this repository. `render.yaml` holds the setup.
3. Enter the keys you want: `CRICKET_API_KEY`, `LLM_API_KEY`, `LLM_MODEL`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. `SECRET` is generated for you.
4. Click **Apply** and open the `onrender.com` link when the deploy finishes.

## Known limitations
- On Render's free plan, users, chat and points are lost on restart. Keeping them needs a persistent disk (paid) or an external database.
- Extra instances scale the WebSocket hub only; the first instance still runs the API, database and simulator.
- Logins expire after 24 hours.
- "Overs" count legal balls only.

## Two instances
```bash
export REDIS_URL=redis://localhost:6379 SECRET=change-me
PORT=3000 npm start
PORT=3001 LEADER_URL=http://localhost:3000 npm start   # can be another machine
```
