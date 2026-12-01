# Tic-Tac-Toe

A two-player network Tic-Tac-Toe game. A multi-threaded TCP server hosts the games, and a Pygame client lets players create a game, pick a symbol, join an open game and play in real time.

## Features

- **Multiple games at once**: the server keeps any number of games, each with its own pair of players
- **Lobby**: create a game as X, O or Random, or join one of the open games from the list
- **Server-side rules**: the server checks whose turn it is, rejects moves to occupied cells and detects wins and draws
- **Custom JSON protocol** on top of plain TCP sockets
- **Pygame client** with menus, a board and a result screen (win / lose / draw)

## Tech stack

| Part | Technology |
|---|---|
| Language | Python 3.10+ |
| Networking | `socket`, `threading` |
| Messages | JSON |
| GUI | Pygame |

## Project structure

| File | Purpose |
|---|---|
| `server.py` | TCP server: connections, lobby, game flow |
| `game.py` | `Game` class: players, board, win and draw detection |
| `client.py` | Pygame client: menus, board, network handling |

## How it works

1. A client connects and receives its `player_id`.
2. The player creates a game (X, O or Random) or picks one from the list of open games.
3. When a second player joins, the server assigns the opposite symbol and sends `START` to both. X moves first.
4. On a player's turn the client sends `MOVE` with `[row, col]`. The server validates it, updates the board and sends `UPDATE` to both players.
5. When someone wins or the board is full, the server sends `END` to both players.

## Protocol

Client to server:

| Message | Fields |
|---|---|
| `CREATE` | `symbol_choice`: `"X"`, `"O"` or `"Random"` |
| `GET` | none, requests the list of open games |
| `JOIN` | `game_id` |
| `MOVE` | `player`, `position`: `[row, col]` |

Server to client:

| Message | Fields |
|---|---|
| `CONNECTED` | `player_id` |
| `CREATED` | `game_id` |
| `LIST` | `games`: list of `{game_id, player_symbol}` |
| `START` | `board`, `now_turn`, `player_id`, `player_symbol` |
| `UPDATE` | `board`, `now_turn` |
| `END` | `winner` (`"X"`, `"O"` or `"draw"`), `board`, `winner_id` |

## Run locally

```bash
pip install pygame
python server.py
```

In two more terminals:

```bash
python client.py
```

Create a game in one window and join it from the other.

By default the server and the clients use `localhost:12345`. To play over a network, change `host` in `Server` (for example to `0.0.0.0`) and in `Client` (to the server's IP address).

## Known limitations

- Messages are read with a fixed `recv(1024)` and have no framing
- No rematch: after the game ends the client shows the result and stops
- A player disconnecting in the middle of a game is not handled
