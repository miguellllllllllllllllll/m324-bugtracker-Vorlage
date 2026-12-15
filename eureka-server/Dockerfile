FROM eclipse-temurin:17-jre

WORKDIR /app

RUN groupadd --system spring \
    && useradd --system --gid spring spring

COPY --chown=spring:spring target/*.jar app.jar

USER spring

EXPOSE 8761

ENTRYPOINT ["java", "-jar", "app.jar"]
