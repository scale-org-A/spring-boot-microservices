FROM eclipse-temurin:21-jdk

COPY target/*.jar app.jar

ENTRYPOINT ["java","-jar","/app.jar"]


# I used jib so this Dockerfile is useless