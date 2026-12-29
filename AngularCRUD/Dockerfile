# Stage 1: Build Angular application
FROM node:22-alpine AS build

WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy application source code
COPY . .

# Build Angular application
RUN npm run build

# Stage 2: Nginx
FROM nginx:alpine

COPY --from=build /app/dist/angular-crud /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
