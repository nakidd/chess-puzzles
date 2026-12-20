# Find the better move

Chess puzzles made from your own chess.com games. Add a chess.com username, tap
"Check my latest games", and a chess engine running in the browser finds the
moments where you had a much better move. Each one becomes a puzzle.

Open it at https://nakidd.github.io/chess-puzzles/ and use "Add to Home Screen"
on a phone. Progress is saved on each phone.

## Chess engine

The app runs Stockfish on the phone. By default it uses **Stockfish 19 lite** (WebAssembly, single-threaded), from [stockfish.js](https://github.com/nmrugg/stockfish.js) (npm package `stockfish` 19.0.2), stored in `engine/`. It is free software under the GNU GPL v3: see `engine/COPYING.txt`. Source code: https://github.com/nmrugg/stockfish.js and https://github.com/official-stockfish/Stockfish.

Older phones can switch to the classic **Stockfish 10** (asm.js, loaded from cdnjs) on the home screen.
