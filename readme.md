A command-line Tic-Tac-Toe game against an **unbeatable AI opponent** built with the **Minimax algorithm** and alpha-beta pruning. Written in pure Python with no external libraries.

At the highest difficulty the AI never loses. This is verified by an exhaustive check against every possible sequence of human moves (see [Verification](#verification)).

---

## Task Brief (AI Intern, Week 1: Foundations of AI)

**Task:** AI-Based Tic-Tac-Toe Game. Create a game opponent using the Minimax algorithm.
**Tech stack:** Python, Minimax algorithm

| Requirement | Where it is implemented |
|---|---|
| Implement optimal decision-making | `minimax()` and `best_move()` in `tictactoe.py` |
| UI using CLI or simple GUI | Command-line interface: `render()`, `ask_human_move()`, `run_cli()` |
| Track wins/losses | Scoreboard (`print_scoreboard()`) showing your wins, AI wins, draws and win rate |

**Beyond the brief:** alpha-beta pruning, three difficulty levels, automatic side-swapping between games, and a built-in verification suite that proves the AI is optimal.

## Features

- **Unbeatable AI** using Minimax with optimal play
- **Alpha-beta pruning** that cuts the search by about 94% without changing the AI's decisions
- **Smart scoring:** the AI prefers faster wins and delays losses as long as possible
- **Three difficulty levels:** `hard` (pure Minimax), `medium` (plays randomly half the time), `easy` (random)
- **Scoreboard:** tracks wins, losses, draws and win rate across games
- **Sides swap each game**, so you play both as X and as O
- **Shows the AI's search effort** after each AI move
- **Varied play:** equally good moves are chosen at random, so games don't repeat
- **Built-in verification** (`--verify`)

## Quick start

No installation needed beyond Python 3.8+.

```bash
git clone https://github.com/YOUR_USERNAME/tic-tac-toe-minimax.git
cd tic-tac-toe-minimax

python tictactoe.py                       # play (hard AI)
python tictactoe.py --difficulty medium   # easier opponent
python tictactoe.py --no-pruning          # plain Minimax instead of alpha-beta
python tictactoe.py --verify              # run the optimality checks
```

**On Google Colab:**

```python
!git clone https://github.com/YOUR_USERNAME/tic-tac-toe-minimax.git
%cd tic-tac-toe-minimax
%run tictactoe.py
```

Use `%run` (not `!python`) so that the game can read your keyboard input.

## How to play

Squares are numbered 1-9. Type a number to place your mark, or `q` to quit.

```
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

Sample output from a real game (you are X, the AI is O):

```
 O | 2 | 3
---+---+---
 4 | X | 6
---+---+---
 7 | 8 | X

AI (O) plays 3 (searched 491 positions)
```

After each game the scoreboard is shown:

```
+------------ SCOREBOARD -----------+
| You won : 0                       |
| AI won  : 1                       |
| Draws   : 0                       |
| Games   : 1   (your win rate: 0%) |
+-----------------------------------+
```

## How the AI works

### Minimax

Minimax looks ahead through every possible continuation of the game. It assumes that:
- the **AI picks the move that maximizes its score**, and
- the **opponent picks the move that minimizes it** (i.e. plays perfectly too).

At the end of each line of play, the position gets a score:

| Outcome | Score |
|---|---|
| AI wins | `10 − depth` |
| Draw | `0` |
| AI loses | `depth − 10` |

Subtracting the depth makes the AI **prefer quicker wins** and **delay unavoidable losses**. Scores are passed back up the game tree, and the AI plays the move with the best result. Because it assumes the opponent plays perfectly, the AI can never be tricked into a loss.

### Alpha-beta pruning

Plain Minimax checks every branch. Alpha-beta pruning skips branches that cannot affect the final decision: once one option is already worse than a choice found earlier, the rest of that branch is ignored. The chosen moves are identical, but far fewer positions are searched.

| Search for the AI's first move (empty board) | Positions searched |
|---|---|
| Plain Minimax | 549,945 |
| Alpha-beta pruning | 34,202 (94% fewer) |

### Choosing between equal moves

Several moves often have the same best score. The AI picks one of them at random so it doesn't play the identical game every time. Scores for every candidate move are computed in full, so this never weakens the AI.

## Verification

Run `python tictactoe.py --verify`. It performs three checks:

1. **Exhaustive check.** The AI plays against *every possible* sequence of human moves, once as X and once as O. Result: **0 losses in all 645 games**, with and without pruning.

   | AI plays as | Games | AI wins | Draws | AI losses |
   |---|---|---|---|---|
   | X (moves first) | 76 | 72 | 4 | **0** |
   | O (moves second) | 569 | 366 | 203 | **0** |

2. **Simulation.** 200 games against a random player, alternating sides: **169 AI wins, 31 draws, 0 losses**.

3. **Search effort.** Plain Minimax vs alpha-beta, as in the table above.

## Project structure

```
tictactoe.py   # game rules, Minimax AI, CLI, scoreboard, verification
README.md
LICENSE
```

Inside `tictactoe.py`:

| Section | Contents |
|---|---|
| 1. Game rules | `winner()`, `available_moves()`, `is_full()` |
| 2. The AI | `minimax()`, `best_move()`, `ai_choose()` |
| 3. Command-line interface | `render()`, `play_game()`, `run_cli()`, scoreboard |
| 4. Verification | `verify_never_loses()`, `simulate_vs_random()`, `search_comparison()` |

## Limitations and future work

- Command-line only; a graphical interface (e.g. Tkinter or Pygame) would be a natural extension
- Only the standard 3×3 board; larger boards would need depth limits and a heuristic evaluation function
- Scores reset when you quit; they could be saved to a file between sessions
- Medium and easy difficulty use random moves rather than a smarter weaker strategy



## Author

**Akshit Wadhawan**
