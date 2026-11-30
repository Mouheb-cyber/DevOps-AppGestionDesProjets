FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN grep -rl "localhost:8080" src | xargs -r sed -i 's#localhost:8080#localhost:8081#g'
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/*/browser /usr/share/nginx/html
EXPOSE 80
