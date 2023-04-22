# Description, intérêt et objectif

Les visiteurs qui on eu une séance peuvent rédiger un témoignage et laisser une note sous forme de pied sur 5 dans une page spécifique dans l'onglet d'information. Il doivent correctement rentrer leurs nom, prénom et email utiliser pour prendre leurs rendez-vous. Le visiteur serra informé via une petite phrase d'information en dessous du formulaire pour savoir si le témoignage à bien été envoyé pour validation par le gestionnaire ou si la combinaison nom/prénom/email n'est pas répertorié comme client ayant déjà pris une séance. 

# Critères d'acceptation

- Un visiteur peut laisser un témoignage et une note sous forme de pied via un formulaire. 
- Une phrase informe le visiteur si le témoignage à été envoyé pour validation par le gestionnaire ou si il n'est par connu de notre base de donnée.
- Le gestionnaire peut valider les témoignage via sa vue gestionnaire.
- Quelques des derniers témoignages sont affichés de façon anonyme autour du formulaire.

## Validations fonctionnelles spécifiques à la US

- Lorsque l'utilisateur rempli le formulaire et appuie sur le bouton "noter", une phrase lui parvient le renseignant sur la réussite ou non de l'envoi du témoignage.
- Le gestionnaire reçois bien un mail pour valider le témoignage.
- Le gestionnaire peut valider les témoignages sur sa page gestionnaire.
- Les derniers témoignages sont afficher autour du formulaire de témoignage.

## Validations génériques

- Le client à testé et validé l'US.
- La US est couverte par des tests unitaire, et ils passent tous.
- Le code de la US est déployé sur la branche principale.

# Apparence / Layout

## Emplacement

- Le formulaire se trouve directement sur la page d'accueil.
- Quelques des derniers témoignages s'affiche autour du formulaire (position peut changer, a voir sur le moment laquelle est favori du client)
- Un onglet validation des témoignages depuis la vue gestionnaire.

## Maquettes

(A faire en lien avec le développement du frontend)

# Dépendances techniques

## Prérequis

- La base de donnée doit être fonctionnelle et comporter les tables témoignages et clients.
- Les endpoints entre le frontend et la base de donnée doivent être fonctionnels.
- La page d'accueil doit avoir son layout principale fait pour pouvoir bien intégrer le formulaire.
- La page de vue gestionnaire doit aussi avoir son squelette fait pour intégrer l'onglet de validation.

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

(A voir sur le moment)

## Impact sur la DB

- Utilisation en lecture sur les tables clients et potentiellement RDV pour vérifier que l'utilisateurs voulant faire un témoignage a déjà pris un rdv.
- Utilisation en lecture et écriture dans la table témoignages pour y stocker le témoignage en question si il est validé et les lire pour en afficher sur la page d'accueil.

# Découpage en tâches

- Crée le formulaire et la note en pied (frontend)
- Crée l'onglet de validation sur la vue gestionnaire (frontend)
- Crée le code pour envoyer les informations du questionnaire vers la db (API)
- Crée le système pour envoyé un mail au gestionnaire disant que des témoignages sont à valider (backend ?)
- Un phrase sur le résultat de l'envoi du témoignage est afficher pour l'utilisateur, si envoyé pour validation ou refuser (frontend)
- Crée le code pour que le gestionnaire puisse valider les témoignages dans l'onglet de validation des témoignages (frontend)
- Faire que les derniers témoignages validés s'affiche autour du formulaire (frontend)
- Crée des tests en fonction

(je ne serrait pas noter l'approximasion en heure car manque d'expérience similaire)