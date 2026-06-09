FROM maven:3.9.11-eclipse-temurin-25-alpine AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -DskipTests clean package

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app

COPY --from=build /app/target/innkeeper*.jar /app/innkeeper.jar

EXPOSE 4181
CMD ["java","-jar","/app/innkeeper.jar"]