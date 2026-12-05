FROM docker.io/library/eclipse-temurin:21-jdk as build

COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .

RUN ./mvnw -B dependency:go-offline                          

COPY src src

RUN ./mvnw -B package                                        

FROM docker.io/library/eclipse-temurin:21-jdk

COPY --from=build target/policy-management-backend-0.0.2-SNAPSHOT.jar .

EXPOSE 8090
EXPOSE 61613
EXPOSE 61616

ENTRYPOINT ["java", "-jar", "policy-management-backend-0.0.2-SNAPSHOT.jar"]
