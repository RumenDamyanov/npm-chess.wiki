# ⚡ Quick Start

```typescript
import { Game } from '@rumenx/chess';

const game = new Game();
const played = game.move({ from: 'e2', to: 'e4' });

if (played === null) {
  throw new Error('Illegal move');
}

console.log(game.getFen());
console.log(game.getStatus());
```

`move()` returns the played `Move`, or `null` when the move is illegal. `getStatus()` returns `'active'` while the game continues.

See [Game](Game) for history and legal moves.
