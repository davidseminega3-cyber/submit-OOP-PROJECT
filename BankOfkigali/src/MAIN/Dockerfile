# Use a base image with Java installed
FROM eclipse-temurin:17-jre-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy the JAR file into the container
# Update the first path if your JAR is in a folder like /target
COPY target/your-app-name.jar /app/app.jar

# Command to run the application
ENTRYPOINT ["java", "-jar", "app.jar"]