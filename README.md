# Palace V5

Palace V5 is the single-file edition of the networked Palace card game. Two to four people can share a table from separate Windows computers, or open two windows on one machine. Each sees their own hand and the face-up cards everyone saved at the start.

The same application can act as the host or a guest. The lobby assigns seat numbers and nicknames. At the table, each window draws the game from its own player's point of view, but the pile, size of the draw deck, and turn indicator are shared. Two- and four-player games use the same rules with noticeably different amounts of draw stock.

![Two-player Palace table with the guest's cards at the top, the host's hand at the bottom, and the draw deck showing 34 cards remaining](docs/screenshots/table.png)

*The guest has the first turn. Each player sees their own hand and the face-up cards saved by both players.*

## What happens during a game

One player opens **Play Online** and hosts. Guests join by IP address and nickname. The host starts when everyone is seated. Each person picks three of six hand cards to save face up. Players then take turns matching or beating the pile, or picking it up when they cannot play. A two resets the rank. After a seven, ordinary cards must be seven or lower. A ten clears the pile. After the draw deck and hand run out, the saved cards come into play, followed by the face-down cards.

## The opening choices decide who leads

The host gives every player three face-down cards and six cards to see. Each player keeps three in hand and saves the other three face up. A lower total among the saved cards can win the opening lead, so setting aside high cards for later has an immediate cost. At a table of three or four, the opening player's neighbors also determine direction. The game takes the neighbor with the lower face-up total. A two-player table simply alternates seats on ordinary plays.

With two players, 34 of the original 52 cards remain to draw. With three players that falls to 25, and with four it is 16. The screenshot shows two seats after the opening choice. The number in the middle counts the cards still available to draw.

## Inside the single Python file

V5 keeps V4's network game. One Python file contains the lobby, host and guest connections, table widgets, and turn logic. PySide6 provides the Qt menus and card controls. The host listens on TCP port `12345` and sends game updates to the other windows. The images remain separate so each player can draw the board from local files. [Game source](main.py) · [Card artwork](palaceData) · [V4 and its alternative scripts](https://github.com/mikelit15/PalaceAppV4)

**Play Online** opens the working game. The older **Play** button has no handler and **Rules** writes a message to the terminal. [V2 offers offline computer opponents](https://github.com/mikelit15/PalaceAppV2).

## Following one move

If two nines are legal, the active player can select both and place them together. The controller removes those cards from the hand, changes the pile, and draws replacements while the hand has fewer than three cards and the deck has stock. It then sends the changes to the other windows. Four consecutive nines on the pile clear it, even if an earlier turn supplied the first pair.

With no cards left to draw, an empty hand brings the saved face-up cards into play. The bottom cards are last, and a blind card that fails the current rule can force a pickup. Clearing all three groups ends the hand. The winner dialog offers **Play Again**, a return to the menu, or exit. A new hand needs the remaining players to agree to the rematch. The host then reshuffles and sends a fresh deal. [Game state, rematch requests, and deck synchronization](main.py)

## Run locally

Use Windows and Python 3.11 with `PySide6==6.7.3` and `pyqtdarktheme==2.1.0`. Run `python main.py` from the repository root on each machine. Guests enter the host's LAN IPv4 address, or `127.0.0.1` when using two copies locally. [Windows setup and two-player walkthrough](https://github.com/mikelit15/PalaceAppV5/blob/6ec625323a5ddd2e5c82b99e3cf155f7e8e16c0d/README.md#try-a-two-player-game)
