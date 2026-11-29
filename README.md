# Palace V3

V3 turns Palace into a two-person card game with a separate desktop window for each seat. One player opens the lobby and the second joins with a nickname. Both windows run on the same computer. Each displays its player's hand, the other player's exposed cards, and the shared draw deck and pile.

The host and guest each make the opening choice privately on their own screen. Once the game is underway, the card just played, the size of the draw deck, and whose turn comes next have to agree in two different windows. V3 tackles that synchronization for a pair of players on loopback.

![The Palace host lobby shows Guest connected from 127.0.0.1, Players 2/2, and an enabled Start Game button](docs/screenshots/local-lobby.png)

*Once the guest joins, the host can start the deal.*

## Two windows, one hand

In **Online**, one player chooses **Host Lobby** and the other joins at `127.0.0.1`. When the lobby reaches two players, the host can start. Each player selects three of six cards to leave face up. Once both confirm, players take turns placing a legal card or picking up the pile. The face-up cards enter play after the draw deck and the player's hand run out. Face-down cards come last.

![Player 1's table with three rows of cards on each side and the draw deck and pile controls between them](docs/screenshots/table.png)

*Both players have confirmed their opening cards. Each window shows the table from its player's side.*

## Taking the guest seat on one computer

![The V3 Join Lobby dialog with loopback address and the example nickname Fern filled in](docs/screenshots/joining-as-fern.png)

*The guest's window before connecting. The host's view above shows the later state after a guest has joined.*

Open the host in one copy and leave it in the lobby. In the second copy, enter `127.0.0.1` and a nickname such as Fern, then choose **Join Lobby**. The address refers to the same computer as the guest window. With no host listening, the guest sees a connection message and can correct the entry. A successful connection gives the host the second seat and enables **Start Game**. The guest waits for that start signal rather than dealing a separate hand.

Once both windows show cards, compare the row closest to each player. Fern can inspect Fern's six opening cards. The host can see which cards Fern eventually sets aside face up, but the remainder of Fern's hand is shown as concealed cards. Confirm on both screens, watch whose turn the table indicates, and make a play in the active window. Matching faces in the pile and the change in the opposing hand count are visible checks that both windows are following one deal. [Guest lobby, paired game connections and table updates](main.py)

## What each player sees

The host shuffles one 52-card deck and deals both seats. Each gets three face-down cards and six cards from which to choose their face-up row. After that first deal, both windows show the same 34-card draw deck. During the selection phase, changing which three cards are highlighted changes only the pending choice. Once each side has confirmed, the pile starts empty and Player 2's hand is disabled while Player 1 takes the opening turn.

On a turn, the active player can place matching cards together. The deck refills a short hand to three while cards remain. Playing a ten or completing a run of four of a kind clears the pile. A seven limits the next ordinary card to seven or below. If a player has to pick up, the other window sees the cleared pile and the larger hand. Once a player's hand and the deck are empty, their face-up row becomes their hand, followed by the bottom row. A game-over dialog identifies the winner and offers a rematch. [Game controller and table](main.py)

## How the windows communicate

PyQt6 builds the lobby and table. The two Python processes exchange JSON messages over TCP sockets. Qt signals apply incoming changes to the card display. The lobby listens on the loopback interface at port `12345`. Starting the game opens a separate connection to `localhost:5555`. That second address is why both players need a window on the same machine, even though the join dialog asks for a host address. The application loads the card faces from disk. [Application entry point](main.py) · [Card artwork](_internal/palaceData/cards)

The older player-count and difficulty menu is still visible. This controller deals for two connected players. [V2 has the computer opponents](https://github.com/mikelit15/PalaceAppV2).

The lobby connection carries joins, nicknames, and the signal to start. At the table, the host sends the draw deck and Player 2's deal. A move then transmits the hand, top cards, and bottom cards for both players, along with the pile, active player, and seven rule. Each window decides which faces to show. Hiding an opponent's cards is a display choice in this two-process prototype. The two copies exchange the underlying card values.

## Run locally

Use Windows and Python 3.11 with `PyQt6==6.7.1`, `PyQt6-Qt6==6.7.3`, and `pyqtdarktheme==2.1.0`. From two terminals in the repository root, run `python main.py`. [Windows environment commands](https://github.com/mikelit15/PalaceAppV3/blob/aa3d1d5c4f4897d27f7084490d43bbe26191a673/README.md#open-two-copies)
