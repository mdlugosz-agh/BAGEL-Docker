# syntax=docker/dockerfile:1
# BAGEL - ROS 2 bag viewer. The source is cloned from git at build time.

ARG NODE_VERSION

# --- Stage 1: fetch sources -------------------------------------------------
FROM node:${NODE_VERSION}-slim AS source
RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ARG BAGEL_REPO_URL
# Optional branch or tag; empty = the repository's default branch.
ARG BAGEL_REPO_REF=""
RUN test -n "${BAGEL_REPO_URL}" || { echo "BAGEL_REPO_URL is not set (see docker/.env)" >&2; exit 1; } \
    && git clone --depth 1 ${BAGEL_REPO_REF:+--branch "${BAGEL_REPO_REF}"} "${BAGEL_REPO_URL}" /src \
    && rm -rf /src/.git

# --- Stage 2: runtime ---------------------------------------------------------
FROM node:${NODE_VERSION}-slim

# pnpm is required (npm would break the lockfile); version is overridable.
ARG PNPM_VERSION
RUN npm install -g pnpm@${PNPM_VERSION}

WORKDIR /app

# Install dependencies first so this layer is cached until the lockfile changes.
COPY --from=source /src/package.json /src/pnpm-lock.yaml /src/pnpm-workspace.yaml ./
RUN --mount=type=cache,id=pnpm-store,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile

COPY --from=source /src/ ./

# Optionally regenerate the bundled sample bag (REGENERATE_SAMPLE_BAG=true).
ARG REGENERATE_SAMPLE_BAG
RUN if [ "$REGENERATE_SAMPLE_BAG" = "true" ]; then node scripts/build-sample-bag.mjs; fi

# The listening port is not set here: docker-compose passes BAGEL_PORT (from docker/.env)
# at runtime, so changing it does not require rebuilding the image.

HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:'+process.env.BAGEL_PORT).then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

# Same as `pnpm dev` from the README, bound to all interfaces so the port can be published.
CMD ["sh", "-c", "exec pnpm dev --host 0.0.0.0 --port ${BAGEL_PORT} --strictPort"]
