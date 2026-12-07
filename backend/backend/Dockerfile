
# Stage 1: Build application
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

RUN chmod +x mvnw && ./mvnw -DskipTests clean package

# Stage 2: Run application
FROM eclipse-temurin:21-jre

WORKDIR /app

# Import TiDB CA certificate into Java truststore
COPY CERTS/isrgrootx1.pem /tmp/isrgrootx1.pem

RUN keytool -importcert -noprompt \
    -alias tidb-ca \
    -file /tmp/isrgrootx1.pem \
    -cacerts \
    -storepass changeit

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["sh", "-c", "java -Dserver.port=${PORT:-8080} -jar app.jar"]
