[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif

La gestionnaire du site a accès à un onglet calendrier qui ira rechercher dans la base de donnée l'ensemble des rendez-vous pris pas ses clients. Le calendrier se présentera sous un format classique de cases, chaque case sera remplie par les rendez-vous s'affichant sous la forme: heure/lieu de rdv/nom client.


# Critères d'acceptation

[Les éléments qui doivent être validés pour que la US soit considérée comme "DONE"]

* Il y a un onglet calendrier
* L'onglet calendrier est accessible uniquement par le gestionnaire
* Le calendrier se présente au format classique de cases
* On peut choisir la semaine/le mois affiché
* Le calendrier se met à jour automatiquement à partir de la base de donnée
* Les rendez-vous s'affichent sous la forme "heure/lieu de rdv/nom client"

## Validations fonctionnelles spécifiques à la US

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
[Expliquer comment atteindre cette fonctionnalité en termes de navigation, de connexion, ...]

L'onglet calendrier est disponible uniquement pour la gestionnaire du site. Il est accessible à côté des autres onglet du menu principal du site situé en haut de la page.

## Maquettes

[Mock-ups, dessins, schémas permettant de comprendre l'apparence et l'agencement des pages web implémentant la fonctionnalité]

# Dépendances techniques

## Prérequis

[Ce qui doit avoir été réalisé préalablement à l'implémentation de cette US]

* La base de donnée doit être fonctionnelle et comporter les tables rendez-vous et clients
* Le lien entre code node.js et base de donnée doit être fonctionnel
* Le site doit déjà avoir un menu principal afin de pouvoir y mettre l'onglet
* La gestionnaire du site doit pouvoir s'identifier

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

[Utilisation de la DB en lecture?  En écriture?  Sur quelles tables?]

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

+ longtemps