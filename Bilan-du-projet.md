# Bilan de la web app réalisée



Nous considérons le projet comme suffisant. Cependant il faut prendre en compte que l'effectif de notre équipe est passé de 4 à 3 en cours de route, par conséquent nous avons dû faire l'impasse sur une série de fonctionnalités. Ces fonctionnalités ont été choisies de telle manière à ce que cela n'entache pas l'objectif principal du site. Des fonctionnalités intéressantes et non implémentées pour cette présentation serraient par exemple : 

- L'onglet vidéo.
- Un calendrier dans la page rendez-vous pour voir les disponibilités directement.
- Le rating en "pied" avec les témoignages.
- L'envoi de mail de confirmations pour les clients et les mails de notification pour la gestionnaire.

Un dernier feedback avec la cliente à été effectué. La cliente est satisfaite avec le contenu actuel, mais elle a bien souligné le fait qu'a l'heure actuelle, le site est peu ergonomique pour elle, a l'avenir il nous faudra donc insister sur sa facilité d'utilisation. Le site à également un certain nombre de textes "placeholder" qui ne correspondent pas exactement à la réalité du métier.

# Points forts du projet

## Global 

## Etudiant 1 - LUCAS PIRONET

Le déploiement avec un reverse proxy nginx https. Le concept de reverse proxy ayant beaucoup été évoqué en cours d'admin, mais jamais appliqué, il nous semble que c'est quelque chose d'intéressant à valoriser.

## Etudiant 2 - ANTOINE MOENS PENNEWAERT 

Le fait que le projet soit un projet réel qui va être utilisé par le client pour son affaire (ma mère et son futur cabinet de réflexologie plantaire) nous donne un aspect de ce que des clients réel peuvent demander et comment fonctionner avec eux, ce qui est un apprentissage plutôt intéressant dans notre domaine. Et même si je ne porte vraiment pas le développement web dans mon coeur, les connaissances apprises sur le fonctionnent du web est essentiel pour le reste de notre parcours en temps qu'IT.

## Etudiant 3 - CARLOS IGLESIAS

Le travail est un projet qui fait appel à différentes technologies pour être réalisé. L'apprentissage de "React" a été particulièrement intéressant et je le considère comme utile pour l'utiliser dans le futur lors de la conception de projets web. Cela a également été bénéfique pour mettre en pratique la conception de pages web (frontend). J'ai trouvé cette partie particulièrement divertissante, bien que je dois également souligner que cela est plus difficile qu'il n'y paraît à première vue.

# Bilan de la Collaboration


## Bilan de l'organisation du groupe
On se retrouvait tous les jeudi pour la séance de coaching pour faire le plus gros du travail ensemble, et avons fait quelques réunions en dehors de ces heures sans horaire fixé.

- Nous avons donc pu remarquer que cette manière de travailler n'était pas la meilleure. On se reposait trop sur cette séance du jeudi et n'avions pas prévu assez de réunions en dehors, ce qui à créé des réunions "d'urgence" pour être dans les deadlines. 

- On a tout de même séparé notre backlog pour que chacun ai un nombre de fonctionnalités à implémenter, mais cela dépendait de la compétence de travailler individuellement de chacun, qui n'était pas équivalente chez tous le monde.

- L'organisation à été un peut chamboulée par le départ d'un des collaborateurs en plein milieu du parcours.

- Le moyen de communication principale (discord) n'étais pas utilisé au mieux.


## Bilan de l'utilisation de Git

- On avait prévu d'utiliser Github project pour gérer nos US, mais finalement on a su fonctionner en les gérant directement dans le wiki.

- On a bien utilisé la séparation en branche pour que chacun n'empiète pas sur l'autre, mais l'avons un peut trop utilisé et nous sommes retrouvés en difficulté lors du merging entre les différentes branches. Tour ça nous a bien appris comment utiliser l'outils.

## Bilan de l'utilisation du gestionnaire de tâches

- Gestionnaire de temps : Clockify ==> Nous l'avons utilisé à bon escient en séparant bien sûr quelle tâches nous étions en train de travailler, même si le reflex d'enregistrer son temps n'était pas toujours présent car c'est la première fois que l'on utilisait un outils du genre.

# Temps consacré au projet 



| Type de tâche | Lucas Pironet | Antoine Moens Pennewaert | Carlos Iglesias | 
|---------------|------------|------------|----------- |
| Apprentissage |      23h   | 8 h       | 31 h       |
| Rédaction US  |      10h   | 4 h       | 12 h       |
| Implem US     |      50h   | 17 h       | 36.3 h     |
| Tâche techn.  |      --    | -- h       | 20 h       |
| Wiki          |      20h   | 7h         | 6 h        |
| Autres           |      17h   | 17h        | ...        |
| **Total**     |   **110h** |**53h**    | 111.3 h    |

_[+ analyse réflexive : Avez-vous respecté le temps alloué?  Cela vous a t'il permis de réaliser l'entièreté du projet? Le travail a-t'il été équilibré entre vous?  ]_
- Antoine ==> J'aurais du consacrée plus d'heures au projet, j'ai pu faire mes tâches mais pas dans leurs entièreté. Je compte trop sur les réunions d'équipes pour travailler car je préfère qu'on comprenne tous ce qu'ont fait chacun en live pour ne pas être perdu sur un aspect. Mais je dois changer cette vision du travail en équipes car ça n'a pas été bénéfique dans ce cas.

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

Une majeure évolution conceptuelle du projet est le relatif abandon de bootstrap. Suite a de nombreux conflits causé par le format automatique donné par bootstrap studio, son utilisation avec réact nous a posé trop de soucis pour un gain éventuel trop faible. La structure du html/css fut donc revue.
On pu se rendre compte que vouloir utilisé des outils externe pour se faciliter la tâche n'est pas toujours une bonne idée et demande de réfléchir à son impact sur le projet pour prévoir la suite du développement, du projet.

## Bugs résiduels / dette technique





- Toutes les erreurs ne sont pas bien traitées, ce qui fait que dans certaines situations, une mauvaise requête peut faire crasher le backend/frontend.

- Se déconnecter du panel admin (problème de sécurité). Le token a tout de même un temps d'expiration de 10 min.

- Si on essaye d'ajouter un rendez-vous depuis la page 'Calendrier', si la date de fin n'est pas modifiée (par défaut date de fin = date de début) on pourra pas ajouter le rendez-vous. Il n'y a pas de message d'erreur ou un mécanisme pour empêcher l'utilisateur d'envoyer la requête pour créer le rendez-vous incomplet. On voit le message en console

- Dans la page 'Calendrier' lorsqu'on essaye d'ajouter un évènement on sait créer un événement que pour les clients qui sont déjà dans la base de données. Il y a pas un mécanisme pour ajouter un nouveau client.

- Encore dans la page 'Calendrier' il y a un champ 'client id' où il faut introduire l'identifiant du client, si on tape la touche de retour et qu'il n'y a plus des chiffres dans le champ, ça affiche 'NaN', il faut clique dessus et taper un numéro pour modifier ce champ là.



# Bilans individuels

_[Les bilans individuels sont à soumettre sur le devoir correspondant sur le Moodle du cours, ou bien via un formulaire à venir.]_
