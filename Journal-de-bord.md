# Introduction

Le projet consiste à documenter et assurer la CICD d'une API Springboot de création de sondage en ligne.

# Planification

## Nos premières réflexions sur la planification du projet.

Une des spécifications du cahier des charges était de réaliser des tests unitaires, d'intégration, et e2e. Une des premières interrogations à laquelle nous avons dû répondre était l'ordre et la manière de réaliser ces tests.
Nous avons pris la décision de réaliser tous les tests unitaires, puis tous les tests d'intégration, puis tous les tests e2e. Nous avons choisi cette procédure car cela permet de s'assurer que nous réalisons des tests d'intégration (qui peuvent tester plusieurs méthodes) sur des méthodes déjà testées unitairement.

## Quels défis avons nous anticipés ?

Une des spécifications du cahier des charges était de déployer publiquement l'API. Nous avions initialement prévu de déployer publiquement l'API en utilisant la plateforme Heroku. Cependant, depuis le 28 novembre 2022 les offres gratuites de la plateforme n'existe plus. Il nous faut donc trouver une alternative gratuite.

## Comment avons-nous décidé de structurer notre documentation ?

Nous avons décidé d'utiliser le wiki Github pour réaliser notre documentation. En effet, étant donné que nous utilisons Github pour le versioning de fichiers et Github Actions pour la pipeline, centraliser la documentation dans le wiki permet d'avoir tout ce qui est relatif au projet directement dans Github. Cela présente l'avantage de pouvoir trouver facilement la documentation et permet également une intégration possible avec Github Actions. Par exemple il est possible d'afficher des badges de coverage mis à jour automatiquement par le workflow Github Actions, directement dans les pages du wiki.

# Collaboration et Communication

Afin de pouvoir collaborer efficacement pendant le développement de ce projet nous avons décidé d'utiliser Github avec ses fonctionnalités d'issues, de branches, de pull requests, de reviews,... Cela nous a permis au début du projet de découper toutes les spécifications du cahier des charges en différentes issues. Une fois ceci fait, il nous est aisé de nous répartir les tâches et créer une branche pour chaque issue dans le but de pouvoir travailler en parallèle efficacement.

# Réalisations
- Création d'un repository github (branche main et develop)
- Mise en place d'une pipeline Github Actions avec Sonarcloud
- Sonarlint sur les IDE des développeurs
- Créations des tests unitaires
- Documentation de l'API grâce à Swagger
- Code coverage avec Jacoco (intégré dans la pipeline) : 80% de code coverage requis
- Affichage automatique d'un badge dans le Readme indiquant le code coverage
- Lecture des rapports de tests de Jacoco & Pitest avec les Github Pages
- Utilisation de pitest pour gérer les mutations de code
- Utilisation de Docker
  - Déploiement des images de la base de données et du projet sur un hub docker

# Perspectives

- Création de tests d'intégration
- Création de tests e2e
- Déploiement public : 
Pour faire un déploiement public, notre première solution à été d'utiliser Microsoft Azure, mais après avoir essayé différentes solutions possibles avec cet outil, nous avons conclus qu'il n'est pas possible de le faire gratuitement.
