# docker-node-demo

Minimal Node.js HTTP server packaged in Docker — lab exercise.

## Files

| File | Purpose |
|------|---------|
| `index.js` | Built-in `http` server, responds `Hello from Node in Docker` on port 3000. No dependencies. |
| `Dockerfile` | `node:20-slim` base, `/app` workdir, copies `index.js`, exposes 3000, starts with `CMD ["node", "index.js"]`. |
| `.dockerignore` | Excludes `node_modules` and `.git` from the build context. |

## Build & run

```bash
docker build -t node-demo:1.0 .
docker run -d --name node-demo -p 3000:3000 node-demo:1.0
curl http://localhost:3000   # -> Hello from Node in Docker
```

Open <http://localhost:3000> in a browser to confirm.

## Rebuild after a text change (v1.1) and layer caching

Change the response string in `index.js` (here: `Hello from Node in Docker v1.1`), then:

```bash
docker build -t node-demo:1.1 .
```

Expected cache behaviour in the build output:

| Layer | Cached? | Why |
|-------|---------|-----|
| `FROM node:20-slim` | CACHED | Base image unchanged |
| `WORKDIR /app` | CACHED | Instruction unchanged, parent layer unchanged |
| `COPY index.js .` | **not cached** | File content changed → checksum differs |
| `EXPOSE 3000` / `CMD` | rebuilt | Every layer after a cache miss is rebuilt (metadata-only, so effectively instant) |

See [`BUILD-LOG.md`](BUILD-LOG.md) for the actual captured output and per-layer analysis.
