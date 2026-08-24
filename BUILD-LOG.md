# Build log — node-demo 1.0 → 1.1

Captured on 2026-08-24 with Docker 29.1.3 (legacy builder, so each step prints
`---> Using cache` when a layer is reused).

## 1. `docker build -t node-demo:1.0 .`

```text
Sending build context to Docker daemon  6.144kB
Step 1/5 : FROM node:20-slim
20-slim: Pulling from library/node
3c02fd806613: Pulling fs layer
ff86ea2e5edc: Pulling fs layer
64cfb949317c: Pulling fs layer
e54aec64c365: Pulling fs layer
804d4d68057c: Pulling fs layer
e54aec64c365: Download complete
3c02fd806613: Download complete
c25f5f744a13: Download complete
64cfb949317c: Download complete
31633b71bda5: Download complete
ff86ea2e5edc: Download complete
804d4d68057c: Download complete
ff86ea2e5edc: Pull complete
e54aec64c365: Pull complete
804d4d68057c: Pull complete
3c02fd806613: Pull complete
64cfb949317c: Pull complete
Digest: sha256:2cf067cfed83d5ea958367df9f966191a942351a2df77d6f0193e162b5febfc0
Status: Downloaded newer image for node:20-slim
 ---> 2cf067cfed83
Step 2/5 : WORKDIR /app
 ---> Running in a87ea8affbc3
 ---> Removed intermediate container a87ea8affbc3
 ---> 1963e55af311
Step 3/5 : COPY index.js .
 ---> 68a8adce91c2
Step 4/5 : EXPOSE 3000
 ---> Running in 38a5eb9a9a0e
 ---> Removed intermediate container 38a5eb9a9a0e
 ---> a86aa752449c
Step 5/5 : CMD ["node", "index.js"]
 ---> Running in 24de0f383cbd
 ---> Removed intermediate container 24de0f383cbd
 ---> 8577470733f0
Successfully built 8577470733f0
Successfully tagged node-demo:1.0
```

## 2. Run and confirm

```text
$ docker run -d --name node-demo -p 3000:3000 node-demo:1.0
$ curl -i http://localhost:3000
HTTP/1.1 200 OK
Content-Type: text/plain

Hello from Node in Docker
```

## 3. Change the message, rebuild as `node-demo:1.1`

`index.js`: `'Hello from Node in Docker'` → `'Hello from Node in Docker v1.1'`

```text
Sending build context to Docker daemon  6.144kB
Step 1/5 : FROM node:20-slim
 ---> 2cf067cfed83
Step 2/5 : WORKDIR /app
 ---> Using cache
 ---> 1963e55af311
Step 3/5 : COPY index.js .
 ---> 67dbf7f6bac9
Step 4/5 : EXPOSE 3000
 ---> Running in 875adca22cb1
 ---> Removed intermediate container 875adca22cb1
 ---> 0891975eae45
Step 5/5 : CMD ["node", "index.js"]
 ---> Running in ac991d0cf4e0
 ---> Removed intermediate container ac991d0cf4e0
 ---> 598549695560
Successfully built 598549695560
Successfully tagged node-demo:1.1
```

```text
$ docker rm -f node-demo && docker run -d --name node-demo -p 3000:3000 node-demo:1.1
$ curl http://localhost:3000
Hello from Node in Docker v1.1
```

## 4. Cache analysis

| Step | Instruction | 1.0 layer id | 1.1 layer id | Cached in 1.1? |
|------|-------------|--------------|--------------|----------------|
| 1 | `FROM node:20-slim` | `2cf067cfed83` | `2cf067cfed83` | **Yes** — base image already pulled, same digest |
| 2 | `WORKDIR /app` | `1963e55af311` | `1963e55af311` | **Yes** — prints `---> Using cache`, identical layer id |
| 3 | `COPY index.js .` | `68a8adce91c2` | `67dbf7f6bac9` | **No** — the file's checksum changed (`file:8bf2607c…` → `file:8f3187d3…`), so a new layer is created |
| 4 | `EXPOSE 3000` | `a86aa752449c` | `0891975eae45` | **No** — instruction is unchanged, but its parent layer changed, so it runs again (`Running in …`) |
| 5 | `CMD ["node","index.js"]` | `8577470733f0` | `598549695560` | **No** — same reason as step 4 |

Key takeaways:

- Docker's cache is a chain: once one layer misses (step 3, because `index.js` changed),
  **every subsequent layer is rebuilt** even if its instruction text is identical.
- Everything *before* the changed file (base image, `WORKDIR`) is reused, which is why the
  second build took a fraction of a second instead of pulling ~290 MB again.
- Steps 4–5 are metadata-only (`#(nop)`), so rebuilding them costs almost nothing. In a real
  app you would put slow steps like `RUN npm ci` *before* copying frequently-changing source
  so they stay cached.

`docker history` confirms the shared vs. new layers:

```text
$ docker history node-demo:1.0
8577470733f0 /bin/sh -c #(nop)  CMD ["node" "index.js"]
a86aa752449c /bin/sh -c #(nop)  EXPOSE 3000
68a8adce91c2 /bin/sh -c #(nop) COPY file:8bf2607c98535ca4…
1963e55af311 /bin/sh -c #(nop) WORKDIR /app
2cf067cfed83 CMD ["node"]

$ docker history node-demo:1.1
598549695560 /bin/sh -c #(nop)  CMD ["node" "index.js"]
0891975eae45 /bin/sh -c #(nop)  EXPOSE 3000
67dbf7f6bac9 /bin/sh -c #(nop) COPY file:8f3187d3eda9af3e…
1963e55af311 /bin/sh -c #(nop) WORKDIR /app
2cf067cfed83 CMD ["node"]
```
