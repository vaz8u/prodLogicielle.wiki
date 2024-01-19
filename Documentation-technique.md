# API REST

Afin de pouvoir générer une documentation de chaque endpoint de l'API REST, nous utilisons Swagger. En local, la documentation est accessible à l'URL "http://localhost:8080/swagger-ui/". Nous avons décidé d'utiliser Swagger car c'est un outil très simple à mettre en place et la documentation est rapide à réaliser à l'aide de simples annotations.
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

Pour la pipeline, nous avons décidé d'utiliser Github Actions. Nous avons fait ce choix car nous avions déjà pu utiliser cet outil pour différents projets. De plus nous avons l'habitude d'utiliser Github pour le versionning de nos projets.
Le workflow est déclenché à chaque push ou merge sur la branche develop afin de fournir une intégration continue pour le projet MySurvey.

Voici les différentes étapes composants notre pipeline :
- tests SonarCloud pour détecter les vulnérabilités dans notre code
- tests lancés automatiquement (tests unitaires, d'intégration, et end to end)
- publication d'un badge de code coverage Jacoco à chaque merge vers la branche develop dans le readme
- tests de mutation pitest
- build et push automatique sur Docker

# Tests
## Tests unitaires
Les tests unitaires sont essentiels, ils garantissent que les unités individuelles de code fonctionnent comme prévu. Dans notre projet Java Spring Boot, nous utilisons le cadre de test **JUnit 5** et **Mockito** pour écrire et exécuter nos tests unitaires.

Nous utilisons **@Mock** pour créer des représentations factices des différentes classes. Nous utilisons ensuite **@InjectMocks** pour injecter ces simulacres dans l’instance que nous testons.

Dans chaque méthode de test, nous définissons le comportement attendu de nos Mocks avec `when(...).thenReturn(...).` Ensuite, nous appelons la méthode que nous testons sur l'instance. Enfin, nous vérifions que les bonnes méthodes ont été appelées sur nos simulacres avec `verify(..., times(...)).method(...).`

Nous avons exclus les classes contenues dans le dossier configurations car ces fichiers ne font pas parti de la logique métier du projet, ainsi que le fichier de lancement de l'application `MySurveyApplication.java` car elle ne fait pas non plus partie de la logique métier, ce n'est que le fichier de démarrage de l'application.
Ainsi les tests sont focalisés sur les méthodes métiers et le % de coverage des tests n'est pas biaisé.

A ce jour, (version 1.0.0), il y a un coverage de 100%.
Le rapport est disponible dans l'onglet [Rapports](https://github.com/vaz8u/prodLogicielle/wiki/Rapports#tests-unitaires).

## Tests e2e

Les tests E2E (End-to-End) jouent un rôle crucial dans la validation du bon fonctionnement global de l'application, en simulant le parcours complet d'un utilisateur à travers l'ensemble du système. Dans notre cas à nous pour le projet, les tests sont conçus pour garantir l'intégrité et les performances de l'API REST.
L'utilisation de Swagger a été très important pour les tests e2e, il nous a permis de créer plus facilement et rapidement les tests, et aussi il nous a permis de vérifier que les tests e2e ont été correctement conçus et testés.

Nous avons donc utilisé JUnit 5 en combinaison de Rest Assured pour automatiser ces tests, qui est conçu pour tester les services REST et simplifie les vérifications des réponses, il offre donc une approche efficace pour les tests e2e.

Chaque fichier de test e2e contient un seul test qui explore toutes les combinaisons possibles des API correspondant, ce qui assure une validation complète de l'ensemble du système pour chaque API.

Suite à des tests, nous avons identifié un problème commun dans les méthodes de mise à jour (update) de SondageService.java ainsi que de CommentaireService.java, ces 2 méthodes utilisaient le même procédé, c'est-à-dire que chaque méthode modifiait l'objet fourni en paramètre sans pour autant prendre en compte les propriétés de l'objet. Nous avons donc modifié ces méthodes pour qu'il prenne en compte la mise à jour des propriétés des objets passés en paramètres.


## Tests d'intégration

Les tests d'intégrations ont été compliqués à réaliser car ils se rapprochent énormément des tests unitaire et des tests e2e dans le cas d'une API REST. Nous avons donc décidé de réaliser des tests uniquement sur les services afin de vérifier le résultats des méthodes.
La différence avec les tests unitaires réalisés est que les résultats des repositories ne sont pas mockés. Nous appliquons alors une annotation `@Transactional` afin que les données ne soient pas persistées dans la base de données et ainsi de ne pas la polluer avec des données de test.

Au cours des tests réalisés, nous avons du modifier la fonction `getById` dans toutes les classes de Service qui implémentaient la fonctionanlité `getById`. Cette méthode utilisait la fonction `getById` du repository. Cependant cette fonction renvoyait une référence d'un Proxy hibernate, ce qui ne nous convenait pas car on ne peut pas tester que l'objet était `null`. Nous avons donc modifié cette méthode par `findById` qui renvoie un `Optional` et ainsi, nous pouvons renvoyer un `null` si l'objet n'est pas trouvé.

Nous avons utilisé JUnit afin de réaliser ces tests. Nous avons décidé de ne pas tester les controlleurs car leur logique de code était trop faible. Ainsi les tests e2e allaient retester les même fonctionalités que si nous avions réalisé des tests d'intégration dessus.

## Tests de Vulnérabilité

# Docker

Le projet contient un fichier Docker ainsi qu'un docker-compose qui crée 2 images docker. La documentation est sur le hub docker.