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

FROM gcr.io/distroless/nodejs22-debian13:nonroot AS runner

USER nonroot

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
ENV HOSTNAME "0.0.0.0"

# параметр не обов'язковий, так як по дефолту використовується nonroot користувач

CMD ["server.js"]