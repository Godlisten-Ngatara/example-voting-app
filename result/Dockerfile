FROM node:26-slim

WORKDIR /app

# Install dependencies first so this layer is cached until package*.json changes
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY . .

# server.js listens on $PORT (default 4000); use 80 to match the vote service
ENV PORT=80
EXPOSE 80

CMD ["node", "server.js"]
