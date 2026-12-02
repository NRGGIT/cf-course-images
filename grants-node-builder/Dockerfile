FROM docker.io/library/node:24-alpine
WORKDIR /app
COPY . .
RUN npm ci --no-audit --no-fund --fetch-retries=2 --fetch-timeout=90000 \
 && rm -rf node_modules packages src-app package.json package-lock.json Dockerfile
