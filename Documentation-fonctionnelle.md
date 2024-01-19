# Setup

Nous utilisons une base de données Postgresql.

## En local

Dans le fichier application-local.properties, mettre la ligne suivante :
spring.datasource.url=jdbc:postgresql://localhost:5432/MySurvey

## Avec Docker

Dans le fichier application-local.properties, mettre la ligne suivante :
spring.datasource.url=jdbc:postgresql://prodlogicielle-db-1:5432/db

Avec "prodlogicielle" le nom du container généré.

# Exemples d'utilisation