# 📝 FEN and PGN

`FenParser` reads and writes Forsyth-Edwards Notation. `PgnParser` reads and writes Portable Game Notation.

```typescript
import { FenParser, Game, PgnParser } from '@rumenx/chess';

const game = new Game();
game.move({ from: 'e2', to: 'e4' });

const fen = game.getFen();
const position = FenParser.parse(fen);
const pgn = PgnParser.generate(game);
const loaded = PgnParser.loadGame(pgn);
```

`FenParser.parse()` returns the position parts. It does not return a `Game`. `PgnParser.generate()` writes the game. `PgnParser.loadGame()` returns a `Game`, or `null` when the PGN cannot be loaded. `PgnParser.parse()` returns the tags and move text.

`getFen()` on `Game` is the shortest way to read the current position.
