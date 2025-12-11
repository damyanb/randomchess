# Random Chess

A web application that generates and plays random chess games automatically.

## Concept

Each time you reload the page, a completely random chess game is generated. The game plays itself by making random legal moves until the game ends (checkmate, draw, stalemate, etc.). Once the entire game is calculated, you can replay it using video-like controls.

## Features

- **Random Game Generation**: Every reload creates a new random game
- **Automatic Play**: The game calculates all moves automatically before displaying
- **Video Player Controls**: 
  - Frame-by-frame navigation (◁◁ ▶ ▷▷)
  - Play/Pause button
  - Progress bar for quick navigation
  - Reset to start a new game
- **Statistics**: 
  - Game result
  - Total moves
  - Moves by color
  - Pieces captured
  - Castles performed
- **Move Highlighting**: Last move is highlighted with an orange border
- **Move List**: Complete list of all moves in the game

## How It Works

1. The page loads and starts calculating a random game
2. Black moves first (as specified)
3. Each move is chosen randomly from all legal moves available
4. Special moves are handled randomly:
   - Castling (if available)
   - Pawn promotion (randomly chooses queen, rook, bishop, or knight)
   - En passant (if available)
5. The game continues until checkmate, draw, or stalemate
6. Once calculated, you can replay the game with full controls

## Design

- **Solarized Light** color scheme
- **Typewriter-style** fonts (Special Elite, Courier Prime)
- **Minimalist** interface with icon-based controls
- **Floating controls** at the bottom of the page

## Credits

Created by [d100tific](https://damyanb.github.io/DamyanSantander.github.io/)

