# Bilan de la web app réalisée

_[Etes-vous arrivés au bout du projet?  Chacune des phases a-t-elle été correctement menée à bien?  Le client est-il content?  Et vous? Que faudrait-il ajouter ? ]_

Nous considérons le projet comme abouti. Cependant il faut prendre en compte que l'effectif de notre équipe est passé de 4 à 3 en cours de route, par conséquent nous avons dû faire l'impasse sur une série de fonctionnalités. Ces fonctionnalités ont été choisies de telle manière à ce que cela n'entache pas l'objectif principal du site.

# Points forts du projet

_[Eléments que vous souhaitez mettre en avant pour l'évaluation : réalisation particulièrement qualitative, dépassements, bonus originaux, ... ]_



## Global 




## Etudiant 1 LUCAS PIRONET

Le déploiement avec un reverse proxy nginx https. Le concept de reverse proxy ayant beaucoup été évoqué en cours d'admin, mais jamais appliqué, il nous semble que c'est quelque chose d'intéressant à valoriser.

## Etudiant 2

Le fait que le projet soit un projet réel qui va être utiliser par le client pour son affaire (ma mère et son futur cabinet de réflexologie plantaire) nous donne un aspect de ce que des clients réel peuvent demander et comment fonctionner avec eux, ce qui est un apprentissage plutôt intéressant dans notre domaine.

## Etudiant 3

# Bilan de la Collaboration

[Quelles conclusions tirez-vous de cette collaboration au niveau des interactions, des outils, du temps?  Que changeriez vous une prochaine fois pour améliorer ça? Proposez des pistes/mesures **concrètes**. ]
## Bilan de l'organisation du groupe

## Bilan de l'utilisation de Git

## Bilan de l'utilisation du gestionnaire de tâches

# Temps consacré au projet 

[Tableau à adapter à votre projet sur base de vos timesheets]

| Type de tâche | Lucas Pironet | Etudiant 2 | Etudiant 3 | 
|---------------|------------|------------|----------- |
| Apprentissage |      23h   | 35 h       | 31 h       |
| Rédaction US  |      10h   | 10 h       | 12 h       |
| Implem US     |      50h   | 20 h       | 36.3 h     |
| Tâche techn.  |      --    | 30 h       | 20 h       |
| Wiki          |      20h   | 5h         | 6 h        |
| Autres           |      17h   | ...        | ...        |
| **Total**     |   **110h** |**130h**    | 111.3 h    |

_[+ analyse réflexive : Avez-vous respecté le temps alloué?  Cela vous a t'il permis de réaliser l'entièreté du projet? Le travail a-t'il été équilibré entre vous?  ]_

Au total __ taches techniques ont été implémentées sur un total de __ commits.

# Bilan global de la réalisation

## Historique des fonctionnalités

1e étape: mise en place du backend (création d'une page de test démontrant la connexion avec la DB)

2e étape: mise en place frontend (création d'une page de test, indépendant du backend, permettant de s'approprier react)

3e étape: création des endpoints niveau backend

4e étape: mise en place de l'API (premiers liens entre frontend et backend)

5e étape: finalisation d'un premier MVP

6e étape: peaufinage de la première apparence du site et en parallèle mise au point d'une structure facile a exploiter pour l'API

7e étape: Réalisation des US perso
* Prise de rendez-vous
* Calendrier
* Témoignages

8e étape: Réalisation des US restantes
* Accès administrateur
* Page d'information
* Onglet anamnèses

9e étape: mise en place de la sécurité (token JWT)

10e étape: déploiement et https


## Historique de conception

_[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]_

Une majeure évolution conceptuelle du projet est le relatif abandon de bootstrap. Suite a de nombreux conflits causé par le format automatique donné par bootstrap studio, son utilisation avec réact nous a posé trop de soucis pour un gain éventuel trop faible. La structure du html/css fut donc revue.
(peut-être plus d'explication par Antoine?)

## Bugs résiduels / dette technique

Toutes les erreurs ne sont pas bien traitées, ce qui fait que dans certaines situations, une mauvaise requête peut faire crasher le backend/frontend.

_[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées. A refaire, comment améliorer l'application ?]_


# Bilans individuels

_[Les bilans individuels sont à soumettre sur le devoir correspondant sur le Moodle du cours, ou bien via un formulaire à venir.]_
