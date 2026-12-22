# CS449 Peg Solitaire

A Peg Solitaire game in Java Swing, built over several sprints for CS449. Three board shapes, any odd size from 3 to 15, manual or computer play, and recording and replay of games.

![Selecting and jumping pegs, randomizing the board, then switching to the hexagon and diamond boards](docs/demo.gif)

## About

Peg Solitaire is a one-player puzzle. The board starts full of pegs except for the centre hole. You remove pegs by jumping one over another, and the aim is to finish with as few as possible.

This project implements it as a desktop app, with the game rules kept separate from the Swing interface.

## Features

- **Board shapes:** English, Hexagon and Diamond
- **Board sizes:** odd sizes from 3 to 15 (default 7)
- **Manual play:** click a peg, then click where it should land
- **Autoplay:** the computer makes random valid moves
- **Randomize:** shuffle the pegs, keeping the same number of them
- **Record and replay:** save a game to a text file and watch it back
- **Rating:** scored on the pegs left when no moves remain

## Boards

| English | Hexagon | Diamond |
| --- | --- | --- |
| ![English board](docs/english.png) | ![Hexagon board](docs/hexagon.png) | ![Diamond board](docs/diamond.png) |

The shape is built from the board size:

- **English:** a cross, made of the middle horizontal and vertical bands
- **Hexagon:** rows that get shorter towards the top and bottom
- **Diamond:** rows that narrow by one hole on each side moving away from the middle

## Quick start

Requires JDK 11 or newer.

```sh
git clone https://github.com/xandermckie/CS449.git
cd CS449
javac -d out src/Main.java src/com/solitaire/*.java
java -cp out com.solitaire.Main
```

In IntelliJ IDEA, open the folder and run `Main`. The project is set to JDK 25, so change the project SDK if you use another version.

## How to play

1. Pick a board size, board type and game mode, then press **NEW GAME**.
2. Click a peg, then an empty hole two spaces away horizontally or vertically. The peg in between is removed.
3. The game ends when no jumps are left. You see your rating and can start again.

In **Automated** mode, press **AUTOPLAY** to watch the computer play, one move every 0.4 seconds. Clicking pegs does nothing in this mode.

| Pegs left | Rating |
| --- | --- |
| 1 | Outstanding |
| 2 | Very Good |
| 3 | Good |
| 4 or more | Average |

| Button | What it does |
| --- | --- |
| **NEW GAME** | Start over with the selected settings |
| **AUTOPLAY** | Play random moves; press again to pause. From a manual game it starts from a fresh board |
| **RANDOMIZE** | Shuffle the current pegs |
| **RECORD** | Start recording; press again to save |
| **REPLAY** | Open a recording and play it back |

For an accurate replay, press **RECORD** right after **NEW GAME**: a recording does not store the board it started from.

If the window cuts off the status and peg count after **NEW GAME**, drag it taller.

## How it works

```text
GUI  ──  BoardPanel            window, controls, drawing, clicks
 │
Game (abstract)                what every game mode shares
 ├── ManualGame                applies the player's move
 └── AutomatedGame             picks a random valid move
 │
Board                          holes, move rules, game over, rating

GameRecord  ──  GameReplayer   save, load and replay
```

**The board** is a square grid where each cell is `INVALID` (outside the shape), `EMPTY` or `PEG`. A move is valid when it goes from a peg to an empty hole exactly two cells away in a straight line, with a peg in between.

**Randomize** shuffles the existing pegs among the holes. It retries up to 100 times to find a layout that still has a valid move.

### Recording format

Recordings are plain text. Rows and columns are counted from 0.

```text
# PegSolitaire Recording
SIZE:7
TYPE:ENGLISH
MODE:Manual
MOVE:3,1,3,3
END:31:Average
```

`MOVE` is `fromRow,fromCol,toRow,toCol`. A randomize is stored as `RANDOMIZE:` followed by the state of every cell, so it replays exactly. `END` holds the final peg count and rating, and is written when a game finishes.

## Tests

The 12 tests use JUnit 5. Ten cover recording, replay, autoplay and board edge cases; two are introductory examples that test a small calculator defined in the test file. In IntelliJ, run the `test` folder. From a terminal, download the [JUnit console launcher](https://repo1.maven.org/maven2/org/junit/platform/junit-platform-console-standalone/1.10.0/junit-platform-console-standalone-1.10.0.jar) into the project folder, then:

```sh
javac -d out/test -cp junit-platform-console-standalone-1.10.0.jar src/Main.java src/com/solitaire/*.java test/*.java
java -jar junit-platform-console-standalone-1.10.0.jar execute -cp out/test --scan-classpath --include-classname '.*'
```

## Project layout

| File | Role |
| --- | --- |
| `Board.java` | Board shapes, move rules, randomizing, rating |
| `Game.java` | Shared base for the two game modes |
| `ManualGame.java`, `AutomatedGame.java` | Player and computer moves |
| `GameRecord.java`, `GameReplayer.java` | Saving, loading and replaying games |
| `GUI.java`, `BoardPanel.java` | Swing window and board drawing |

Sources are in `src/com/solitaire/`, with the entry point in `src/Main.java`.
