FROM node:22-alpine

ENV NODE_ENV=production
WORKDIR /app

COPY package*.json ./
RUN apk add --no-cache libstdc++ \
    && apk add --no-cache --virtual .build-deps python3 make g++ \
    && npm_config_nodedir=/usr/local npm_config_build_from_source=true npm ci --omit=dev \
    && apk del .build-deps

COPY --chown=node:node . .

USER node
EXPOSE 4000

CMD ["node", "server.js"]
