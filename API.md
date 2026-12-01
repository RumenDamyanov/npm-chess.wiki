# 🌐 API

`ApiServer` exposes the engine over HTTP. Express is an optional peer dependency.

```typescript
import { ApiServer } from '@rumenx/chess';

const server = new ApiServer({ port: 3000 });
server.listen(3000);
```

`listen()` starts Express. `getApp()` returns the Express application when you want to mount it yourself.

The route list is in `examples/api-server.ts` and in the repository README under "REST API Server". The server creates games and accepts moves. It does not replace `Game` when you only need the rules in process.
