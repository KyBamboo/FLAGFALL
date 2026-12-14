# FLAGFALL

**Hide your flag. Hunt theirs. Every piece is a secret until it fights.**

FLAGFALL is a two-player hidden-rank strategy game. Each side deploys 40 numbered pieces face-down, plus bombs and a flag. Pieces are revealed only when they fight. Play against the computer at three difficulty levels, or pass one device between two players.

### ▶ [Play it in your browser](https://kybamboo.github.io/FLAGFALL/)

![Battle in progress](screenshots/battle.png)

## Features

- **Four battlefields**
  - **Classic:** 10×10 with two lakes.
  - **Open Field:** no lakes, so flanking and Scout runs dominate.
  - **Causeway:** three narrow bridges make for a slow siege.
  - **Skirmish:** 8×8 with 24 pieces per side, for a quick game.
- **AI opponent** at Easy, Normal or Hard.
- **Two players, one device.** A cover screen hides the board between turns and tells the next player what the last move did.
- **Deployment tools:** tap-to-place tray, swap pieces, random formation, and reuse your last setup.
- **Battle reveals:** both pieces are shown with the result. A log and an enemy-forces panel track how many of each enemy rank remain and which ones you've seen.
- **Rule switches:** Miners vs. bombs, Spy vs. Marshal, Scout movement, and markers on enemy pieces that have moved.
- **Saves automatically.** Close the tab and pick up where you left off.
- Light theme, works on desktop and phones, no install, no dependencies.

| Main menu | Deployment |
|---|---|
| ![Main menu](screenshots/menu.png) | ![Deployment](screenshots/deploy.png) |

## How to play

**Goal:** capture the enemy flag, or leave the enemy with no piece that can move.

**On your turn,** move one piece one square up, down, left or right. No diagonals, and no moving into the lakes. Moving onto an enemy piece attacks it. Both pieces are revealed, the higher rank wins, equal ranks both die, and the loser leaves the board.

| Rank | Piece | Count | Special |
|---|---|---|---|
| 10 | Marshal | 1 | Strongest piece, but loses if the Spy attacks it |
| 9 | General | 1 | |
| 8 | Colonel | 2 | |
| 7 | Major | 3 | |
| 6 | Captain | 4 | |
| 5 | Lieutenant | 4 | |
| 4 | Sergeant | 4 | |
| 3 | Miner | 5 | The only piece that can defuse a bomb |
| 2 | Scout | 8 | Moves any distance in a straight line and can attack at the end |
| 1 | Spy | 1 | Defeats the Marshal, but only when the Spy attacks |
| B | Bomb | 6 | Never moves. Destroys any attacker except a Miner |
| F | Flag | 1 | Never moves. Lose it and you lose the game |

Skirmish uses a 24-piece army: one each of 10, 9, 8 and Spy, two each of 7, 6, 5 and 4, three Miners, four Scouts, four Bombs and the Flag.

**Other rules**
- A piece can't shuttle back and forth between the same two squares more than three moves in a row.
- If 200 moves pass without a capture, the game is a draw.

**Markers**
- A small eye on a piece means the other side has seen it.
- A white dot on an enemy piece means it has moved, so it can't be a bomb or the flag.

### Simple rules

To play the "bombs kill everything" version, turn off **Miners defuse bombs** and **Spy defeats the Marshal** on the main menu. Be warned: without Miners, a flag walled in by bombs can never be captured. About one test game in five ended in a draw that way.

## The AI

The computer plays only from what it could legitimately know. It never reads your hidden pieces. Its information comes from:

- the pieces it has seen in battle,
- which of your pieces have moved (a piece that moved can't be a bomb or the flag),
- how many of each rank you have left.

From that it estimates the odds for every hidden piece. It then weighs captures against risk: it looks for winning attacks, pulls threatened pieces back, and probes unknown pieces with cheap Scouts. Later in the game it sends Miners after likely flag positions.

- **Easy** takes obvious wins and otherwise plays loosely.
- **Normal** plays a solid risk-and-reward game.
- **Hard** adds three things. It treats an unknown piece that walks up to one of its known pieces as probably stronger. It guesses the flag's location from formation patterns. It checks every one of its pieces for exposure before each move.

In AI-vs-AI testing, Hard beat Normal in 61% of games and Normal beat Easy in 92%.

## Running locally

Download `index.html` and open it in any modern browser. Everything (game logic, AI, graphics and sound) is in that one file. Saved games and your last deployment are stored in the browser's localStorage.

## License

[MIT](LICENSE)

FLAGFALL is an original implementation of a classic hidden-rank, capture-the-flag game. It is not affiliated with or endorsed by any commercial board game publisher.
