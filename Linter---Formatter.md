Nous utilisons SonarCloud pour vérifier automatiquement notre code. Cette documentation décrit le pipeline GitHub Actions pour le projet MySurvey. Le pipeline est responsable de la création, des tests et de l'analyse du projet à l'aide de Maven et SonarCloud.

# Pipeline

Pour la pipeline, nous avons décidé d'utiliser Github Actions. Afin de récupérer les informations de coverage, la pipeline récupère un rapport généré automatiquement par Jacoco à chaque push. La quality gate ne passe que si 80% du code total de l'application est couvert par les tests.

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

## Formateur de code
Nous avons décidé de tous travailler sur Intellij Idea pour plus de simplicité. Nous avons créé un fichier .editorConfig qui permet de fromatter le code du projet selon un standard définit par ce fichier. Ce formattage de code est réalisé manuellement et nous avions commencé à regarder pour intégrer une pipeline github actions afin de formatter ce code automatiquement. ([https://github.com/marketplace/actions/editorconfig-action](https://github.com/marketplace/actions/editorconfig-action)) 
