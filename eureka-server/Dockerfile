FROM eclipse-temurin:17-jre

WORKDIR /app

# Create a dedicated non-root user
RUN groupadd -r spring && useradd -r -g spring spring

# Copy application JAR
COPY --chown=spring:spring target/*.jar app.jar

# Switch to non-root user
USER spring:spring

EXPOSE 8761

ENTRYPOINT ["java", "-jar", "app.jar"]