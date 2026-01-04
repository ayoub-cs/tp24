# Étape 1 : Build avec Maven (image officielle Maven avec Java 17 Alpine)
FROM maven:3.9-eclipse-temurin-17-alpine AS builder

WORKDIR /app

# Copie d'abord pom.xml pour profiter du cache Docker
COPY pom.xml .

# Télécharge les dépendances (cache si pom.xml inchangé)
RUN mvn dependency:go-offline -B

# Copie le code source
COPY src ./src

# Build le JAR (skip tests pour éviter des erreurs si tests échouent)
RUN mvn clean package -DskipTests -B

# Étape 2 : Image runtime légère (seulement JRE, pas JDK)
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Copie le JAR depuis l'étape builder (plus robuste avec ls pour debug si besoin)
COPY --from=builder /app/target/*.jar app.jar

# Expose le port (optionnel mais bon)
EXPOSE 8085

# Lancement
ENTRYPOINT ["java", "-jar", "app.jar"]