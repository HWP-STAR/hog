# The Game of Hog

A dice-based strategy board game implemented in Python, inspired by the CS61A course project at UC Berkeley.

## Overview

Hog is a two-player game where players take turns rolling dice to score points. The first player to reach **100 points** wins. The game features several unique rules that add strategic depth:

- **Rolling Penalty**: If any die shows a 1, the entire turn score is reduced to 1 point.
- **Boar Brawl**: When choosing to roll 0 dice, players score based on the difference between their own ones digit and the opponent's tens digit (multiplied by 3, minimum 1 point).
- **Sus Fuss**: After each turn, if the player's score has exactly 3 or 4 factors, their score increases to the next prime number.

## Project Structure

```
hog/
├── hog.py              # Core game logic and strategy implementations
├── dice.py             # Dice simulation functions (fair and test dice)
├── hog_ui.py           # Text-based user interface for interactive play
├── hog_gui.py          # Web-based GUI server
├── ucb.py              # Utility functions (decorators, tracing, etc.)
├── default_graphics.py # SVG graphics for the GUI dice
├── gui_files/          # Frontend files for the web GUI
├── tests/              # Test files for each problem (00-12)
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Python 3.x

### Running the Game

**Text-based interface** (interactive or auto-play):

```bash
# Watch two AI players compete
python hog_ui.py

# Play as Player 0 against AI
python hog_ui.py -n 1

# Two human players
python hog_ui.py -n 2
```

**Web GUI**:

```bash
python hog_gui.py
# Open http://localhost:31415 in your browser
```

**Strategy experiments**:

```bash
python hog.py -r
```

## Game Rules

1. Players alternate turns. On each turn, a player chooses to roll 0-10 dice.
2. **If any die shows a 1 (Pig Out)**: The turn score is 1 point (instead of the sum).
3. **If no die shows a 1**: The turn score is the sum of all dice.
4. **Rolling 0 dice (Boar Brawl)**: Score = 3 × |(player's ones digit) − (opponent's tens digit)|, minimum 1.
5. **Sus Fuss**: After scoring, if the new total has exactly 3 or 4 factors, round up to the nearest prime.
6. First player to reach 100 points wins.

## Key Functions

| Function | Description |
|----------|-------------|
| `roll_dice(n, dice)` | Roll `n` dice; returns 1 if any is 1, else returns sum |
| `boar_brawl(player, opponent)` | Score when rolling 0 dice |
| `take_turn(n, player, opponent, dice)` | Full turn logic combining rolling and boar brawl |
| `sus_points(score)` | Apply Sus Fuss rule to a score |
| `play(s0, s1, update, ...)` | Simulate a full game between two strategies |
| `always_roll(n)` | Strategy: always roll `n` dice |
| `catch_up(score, opp)` | Strategy: roll 6 if behind, else 5 |

## Strategy Development

The project challenges you to implement and optimize strategies:

- **Problem 6**: `always_roll(n)` - A fixed strategy
- **Problem 10**: `boar_strategy` - Leverage Boar Brawl when beneficial
- **Problem 11**: `sus_strategy` - Combine Boar Brawl with Sus Fuss awareness
- **Problem 12**: `final_strategy` - Your optimized strategy

## Testing

Run individual test files to verify your implementations:

```bash
python -m tests.00   # Test roll_dice
python -m tests.01   # Test boar_brawl
python -m tests.02   # Test take_turn
# ... and so on through tests.12
```

## License

This project is part of the UC Berkeley CS61A curriculum.
