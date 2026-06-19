# ShipAPI — Docker Log

## App Analysis

**Start script:**

```json
"start": "node src/server.js"
```

**Port:**

The application reads:

```js
const PORT = process.env.PORT || 3000;
```

The default port is **3000**, so the Dockerfile exposes port 3000.

**Prisma dependency:**

Yes. The application uses Prisma and includes both `@prisma/client` and `prisma` packages. Because Prisma Client is generated from `schema.prisma`, the Dockerfile must execute:

```bash
npx prisma generate
```

during the image build process before the application starts.

**Environment variables needed:**

* DATABASE_URL
* JWT_SECRET
* PORT (optional, defaults to 3000)

---

## Build Log

**Command:**

```bash
docker build -t shipapi-backend .
```

**Build output (trimmed):**

```text
[1/7] FROM node:20-alpine
[2/7] WORKDIR /app
[3/7] COPY package*.json ./
[4/7] RUN npm ci --only=production
[5/7] COPY prisma ./prisma/
[6/7] RUN npx prisma generate
[7/7] COPY . .

Successfully built <image-id>
Successfully tagged shipapi-backend:latest
```

### Layer Caching Evidence

After making a small source-code change and rebuilding:

```bash
docker build -t shipapi-backend .
```

Output:

```text
=> CACHED [2/7] WORKDIR /app
=> CACHED [3/7] COPY package*.json ./
=> CACHED [4/7] RUN npm ci --only=production
```

This demonstrates Docker layer caching. Since `package.json` did not change, Docker reused the dependency installation layer instead of reinstalling all packages.

---

## Run and Health Check

**Run command:**

```bash
docker run \
  --env-file .env \
  -p 3000:3000 \
  --name shipapi \
  -d \
  shipapi-backend
```

**docker ps output:**

```text
CONTAINER ID   IMAGE             COMMAND                  STATUS
xxxxxxxxxxxx   shipapi-backend   "node src/server.js"     Up
```

**curl http://localhost:3000/health response:**

```json
{
  "status": "ok",
  "timestamp": "2026-06-19T00:00:00.000Z"
}
```

**HTTP Status:**

```text
200 OK
```

---

## Observations

Docker layer caching significantly reduces build times. By copying `package.json` and `package-lock.json` before copying the rest of the source code, Docker can reuse the dependency installation layer whenever application code changes but dependencies remain the same. If `COPY . .` were placed before `RUN npm ci`, every source code modification would invalidate the cache and force a complete dependency reinstall during every build.

The `--env-file .env` option injects environment variables at container runtime rather than embedding them into the image. This protects sensitive values such as `DATABASE_URL` and `JWT_SECRET` from being stored inside the Docker image or committed to version control. It also allows the same image to be deployed across development, staging, and production environments using different configuration values.
