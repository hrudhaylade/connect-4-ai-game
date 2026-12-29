# Connect 4 AI Game

A JavaFX Connect 4 game where a human player (blue) plays against a computer opponent (green) on a 6 × 7 board. The first player to connect four discs horizontally, vertically, or diagonally wins.

## Features

- JavaFX desktop interface with FXML views and CSS styling
- Animated disc drops and turn/status feedback
- AI opponent using depth-limited **Minimax** search with backtracking
- **Memoization (dynamic programming)** of evaluated board states to avoid repeated work
- **Hint** button that suggests a winning, blocking, or centre-column move
- **Undo** support using stored move history
- Persistent **scorecard / scoreboard** tracking games played, wins, draws, losses, and best (fewest) moves per player
- Scoreboard ranking implemented with **merge sort** (best moves, then wins, then player name)
- Scores saved locally as CSV in the user's home directory (`connect4-scorecard.csv`), with an option to clear the scoreboard

## Tech Stack

- Java 11
- JavaFX 18 (FXML)
- JFoenix
- Maven

## Project Structure

```text
src/main/java/lk/ijse/dep/
├── AppInitializer.java        # JavaFX application entry point
├── Launcher.java
├── controller/                # Board, create-player and scoreboard controllers
├── service/                   # Board logic, players, AI, winner and scorecard logic
└── util/                      # Alert helper
src/main/resources/
├── asset/                     # Game images
├── style/                     # CSS
└── view/                      # FXML screens
```

## How to Run

Requirements: JDK 11 or later and Maven.

```bash
git clone https://github.com/hrudhaylade/connect-4-ai-game.git
cd connect-4-ai-game
mvn javafx:run
```

Alternatively, download the project as a ZIP: on the repository page, click **Code → Download ZIP**, unzip the downloaded file, open a terminal in the unzipped folder, and run:

```bash
mvn javafx:run
```

## How to Play

1. Click a column to drop your blue disc into that column.
2. The AI then makes its move with a green disc.
3. Take turns dropping discs. The first player to connect four discs horizontally, vertically, or diagonally wins.
4. Use **Hint** if you would like the game to suggest a move.
5. Use **Undo** to take back a move.
6. Check the scoreboard to see games played, wins, draws, losses, and best (fewest) moves.

## Game Rules

- The board has **6 rows and 7 columns**.
- Players take **alternate turns**, dropping **one disc per turn** into a chosen column.
- A dropped disc **falls to the lowest empty space** in that column.
- Choosing a **full column is invalid** — pick a different column.
- The first player to **connect four discs in any direction** — horizontally, vertically, or diagonally — **wins**.
- If the **board fills up with no winner**, the game is a **draw**.

## Improvements in This Version

This version builds on the base project below and adds, among other changes:

- A Minimax-based AI player with board-state memoization and a hint move
- Undo with move history
- A persistent CSV scorecard (`PlayerScore` / `ScoreCardManager`)
- A scoreboard screen ranked using merge sort, accessible from the start and board screens
- Updated board/player screens and styling

## Credit and Licence

This project is based on the open-source Connect Four game by **Gayanuka Bulegoda / lk.ijse DEP** (original repository: https://github.com/sanjaygayanuka/connect-4-game-assignment).

Licensed under the MIT License — see [LICENSE](LICENSE). The original copyright notice is retained as required by the licence.
