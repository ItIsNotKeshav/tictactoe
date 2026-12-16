# tictactoe

A small two-player online Tic Tac Toe game, built as a practice project for real-time communication with Socket.IO. Two people open the page in their browsers, the server pairs them, assigns X and O at random, and keeps the board in sync as they take turns.

## Features

- Two-player online play over WebSockets (Socket.IO)
- The first player to connect sees "Waiting for opponent to join" until a second player arrives
- X and O are assigned at random, and each player is told whose turn it is
- The server holds the board, checks for a winner or a draw after every move, and broadcasts the result
- A "Continue" button starts a new round once a game has ended
- If a player disconnects, the board is reset and the remaining player is told

## Tech stack

- Node.js with Express (serves the page) and Socket.IO (game events)
- Plain HTML, CSS and JavaScript on the client, with the Socket.IO client loaded from the Socket.IO CDN
- npm (`package-lock.json`)

## Project structure

```
index.js      Express + Socket.IO game server (pairing, turns, win/draw checks)
index.html    Game page: board, status message and the client-side Socket.IO code
style.css     Styles for the board and page
cross.svg     X marker
circle.svg    O marker
script.js     Older client script, mostly commented out and not loaded by index.html
vercel.json   Vercel config that builds index.js with @vercel/node
```

## Running locally

```bash
npm install
node index.js
```

The server listens on the port in `PORT`, or 3000 by default, and serves `index.html` for every path.

`index.html` currently connects to a hosted game server (`https://tictactoeserver-s6ek.onrender.com`). To play against your local server instead, swap the `io(...)` call in `index.html` for the commented-out `io("http://localhost:3000")` line, then open http://localhost:3000 in two browser windows.

The standalone game server also lives in its own repository, [tictactoeserver](https://github.com/itisnotkeshav/tictactoeserver).

## Environment variables

- `PORT` (optional): port for the Express server. Defaults to 3000.

## Deployment

`vercel.json` builds `index.js` with the `@vercel/node` builder and routes every request to it. Vercel's serverless functions do not hold long-lived WebSocket connections, so the live game relies on the separately hosted Socket.IO server that `index.html` points at.
