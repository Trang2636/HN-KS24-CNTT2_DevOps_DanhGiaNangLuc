FROM ubuntu:latest
LABEL authors="TRANG"

ENTRYPOINT ["top", "-b"]
FROM gradle:8.10-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S app && adduser -S app -G app

COPY --from=build --chown=app:app /src/build/libs/shoplite.jar /app/shoplite.jar

USER app

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
