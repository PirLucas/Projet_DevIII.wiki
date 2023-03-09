# Description, intérêt et objectif

Le visiteur a accès à une page "Prise de rendez-vous" où se trouve un formulaire pour encoder son nom, prénom, numéro de GSM, adresse mail et aussi le choix du service. On trouve quelques boutons, un pour afficher un calendrier avec les dates de disponibilité, un autre pour afficher les heures de travail et finalement un bouton pour choisir le service souhaité. Après avoir rempli le formulaire le visiteur envoie le formulaire, qui devra être accepté par le client pour confirmer la prise de rendez-vous.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]
- Il y a un bouton que affiche le calendrier avec les dates de disponibilité.
- Il y a un bouton qui affiche les heures de travail, où le client choisi l'heure de son rendez-vous.
- Il y a un formulaire avec pour remplir avec les coordonnées du visiteur comme : Nom, prénom, numéro GSM, adresse mail.
- Après avoir rempli le formulaire, celui-ci est envoyé correctement à la base de données.


## Validations fonctionnelles spécifiques à la US
- Quand on clique sur le bouton "envoyer" toutes les infos sont correctement transmise à la base de données et on sait bien les afficher


[Par exemple : 
* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.  

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
]

## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement

Dans la page d'accueil il y a un bouton "Prenez rendez-vous" qui nous permet d'acceder à la page pour remplir avec ses coordonnées.

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]


1ère idée :

![layout](https://user-images.githubusercontent.com/92795126/223957234-01b44af7-50c3-4ae4-8081-1ba1543f492f.gif)
(Quelques boutons de base pour la partie date, heure, nombre de séances/service)

2ème idée :

![layout 2](https://user-images.githubusercontent.com/92795126/223958074-2f4f2d27-7535-433e-8144-ba8a92442103.gif)
(Formulaire plus complet avec le reste des boutons nécessaires)

# Dépendances techniques

## Prérequis

- La base de données doit être fonctionnelle et comporte les tables rendez-vous et clients
- Le lien entre code Node.js et base de données doit être fonctionnel
- Le site doit déjà avoir un menu principal pour pouvoir y mettre le bouton pour accéder à l'onglet "Prise de rendez-vous"

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La base de données est utilisée en écriture. Quand on renvoie le formulaire, les données seront enregistré temporairement dans la base de données jusqu'à ce que le client accepte le rendez-vous, dans ce cas, le rendez-vous sera enregistré correctement dans la base de données. Dans le cas contraire, il est supprimé.

# Découpage en tâches

- Créer la page "prise de rendez-vous"
- Créer le formulaire
- Créer les bouton pour choisir la date, heure et nombre de séances
- Avoir un aperçu des données qui seront envoyés
- Lors de l'envoi du formulaire, une requête SQL doit être faite pour envoyer le contenu du formulaire.



+ Estimation du temps de réalisation
+ 18h