FROM node:20-alpine AS build

WORKDIR /app

RUN apk add python3 build-base && corepack enable && corepack prepare pnpm@latest --activate

COPY package.json pnpm-lock.yaml pnpmfile.docker.cjs ./
RUN pnpm install --pnpmfile=./pnpmfile.docker.cjs
COPY . .
RUN pnpm install && pnpm build

FROM nginx:1.27-alpine

WORKDIR /usr/share/nginx/html

RUN apk add --no-cache bash
RUN apk update && apk upgrade libx11 nghttp2 openssl tiff curl busybox

COPY --from=build /app/dist .
COPY ./nginx/nginx.conf /etc/nginx/conf.d/default.conf
COPY ./nginx/gzip.conf /etc/nginx/conf.d/gzip.conf
COPY ./.env.sh ./.env.sh

# Fix line endings (remove Windows CRLF) and make executable
RUN sed -i 's/\r$//' ./.env.sh && \
    chmod +x ./.env.sh

# Verify
RUN ls -la ./.env.sh && head -1 ./.env.sh

EXPOSE 80

# ENTRYPOINT ["/bin/bash", "-c", "cat > /usr/share/nginx/html/env-config.js << 'EOF'\nwindow.APP_ENV = \"${APP_ENV:-production}\";\nwindow.API_URL = \"${API_URL:-http://localhost:3000}\";\nwindow.LAGO_DOMAIN = \"${LAGO_DOMAIN:-}\";\nwindow.LAGO_OAUTH_PROXY_URL = \"${LAGO_OAUTH_PROXY_URL:-https://proxy.getlago.com}\";\nwindow.LAGO_DISABLE_SIGNUP = \"${LAGO_DISABLE_SIGNUP:-false}\";\nwindow.NANGO_PUBLIC_KEY = \"${NANGO_PUBLIC_KEY:-}\";\nwindow.SENTRY_DSN = \"${SENTRY_DSN:-}\";\nwindow.LAGO_DISABLE_PDF_GENERATION = \"${LAGO_DISABLE_PDF_GENERATION:-false}\";\nEOF\nnginx -g \"daemon off;\""]
ENTRYPOINT ["/bin/bash", "-c", "./.env.sh && nginx -g \"daemon off;\""]