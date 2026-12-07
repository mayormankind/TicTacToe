# Pick n' Toe

A Tic-Tac-Toe game built with Preact and Vite. Play a friend on the same device, face PickBot with three difficulty levels or battle an opponent online in real time.

Live demo: https://ticxtoe.vercel.app/

## What it does

- **One vs One**: local multiplayer on the same device. Enter both player names and play to a target number of round wins. The default target is 7 and you can change it from 1 to 20.
- **Vs Computer**: play against PickBot. Easy picks random moves, Medium mixes smart and random moves and Hard plays optimal moves with the minimax algorithm.
- **Battle Online**: real time multiplayer over WebSockets. Find a random opponent or create a private room and share a 6 character code with a friend. In game chat, rematch offers and a 10 second window to rejoin after a disconnect are included.
- **History and replay**: completed games are saved in your browser. Browse them by date, replay any game move by move or clear the list.
- **Leaderboard**: win, loss and draw counts per player name, built from your saved games.
- **Extras**: a move timer of 10, 15 or 30 seconds, player colours for X and O, sound effects made with the Web Audio API and a dark responsive theme.

## Tech stack

- Frontend: Preact 10, Vite 5 and Socket.IO client
- Backend: Node.js, Express and Socket.IO
- AI: minimax algorithm for optimal play
- Storage: browser localStorage for game history and sessionStorage for the game in progress. There is no account and no database.

## Run it locally

You need Node.js 20 or higher.

### Frontend

```bash
npm install
npm run dev
```

The game opens at `http://localhost:5173`.

Build it with:

```bash
npm run build
```

### Backend

The backend is only needed for online play.

```bash
cd server
npm install
npm start
```

The server runs on `http://localhost:3000`.

## Online play setup

By default the frontend connects to `http://localhost:3000`. To point it at a deployed server, copy `.env.example` to `.env` and set `VITE_SOCKET_URL` before you build the frontend. On the server side, copy `server/.env.example` to `server/.env` and set `CLIENT_URL` to the URL of the frontend so the server accepts its connection. The default is `http://localhost:5173`.

## Project structure

```text
├── src/
│   ├── components/       # HomePage, PlayerForm, DifficultySelector, GameBoard, OnlineGame, ChatBox, WinnerScreen, HistoryPage, ReplayPage, LeaderboardPage and HelpPage
│   ├── hooks/            # useGameState and useOnlineGame
│   ├── utils/            # gameLogic, ai and sounds
│   ├── App.jsx           # Main app component
│   ├── main.jsx          # Entry point
│   └── style.css         # Styles
├── server/
│   ├── index.js          # WebSocket server for matchmaking, private rooms, moves, chat and rematches
│   ├── package.json
│   └── .env.example      # CLIENT_URL and PORT
├── .env.example          # VITE_SOCKET_URL for the frontend
├── index.html
├── vite.config.js
├── vercel.json
└── package.json
```

## Things to know

- History and the leaderboard live only in your own browser. They are not shared between players or devices.
- Online games and private rooms live only in the server memory. They are lost if the server restarts.
- There are no tests and no lint script in this repo. The scripts are `dev`, `build` and `preview` for the frontend and `start` for the server.
- The live demo is the frontend only. Online play needs a deployed server, see Online play setup.
