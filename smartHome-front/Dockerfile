# Stage 1: Build with Node
FROM node:14.15.0-alpine AS builder
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build --prod  # --prod pour une build optimisée

# Stage 2: Serve with Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/smart-home /usr/share/nginx/html
