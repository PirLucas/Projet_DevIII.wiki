
# Description, intérêt et objectif

La gestionnaire du site a accès à un onglet calendrier qui ira rechercher dans la base de donnée l'ensemble des rendez-vous pris pas ses clients. Le calendrier se présentera sous un format classique de cases, chaque case sera remplie par les rendez-vous s'affichant sous la forme: heure/lieu de rdv/nom client.


# Critères d'acceptation

* ~~Il y a un onglet calendrier~~
* ~~L'onglet calendrier est accessible uniquement par le gestionnaire~~
* Le calendrier se présente au format classique de cases
* On peut choisir la semaine/le mois affiché
* ~~Le calendrier se met à jour automatiquement à partir de la base de donnée~~
* Les rendez-vous s'affichent dans la case correspondante sous la forme "heure/~~lieu de rdv~~/nom client"

## Validations fonctionnelles spécifiques à la US

* ~~ Le bouton "calendrier" du menu modifie le contenu de la page pour afficher le calendrier~~
* Le menu de choix de semaine/mois modifie le contenu du calendrier pour correspondre à la fourchette de temps choisie



## Validations génériques

Le client à testé et validé la US


# Apparence / Layout

## Emplacement

L'onglet calendrier est disponible uniquement pour la gestionnaire du site. Il est accessible à côté des autres onglet du menu principal du site situé en haut de la page.

## Maquettes

![image](https://user-images.githubusercontent.com/93054207/223955570-8a782995-c794-4f0f-876b-98ce17822720.png)


# Dépendances techniques

## Prérequis


* La base de donnée doit être fonctionnelle et comporter les tables rendez-vous et clients
* Les endpoints entre le frontend et la base de donnée doivent être fonctionnels
* Le site doit déjà avoir un menu principal afin de pouvoir y mettre l'onglet
* La gestionnaire du site doit pouvoir s'identifier

## Utilisation de l'API

Endpoints utilisés:

GET rdv en fonction de la date

retourne la date, l'heure, les noms et prénoms du client et le lieu de rdv

## Librairies

difficile à dire pour le moment

## Impact sur la DB


La DB est utilisée en lecture, le calendrier ira chercher l'ensemble du contenu de la table rendez-vous correspondant a la semaine/le mois demandé.

# Découpage en tâches

- Créer l'onglet calendrier (frontend)
- Créer le fichier js qui contiendra l'ensemble des fonctionnalités (backend)
- Faire en sorte que cliquer sur l'onglet fasse apparaitre la page (backend)
- Mettre un calendrier dans la page
- Mettre un menu de choix de mois/semaine qui modifie le contenu affiché par le calendrier
- Lors de l'affichage de la page, une requête SQL doit être faite pour obtenir le contenu de la table rdv
- Le contenu récupéré s'affiche dans le calendrier au bon endroit, au bon format
... 

+ 10 heures estimées

Auteur: Lucas Pironet