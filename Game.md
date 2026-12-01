# ♟️ Game

`Game` keeps the board, the side to move, castling rights, and the move history.

```typescript
const game = new Game();
game.move({ from: 'e2', to: 'e4' });
game.move({ from: 'e7', to: 'e5' });

const replies = game.getLegalMovesFrom('g1');
const history = game.getHistory();
```

`getLegalMoves()` returns every legal move in the position. `getLegalMovesFrom(square)` returns the legal moves that start on that square.

Special moves use the same `move()` call. Castling, en passant, and promotion are accepted when the position allows them. A promotion sets the promotion piece on the move options.

`getStatus()` reports checkmate, stalemate, and the draw conditions the engine detects: insufficient material, the fifty-move rule, and threefold repetition.
