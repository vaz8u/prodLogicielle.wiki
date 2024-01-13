# API REST

Afin de pouvoir générer une documentation de chaque endpoint de l'API REST, nous utilisons Swagger. En local, la documentation est accessible à l'URL "http://localhost:8080/swagger-ui/".
<details>
<summary>Interface Swagger</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/a44e9569-95f2-4bd1-a330-c3e709f18de2" width="75%">
<p>
</details>
<details>
<summary>API Commentaire</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/eb9fdd31-c8d9-445e-8f12-d8f24a8d4a52" width="75%">
<p>
</details>
<details>
<summary>API DateSondage</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/7412c3c5-4115-4d0f-856a-3ecc9736f388" width="75%">
<p>
</details>
<details>
<summary>API Participant</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/619ad8b2-b4c0-4f3a-ac71-cfdc80641deb" width="75%">
<p>
</details>
<details>
<summary>API Sondage</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/08be223c-b28e-4066-b20e-5d7bedcbd3c5" width="75%">
<p>
</details>
<details>
<summary>DTOs</summary>
<p align="center">
  <img src="https://github.com/vaz8u/prodLogicielle/assets/59067368/3f3635c4-b3a9-4c9d-a04c-37aad992529f" width="50%">
<p>
</details>

# Pipeline

Pour la pipeline, nous avons décidé d'utiliser Github Actions. Nous utilisons SonarCloud pour vérfier automatiquement notre code. Afin de récupérer les informations de coverage, la pipeline récupère un rapport généré automatiquement par Jacoco à chaque push. La quality gate ne passe que si 80% du code total de l'application est couvert par les tests.

## Vue d'ensemble
Cette documentation décrit le pipeline GitHub Actions pour le projet MySurvey. Le pipeline est responsable de la création, des tests et de l'analyse du projet à l'aide de Maven et SonarCloud.

## Structure
Le pipeline est défini dans le fichier .github/workflows/build.yml et comprend les tâches suivantes :
### "Build and analyze"
**Description** : Ce travail est responsable de la construction du projet, de l'exécution des tests et de l'analyse de la qualité du code à l'aide de SonarCloud.

**Déclencheur** : déclenché à chaque poussée vers la branche principale et sur les demandes d'extraction (ouvertes, synchronisées ou rouvertes).
    
**Pas**:
* Consultez le code source.
* Configurez le kit de développement Java (JDK) version 21.
* Mettez en cache les packages SonarCloud pour optimiser les exécutions ultérieures.
* Mettez en cache les packages Maven en fonction des modifications apportées au fichier pom.xml.
* Construisez le projet en utilisant Maven.
* Exécutez l’analyse SonarCloud.

## Integration SonarCloud
Le pipeline comprend le SonarCloud Scanner pour Maven. L'analyse fournit des informations sur la qualité du code, identifie les problèmes et mesure la couverture des tests.

## Github Actions Workflow
Le workflow est déclenché automatiquement sur les événements pertinents et fournit une intégration continue pour le projet MySurvey.

