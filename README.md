# Animal Chess

A console version of Animal Chess (a small shogi-style game on a 3x4 board) in Java, playable against another person or a minimax engine.

## 🎓 About

Written for **CS1006 P3** at the University of St Andrews (April 2020) as a **solo project**. The write-up, including a sample game, is in [src/AnimalChess.pdf](./src/AnimalChess.pdf).

## 🎮 What it does

* 3x4 board with a lion, giraffe, elephant and chick per side.
* A chick that reaches the far rank is promoted to a rooster; a captured rooster turns back into a chick.
* Captured pieces go to the capturer's hand and can be dropped back onto empty squares.
* Two modes from the in-game menu: **player vs player** and **player vs engine** (minimax).
* The game ends when a lion is captured.

## 🕹️ Playing

Press `M` for the menu, then choose a new game and a mode. Squares are a column letter (`a`-`c`) plus a row number (`1`-`4`).

* Move: `b3 b2` (from, then to).
* Drop a piece from your hand: piece initial plus square, e.g. `gb2` (`l`, `e`, `g` or `c` for lion, elephant, giraffe or chick).

## 🧠 How it works

* `Animal`, `Piece`, `Player`, `Board` and `Minimax` hold the animals, pieces, per-player move/drop rules, the board and game loop, and the engine.
* Classes have duplicate methods so the engine can try moves on copies of the board.
* `Minimax.possibleStates()` generates every board reachable by one move or drop. `changeState()` runs the recursive minimax search.
* The evaluation scores material and rewards chicks for advancing towards the last rank. The player-vs-engine mode calls the engine with depth 1.

## ▶️ Run it

The project uses the Gradle wrapper (main class `Board`, input from stdin):

```bash
./gradlew run --console=plain
```

On Windows use `gradlew.bat run`. Gradle needs a JDK installed. The sources are plain Java in `src/`, so `javac src/*.java && java -cp src Board` should also work.

## 📄 Report

[src/AnimalChess.pdf](./src/AnimalChess.pdf) covers the class design and a sample game. The author notes missing extras such as save/load, undo and a better UI.
