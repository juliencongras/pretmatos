//FROM node:latest
FROM node:26-alpine

WORKDIR /app

COPY . .

RUN npm install

ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION \
    PORT=3000 \
    DATA_FILE=/app/data/tasks.json
EXPOSE 3000

CMD npm start
