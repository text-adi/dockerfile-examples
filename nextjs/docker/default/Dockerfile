FROM node:22-alpine

WORKDIR /app

COPY . .

RUN yarn install --frozen-lockfile && \
    yarn build

EXPOSE 3000

CMD ["yarn", "start"]
