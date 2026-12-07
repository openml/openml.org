FROM node:22.11.0-slim AS build
ARG environment=.dev

COPY ./server/src/client/app/package.json /app/server/src/client/app/package.json
RUN npm install --prefix /app/server/src/client/app
COPY ./server/src/client/app /app/server/src/client/app
COPY ./.env /app/.env
RUN /app/server/src/client/app/node_modules/.bin/env-cmd -f /app/.env npm run build --prefix /app/server/src/client/app


FROM python:3.11-slim-bookworm

RUN apt update && apt upgrade -y
RUN python -m pip install --upgrade pip

COPY ./requirements.txt /app/requirements.txt
WORKDIR /app
RUN python -m pip install -r requirements.txt
COPY . /app

RUN useradd --create-home unprivileged-user
ENV OPENML_PASSKEY_ENABLED=false

COPY --from=build /app/server/src/client/app/build /app/server/src/client/app/build

EXPOSE 5000
ENTRYPOINT ["sh", "docker/entrypoint.sh"]
