FROM openjdk:21-jdk-slim
LABEL authors="DELL"

COPY target/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]