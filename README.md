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

## Improvements in This Version

This version builds on the base project below and adds, among other changes:

- A Minimax-based AI player with board-state memoization and a hint move
- Undo with move history
- A persistent CSV scorecard (`PlayerScore` / `ScoreCardManager`)
- A scoreboard screen ranked using merge sort, accessible from the start and board screens
- Updated board/player screens and styling

## Credit and Licence

This project is based on the open-source Connect Four game by **Gayanuka Bulegoda / lk.ijse DEP** (original repository: https://github.com/gayanukabulegoda/connect-4-game), which is credited here as the base project. The original package structure (`lk.ijse.dep`) is retained.

Licensed under the MIT License — see [LICENSE](LICENSE). The original copyright notice is retained as required by the licence.
