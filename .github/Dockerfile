# Build Next.js (front treasury/banking). Vit dans .github/ pour SURVIVRE au miroir upstream
# (le miroir resynchronise tout SAUF .github/). Contexte de build = racine du dépôt.
# Aucune clé au build : le front appelle son BFF same-origin (/api/kernel), et le BFF lit les
# secrets (KERNEL_CLIENT_ID/API_KEY, SESSION_SECRET) dans l'ENV RUNTIME du conteneur (cf. compose).
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --no-audit --no-fund
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:22-alpine AS run
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package.json ./package.json
COPY --from=build /app/next.config.ts ./next.config.ts
EXPOSE 3000
CMD ["npm","run","start","--","-p","3000","-H","0.0.0.0"]
