# Palace V3

Run two copies of this PyQt6 card game on one Windows computer to play a head-to-head hand of Palace. One window hosts the lobby and the other joins as Player 2. V3 uses loopback for both the lobby and the game, so both players' windows belong on the same machine.

![The Palace host lobby shows Guest connected from 127.0.0.1, Players 2/2, and an enabled Start Game button](docs/screenshots/local-lobby.png)

*Once the guest joins, the host can start the deal.*

## Open two copies

Install Python 3.11 for Windows and open PowerShell in the repository root. The project reads its [card art](_internal/palaceData/cards) relative to this directory. Use [main.py](main.py) for both copies.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PyQt6==6.7.1 PyQt6-Qt6==6.7.3 pyqtdarktheme==2.1.0
.\.venv\Scripts\python.exe main.py
```

Open a second PowerShell window in the same directory and run the last command again.

## Join the same table

1. In the first window, choose **Online** and **Host Lobby**.
2. In the second window, choose **Online** and **Join Lobby**. Enter `127.0.0.1` for the host address, enter a nickname, and click **Join Lobby**.
3. When the host sees **Players: 2/2**, click **Start Game**. Both players receive six cards to choose from. In each window, select three cards and click **Confirm** to set those cards aside face up.
4. When it is your turn, click a playable card and choose **Place**. Use **Pick Up Pile** if you have no legal play. Use your face-up cards and then your face-down cards after the deck and your hand run out. **Rules** on the home screen explains the special ranks.

![Player 1's table with three rows of cards on each side and the draw deck and pile controls between them](docs/screenshots/table.png)

*Both players have confirmed their opening cards. Each window shows the table from its player's side.*

The lobby uses TCP port `12345`. When the host starts the game, the two copies open a second connection on `localhost:5555`. Both ports must be free before you start. For a game against the computer, use [Palace V2](https://github.com/mikelit15/PalaceAppV2). V3 still displays the older player-count and difficulty menu, but its controller deals for two connected players.
