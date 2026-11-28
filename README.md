# Palace V3

V3 turns Palace into a two-person card game with a separate desktop window for each seat. One player opens the lobby and the second joins with a nickname. Both windows run on the same computer. Each displays its player's hand, the other player's exposed cards, and the shared draw deck and pile.

![The Palace host lobby shows Guest connected from 127.0.0.1, Players 2/2, and an enabled Start Game button](docs/screenshots/local-lobby.png)

*Once the guest joins, the host can start the deal.*

## Two windows, one hand

In **Online**, one player chooses **Host Lobby** and the other joins at `127.0.0.1`. When the lobby reaches two players, the host can start. Each player selects three of six cards to leave face up. Once both confirm, players take turns placing a legal card or picking up the pile. The face-up cards enter play after the draw deck and the player's hand run out. Face-down cards come last.

![Player 1's table with three rows of cards on each side and the draw deck and pile controls between them](docs/screenshots/table.png)

*Both players have confirmed their opening cards. Each window shows the table from its player's side.*

## How the windows communicate

PyQt6 builds the lobby and table. The two Python processes exchange JSON messages over TCP sockets. Qt signals apply incoming changes to the card display. The lobby listens on the loopback interface at port `12345`. Starting the game opens a separate connection to `localhost:5555`. That second address is why both players need a window on the same machine, even though the join dialog asks for a host address. The application loads the card faces from disk. [Application entry point](main.py) · [Card artwork](_internal/palaceData/cards)

The older player-count and difficulty menu is still visible. This controller deals for two connected players. [V2 has the computer opponents](https://github.com/mikelit15/PalaceAppV2).

## Run locally

Use Windows and Python 3.11 with `PyQt6==6.7.1`, `PyQt6-Qt6==6.7.3`, and `pyqtdarktheme==2.1.0`. From two terminals in the repository root, run `python main.py`. [Windows environment commands](https://github.com/mikelit15/PalaceAppV3/blob/aa3d1d5c4f4897d27f7084490d43bbe26191a673/README.md#open-two-copies)
