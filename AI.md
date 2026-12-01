# 🤖 AI

`RandomAI` picks a legal move. `MinimaxAI` searches with alpha-beta pruning and can use the opening book.

```typescript
import { Game, MinimaxAI, getDefaultConfig } from '@rumenx/chess';

const game = new Game();
game.move({ from: 'e2', to: 'e4' });

const ai = new MinimaxAI(getDefaultConfig('medium'));
const move = await ai.getBestMove(game);
game.move(move);
```

`getDefaultConfig()` accepts `harmless`, `easy`, `medium`, `hard`, `expert`, and `godlike`. Those names set the search depth and how often the engine plays a random legal move.

`analyze(game)` returns a longer evaluation. `OpeningBook.getMove(game)` returns a book move when the position is in the book.
