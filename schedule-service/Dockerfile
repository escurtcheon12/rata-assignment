FROM node:22-alpine
RUN npm install -g pnpm@11

WORKDIR /app
COPY package.json pnpm-workspace.yaml .npmrc pnpm-lock.yaml ./

RUN pnpm install --frozen-lockfile --registry=https://registry.npmjs.org/
COPY schedule-service/ /app/schedule-service/

RUN cd /app/schedule-service && pnpm --filter schedule-service exec prisma generate
RUN rm -rf dist && rm -f *.tsbuildinfo tsconfig*.tsbuildinfo
RUN cd /app/schedule-service && pnpm --filter schedule-service run build

EXPOSE 3001
CMD ["node", "schedule-service/dist/src/main"]
