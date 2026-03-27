FROM node:22-alpine AS base

WORKDIR /app

FROM base AS deps

RUN yarn config set cache-folder /app/.yarn-cache

RUN --mount=type=bind,source=package.json,target=package.json \
	--mount=type=bind,source=yarn.lock,target=yarn.lock \
	--mount=type=cache,target=/app/.yarn-cache \
	yarn install --frozen-lockfile

FROM base AS builder

COPY --from=deps /app/node_modules ./node_modules

COPY . .

RUN yarn build

FROM base AS runner

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

EXPOSE 3000

USER nextjs

CMD ["node", "server.js"]