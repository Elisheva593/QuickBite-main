FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package*.json ./
RUN apk add --no-cache libstdc++ python3 make g++ \
    && npm_config_nodedir=/usr/local npm_config_build_from_source=true npm ci --omit=dev

FROM node:22-alpine

WORKDIR /app

RUN apk add --no-cache libstdc++ \
    && mkdir -p /app/uploads \
    && chown node:node /app/uploads

COPY --from=dependencies --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package*.json ./

COPY --chown=node:node . .

USER node
EXPOSE 4000

CMD ["node", "server.js"]
