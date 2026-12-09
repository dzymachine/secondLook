# ♞ Second Look

A chess field notebook for players who know how the pieces move and wonder *what to do with them*. Try your own move on the board, compare it with the coach’s idea, and see the position each move leaves behind.

**[Download the game](https://github.com/dzymachine/secondLook/archive/refs/heads/main.zip)** · Unzip the folder and open `index.html` in your browser. The whole course runs offline.

![In the King’s pawn lesson, White has played e3. The board marks the pawn and the coach explains which extra square e4 would control.](docs/images/compare-your-idea.png)

## Inside one move

On your first turn, all 32 pieces are home. The coach asks how you might claim space in the center and give a bishop room to move. **You get the first guess.** Drag a piece, or select its starting square and then its destination.

Suppose you push the pawn in front of your king one square. You’ve spotted something important: the bishop can get out. What would change if the pawn went two squares? Choose **See coach’s board** and look at **d5**. From **e4**, your pawn guards that square too. You can go back to your guess, try again, or continue and see Black’s reply.

## The learning path

| Stage | Lessons | What you’ll practice |
| --- | ---: | --- |
| **1 · Find your feet** | 3 | Open a line for a bishop, give a knight a job, and castle while the path is safe. |
| **2 · Choose an opening** | 5 | Play the Italian, Scotch, Queen’s Gambit, London, and Caro-Kann. Learn when each fits the position and what you’re trying to achieve. |
| **3 · Read a threat** | 4 | Count recaptures, fork a king and rook, pin a defender, and stop an early checkmate threat. |
| **4 · Make a plan** | 3 | Attack the base of a pawn chain, weigh a bishop-for-knight trade, and open a file for a rook. |
| **5 · Play an ending** | 2 | Take over a rook ending from Capablanca–Tartakower, New York 1924. Bring the rook in first, then find a route for the king to help its pawn. |

Open **Learning path** to choose any lesson. Each starts from the full board. For later positions, step through the moves that led there or choose **Go to my move**. **Show me the move** highlights the piece and destination for one turn. Your browser remembers completed lessons on that device.

## Inside the repository

| Path | What’s there |
| --- | --- |
| [`index.html`](index.html) | The playable game, including the board, lesson positions, coaching text, and styles. This is the file to open. |
| [`ga.json`](ga.json) | The Game Anything manifest, with the game version and learning goal. |
| [`production/evidence/`](production/evidence/) | The original board preview and its target display size. |
| [`docs/images/`](docs/images/) | The in-game screenshot shown above. |
