FROM node:26-slim

WORKDIR /app

# Install dependencies first so this layer is cached until package*.json changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Copied files stay owned by root: the app can read its code but not change it
COPY . .

# server.js listens on $PORT (default 4000). Use 8080: ports below 1024
# need root, and the app no longer runs as root.
ENV PORT=8080
EXPOSE 8080

# Run as a dedicated unprivileged user. Not the image's "node" user: its
# uid 1000 is usually the first human account on the host.
RUN groupadd --gid 10002 result \
 && useradd --uid 10002 --gid result --no-create-home --shell /usr/sbin/nologin result
USER result

CMD ["node", "server.js"]
