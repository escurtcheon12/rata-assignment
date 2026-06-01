FROM node:22-alpine
RUN npm install -g pnpm@11

WORKDIR /app
COPY package.json pnpm-workspace.yaml .npmrc pnpm-lock.yaml ./

RUN pnpm install --frozen-lockfile --registry=https://registry.npmjs.org/
COPY auth-service/ /app/auth-service/

RUN cd /app/auth-service && pnpm --filter auth-service exec prisma generate
RUN rm -rf dist && rm -f *.tsbuildinfo tsconfig*.tsbuildinfo
RUN cd /app/auth-service && pnpm --filter auth-service run build

EXPOSE 3001
CMD ["node", "auth-service/dist/src/main"]
