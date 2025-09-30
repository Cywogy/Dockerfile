# Bun application (JS/TS)

ARG BUN_IMAGE=oven/bun:1.1.45-alpine
# ---------------- Deps ---------------- #
FROM ${BUN_IMAGE} AS deps
WORKDIR /app

ENV CI=true HUSKY=0
COPY package.json bun.lockb ./
RUN --mount=type=cache,target=/root/.bun \
    --mount=type=cache,target=/root/.cache \
    bun install --ci

# ---------------- Build ---------------- #
FROM deps AS builder
WORKDIR /app

# ARG VITE_BACKEND=https://demo.com     # optional
# ARG VITE_DEMO_PLATFORM=false          # optional

# ENV VITE_BACKEND=$VITE_BACKEND        # optional
# ENV VITE_DEMO=$VITE_DEMO              # optional

COPY . .
RUN bun run build

# ---------------- Prod deps ---------------- #
FROM ${BUN_IMAGE} AS deps-prod
WORKDIR /app
COPY --from=deps /app/package.json ./package.json
COPY --from=deps /app/bun.lockb ./bun.lockb
ENV CI=true NODE_ENV=production
RUN --mount=type=cache,target=/root/.bun \
    --mount=type=cache,target=/root/.cache \
    bun install --ci --production

# ---------------- Runtime ---------------- #
FROM ${BUN_IMAGE} AS runner
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=deps-prod /app/node_modules ./node_modules
COPY --from=deps-prod /app/package.json ./package.json
COPY --from=deps-prod /app/bun.lockb ./bun.lockb
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/hono-entry.node.ts ./hono-entry.node.ts
COPY --from=builder /app/hono-entry.ts ./hono-entry.ts
COPY --from=builder /app/server ./server

ENV NODE_ENV=production
USER appuser
EXPOSE 3000

CMD ["bun", "run", "start"]
