**Chess Notation Trainer**

A single-file browser app for learning chess coordinates and standard algebraic notation (SAN). Practice finding squares or playing the move shown, from either side of the board, including captures, en passant, castling, promotion, disambiguation, check, and mate.

## Getting started

Open `chess-notation-trainer.html` in a modern web browser. It is a single self-contained file with no dependencies, installation, or build step.

## Training modes

**Square**  
You are given a coordinate (e.g. `e4`). Click or tap that square. Scattered pieces act as visual noise.

**Move**  
You are given a move in algebraic notation (e.g. `Nf3`, `exd5`, `O-O`, `e8=Q+`). Drag the piece to its destination, or click the piece then the target square. Promotion choices appear when needed.

## Board view

- **Random**, **White**, or **Black** perspective (preference is remembered).
- Rank/file labels can be revealed with the hint controls.
- “White at the bottom” / “Black at the bottom” note is always shown.

## Move notation categories

In Move mode you can practice:

- All notation types (mixed)
- Ordinary moves
- Captures
- Pawn captures
- En passant
- Disambiguation (same piece type)
- Castling
- Check
- Checkmate
- Promotion

Challenges are drawn from a large pool of generated and curated positions that cover these cases.

## Timed practice

- Untimed, 30 seconds, 1 minute, or 3 minutes.
- Start / Pause controls.
- When time expires the session ends and your score is recorded.
- Personal bests and total timed sessions are stored per mode and time limit (on this device).

## Other features

- Legal-move dots (on/off, preference saved).
- “Always show hint” toggle (preference saved) or a one-shot “Show hint” button.
- “Show answer” reveals the correct square or move.
- Live score, streak, and accuracy.
- Reset score / start a new untimed or timed session at any time.
- Drag-and-drop or click-to-select + click-to-move.
- Clear visual feedback for correct/incorrect attempts and animated piece movement.
- Responsive layout for desktop and phones (portrait and landscape).

## Reading the notation

Files (columns) are lettered a–h left to right from White’s perspective; ranks (rows) are numbered 1–8. A square keeps the same name no matter which side you view the board from.

| Letter | Piece  |
|--------|--------|
| K      | King   |
| Q      | Queen  |
| R      | Rook   |
| B      | Bishop |
| N      | Knight |
| (none) | Pawn   |

Common markers: `x` = capture, `+` = check, `#` = checkmate, `=` = promotion, `O-O` / `O-O-O` = castling.

## Saved data

The following are stored in the browser’s `localStorage` when available:

- Board-view preference
- Legal-move dots setting
- “Always show hint” setting
- Personal bests and session counts for timed modes

Untimed scores reset when you clear them or reload the page (except the stored personal bests).

## Scope

The trainer focuses on reading and executing standard algebraic notation. It includes a full move generator for the positions it creates, so castling rights, en-passant availability, checks, and promotions are handled correctly.
