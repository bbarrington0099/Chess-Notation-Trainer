# Chess Notation Trainer

A small browser app for learning chess coordinates and reading moves in algebraic notation, from both White’s and Black’s side of the board.

## Getting started

Open `chess-notation-trainer.html` in a modern web browser. It’s a single file with no dependencies, installation or build step.

## Training modes

**Notation → Square:** you’re given a coordinate such as `e4`. Click or tap that square. The pieces on the board are there as visual noise.

**Notation → Move:** you’re given a move such as `Nf3`. Drag the piece to the destination, or tap the piece and then the square.

## Features

- Each challenge is shown from White’s or Black’s side at random. No coordinates are printed on the board.
- Legal-move dots can be turned on or off in move mode.
- **Show hint** helps with the current challenge.
- Correct answers, streak and accuracy are tracked. **Reset score** clears them.
- The layout adapts to desktop screens and to phones in portrait or landscape.

## Reading the notation

Files (columns) are lettered `a`–`h` and ranks (rows) are numbered `1`–`8`. A square keeps the same name whichever side you view it from.

| Letter | Piece  |
|--------|--------|
| K      | King   |
| Q      | Queen  |
| R      | Rook   |
| B      | Bishop |
| N      | Knight |

## Scope

Move challenges use a single king, queen, rook, bishop or knight on an otherwise empty board. Pawn moves, captures, check, castling, promotion and disambiguation aren’t covered.

## Saved data

Only the legal-move dots setting is saved, using the browser’s `localStorage` where available. Scores reset when the page is reloaded.
