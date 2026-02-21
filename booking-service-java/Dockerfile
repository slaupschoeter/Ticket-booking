FROM maven:3.8.5-openjdk-17-slim
WORKDIR /app

# Copy the project files into the container
COPY pom.xml .
COPY src ./src

# Expose the Spring Boot port
EXPOSE 8080

# Run the app exactly how the original author intended!
CMD ["mvn", "clean", "package", "exec:java", "-DskipTests"]