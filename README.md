# TP 28 · Analyse Maven avec SonarQube

[Consignes du professeur](https://mliaedu.toubkalit.com/student/courses/7/labs/272)

## SonarQube en local

![Connexion à SonarQube](captures/01-connexion.png)

SonarQube Community LTS tourne avec Podman sur `localhost:9000`. Les trois volumes conservent les données, les journaux et les extensions.

## Création du projet

![Choix de la création manuelle](captures/02-creation-manuelle.png)

Le projet est créé manuellement.

![Nom et clé du projet](captures/03-student-class.png)

Le nom et la clé du projet sont `Student_class`. Le code analysé est celui du [TP 6 Spring Boot et Swagger](https://github.com/KOSYSH/TP6_Spring_Boot_et_Swagger).

## Analyse locale

![Choix de l’analyse locale](captures/04-analyse-locale.png)

L’option **Locally** lance l’assistant pour analyser le projet depuis la machine.

![Formulaire de génération du jeton](captures/05-jeton-projet.png)

Un jeton limité au projet et valable 30 jours a été généré pour le scanner Maven.

![Vérification et analyse Maven](captures/06-analyse-maven.png)

Maven a exécuté les 5 tests sans échec et SonarQube a accepté le rapport.

## Résultats

![Résultat du Quality Gate](captures/07-quality-gate.png)

Le **Quality Gate** est passé. SonarQube indique 0 bug, 0 vulnérabilité et 0 % de couverture mesurée. Le projet ne transmet pas de rapport de couverture au scanner.

![Liste des problèmes relevés](captures/08-issues.png)

Les trois problèmes signalés concernent la maintenabilité. Deux sont liés aux types génériques et un à un constructeur vide.

![Vérification des points sensibles](captures/09-security-hotspots.png)

Aucun point sensible de sécurité n’est en attente de revue.
