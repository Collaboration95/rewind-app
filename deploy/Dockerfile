# syntax=docker/dockerfile:1

FROM node:26.13.1-bookworm-slim@sha256:0042e17d232a87a2cd485be1da7900fca4d10a4ad11b29e9285da1d2e54798c9 AS build

WORKDIR /app
COPY package.json package-lock.json ./
COPY vendor/node-forge ./vendor/node-forge
COPY vendor/braces ./vendor/braces
RUN npm ci --ignore-scripts

COPY tsconfig.server.json ./
COPY server ./server
COPY scripts/runtime-dependencies.mjs ./scripts/runtime-dependencies.mjs
RUN npm run server:build \
  && node scripts/runtime-dependencies.mjs /app /runtime-dependencies

FROM node:26.13.1-alpine3.24@sha256:6bd9ab43c0ec0190ca7b2d193906cb8b7edf6e7f4afa43ddeccd6452710bffb5 AS runtime

ENV NODE_ENV=production \
    REWIND_HOST=0.0.0.0 \
    REWIND_PORT=8787 \
    REWIND_DATA_DIR=/var/lib/rewind \
    REWIND_FFMPEG_BIN=ffmpeg

# Keep the digest-pinned base, then install patched Alpine security packages.
RUN apk upgrade --no-cache \
  && apk add --no-cache ca-certificates 'ffmpeg=8.1.3-r0' \
  && rm -rf /usr/local/lib/node_modules /opt/yarn-v* \
  && rm -f /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack /usr/local/bin/yarn /usr/local/bin/yarnpkg \
  && addgroup -S -g 10001 rewind \
  && adduser -S -D -H -u 10001 -G rewind rewind \
  && mkdir -p /var/lib/rewind \
  && chown -R rewind:rewind /var/lib/rewind

WORKDIR /app
COPY --from=build --chown=rewind:rewind /runtime-dependencies/node_modules ./node_modules
COPY --from=build --chown=rewind:rewind /app/server/dist ./server/dist
COPY --from=build --chown=rewind:rewind /app/server/migrations ./server/migrations
COPY --from=build --chown=rewind:rewind /app/server/certs ./server/certs

USER rewind
EXPOSE 8787

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:8787/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

# Keep runtime-created SQLite, WAL/SHM, and nested media entries inside the
# same private contract that restore.sh enforces: directories 0750, files 0640.
# The exec preserves signals and applies to start, migrate, and reset alike.
ENTRYPOINT ["/bin/sh", "-c", "umask 027; exec node server/dist/cli.js \"$@\"", "rewind-runtime"]
CMD ["start"]
