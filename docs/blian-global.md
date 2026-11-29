# Bilan global du projet

## Ce que j'ai appris

Au début du projet, je pensais surtout demander à l'agent de réaliser une fonctionnalité,
puis vérifier que le résultat s'affichait correctement. Au fil des semaines, j'ai appris
qu'un projet ne se limite pas à écrire du code : il faut comprendre son organisation,
formuler précisément le besoin, vérifier les règles métier et s'assurer que les
changements n'abîment pas ce qui fonctionnait déjà.

Le projet Gesta m'a d'abord permis de mieux comprendre comment une application web est
organisée. Le frontend en React et TypeScript communique avec une API Express, qui accède
à une base SQLite. J'ai appris l'intérêt de séparer les responsabilités : les contrôleurs
gèrent les requêtes HTTP, les services portent les règles métier, les repositories
contiennent les requêtes SQL et les mappers transforment les données entre les couches.
Cette organisation rend le code plus lisible et facilite les tests. La documentation
[d'architecture](architecture.md) m'a aidé à comprendre ces liens.

J'ai aussi mieux compris que les règles importantes doivent être vérifiées côté serveur.
Par exemple, une page peut masquer une action à un utilisateur, mais l'API doit quand
même contrôler ses droits. Pour les candidatures, il fallait notamment vérifier le rôle
de l'utilisateur, la visibilité de l'offre et les transitions de statut. J'ai appris à
considérer les cas de refus et les situations limites comme faisant partie de la
fonctionnalité, et pas comme des détails à traiter plus tard. Le bilan de la
[semaine 2](semaine-2/semaine-2.md) décrit ces parcours.

Le travail sur la recherche d'offres m'a appris à préciser le comportement attendu avec
des exemples concrets : recherche sans tenir compte de la casse, espaces autour du texte,
combinaison avec un filtre de période et absence de résultat. J'ai compris qu'un message
adapté et une liste vide correctement filtrée font eux aussi partie du résultat attendu.
Les [bilans des semaines 4 et 5](semaine-4/semaine-4.md) et
[semaine 5](semaine-5/semaine-5.md) montrent comment ces critères ont été vérifiés.

J'ai également appris à mieux tester une application. Les tests backend vérifient les
réponses de l'API et les règles métier, tandis que les tests frontend vérifient ce que
l'utilisateur voit et les actions qu'il peut effectuer. Les tests Playwright couvrent un
parcours complet dans le navigateur. La vérification d'une mutation temporaire m'a
montré qu'un test utile doit échouer quand le comportement attendu est réellement cassé,
puis réussir une fois le code correct. J'ai ainsi mieux compris l'intérêt des tests de
régression et d'une validation complète avec lint, vérification TypeScript, tests et
build.

Enfin, j'ai appris à mieux travailler avec un agent de programmation. Une demande
précise, qui indique le résultat attendu et les limites à respecter, donne un résultat
plus fiable. Il reste nécessaire de lire les changements, de vérifier les hypothèses et
d'exécuter les tests : l'agent aide à avancer, mais ne remplace ni la compréhension du
projet ni la validation du travail.

## Ce que j'aurais aimé apprendre davantage

Le projet m'a aussi montré plusieurs sujets que j'aimerais approfondir :

- **L'authentification réelle** : le mode de connexion actuel est une démonstration
  locale. J'aurais aimé apprendre à mettre en place un parcours complet de connexion
  réelle, par exemple avec un lien envoyé par courriel, et à mieux comprendre la gestion
  sécurisée des sessions.
- **Le cycle de vie complet d'un stage** : la candidature est présente, mais la sélection
  d'un candidat, la création du stage et son suivi jusqu'à sa validation ne sont pas
  couverts par les parcours décrits dans le projet.
- **La mise en production** : j'aurais aimé approfondir le déploiement, la configuration
  des environnements, les secrets, la supervision et la façon dont les tests sont lancés
  automatiquement lors des changements.
- **L'accessibilité et l'expérience utilisateur** : les tests vérifient plusieurs
  comportements visibles, mais j'aurais aimé mener une vérification plus complète de la
  navigation au clavier, des lecteurs d'écran et de l'ergonomie avec de vrais utilisateurs.
- **Les outils d'analyse d'architecture** : l'idée d'un senseur pour repérer les
  dépendances qui ne respectent pas les couches a été étudiée, mais pas mise en œuvre.
  J'aurais aimé apprendre à construire ce type de contrôle automatique.

Ces sujets ne remettent pas en cause les apprentissages réalisés. Ils constituent plutôt
des pistes pour continuer à progresser après le projet.

## Conclusion

Dans l'ensemble, ce projet m'a fait passer d'une utilisation assez simple de l'agent à
une démarche plus complète : comprendre le besoin, repérer les couches concernées,
définir des critères vérifiables, tester les cas positifs et négatifs, puis contrôler le
résultat. J'en retiens surtout qu'une fonctionnalité est réussie quand elle répond au
besoin, respecte les règles d'accès, reste compréhensible pour les autres développeurs
et peut être vérifiée de façon reproductible.
