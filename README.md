# Palace V5

Play the card game Palace with up to three other people. One copy of the desktop app hosts the table and the others join by IP address. You start with six cards in hand, choose three to save face up, and try to be the first to play through your face-down cards.

![Two-player Palace table with the guest's cards at the top, the host's hand at the bottom, and the draw deck showing 34 cards remaining](docs/screenshots/table.png)

*The guest has the first turn. Each player sees their own hand and the face-up cards saved by both players.*

## Try a two-player game

Install Python 3.11 for Windows. Open PowerShell in this repository, alongside [main.py](main.py) and the [palaceData](palaceData) directory.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install PySide6==6.7.3 pyqtdarktheme==2.1.0
.\.venv\Scripts\python.exe main.py
```

1. Choose **Play Online** and **Host Game**. Leave this window open. The host occupies the first seat.
2. In another terminal in the repository root, run `.\.venv\Scripts\python.exe main.py` again. In this second window, choose **Play Online** and **Join Game**. Enter `127.0.0.1`, add a nickname, and click **Join Lobby**.
3. In the host window, click **Start Game** once the counter reaches **Players: 2/4**. In each window, click three of the six hand cards and choose **Confirm**.
4. Check **Current Player** in the center of the table. In that player's window, select a card and click **Place**. Normally you must match or beat the top rank. A two resets the rank, a ten clears the pile, and a seven makes the next player go low. If you cannot play, pick up the pile.

To play on separate computers, run the same version on each machine and enter the host's LAN IPv4 address on each guest. The host needs TCP port `12345` available and reachable from the guests. Wait for all players to join before starting the game.

## What this version includes

[main.py](main.py) contains the menus, host and guest lobbies, table widgets, and turn logic. V5 uses the same network game as [V4](https://github.com/mikelit15/PalaceAppV4) and keeps the Python code in one file. **Play Online** opens that game. On the home menu, **Play** has no handler and **Rules** prints a message to the terminal. For an offline match against the computer, use [Palace V2](https://github.com/mikelit15/PalaceAppV2).
