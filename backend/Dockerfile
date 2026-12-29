FROM node:20-slim

# Install OpenSSL — required by Prisma on Debian slim
RUN apt-get update -y && apt-get install -y openssl ca-certificates && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Placeholder URLs so `prisma generate` never requires real secrets at build time
ENV DATABASE_URL="postgresql://build:build@localhost:5432/build"
ENV DIRECT_URL="postgresql://build:build@localhost:5432/build"

# Copy package files and prisma schema first (better layer caching)
COPY package*.json ./
COPY prisma ./prisma/

# Install dependencies and generate Prisma client
RUN npm ci || npm install
RUN npx prisma generate

# Copy the rest of the source code
COPY . .

EXPOSE 4000

# At runtime: run migrations then start server (real env vars come from Railway)
CMD ["sh", "-c", "npx prisma migrate deploy && node server.js"]
