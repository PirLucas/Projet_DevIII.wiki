# Déploiement
## Choix du serveur d'hébergement

Machine Virtuelle Microsoft Azure

Par soucis de facilité d'implémentation, la machine virtuelle utilisée dans le cadre du cours d'administration II sera utilisée 

## Technique de déploiement

Afin de faciliter l'implémentation du https, nous utilisons un serveur nginx comme reverse-proxy. Celui-ci communique en https avec le client, mais il communique avec le backend et le fronted en interne en http, de cette manière, il n'est pas nécessaire de modifier le back et le front, tout les echanges passent par le reverse-proxy.

Quand le client communique sur le port 443 de la VM, le serveur nginx envoie la requete au frontend.
Quand le client communique sur le port 3030 de la VM, le serveur nginx envoie la requete au backend.

En interne, le backend tourne sur le port 3000 et le frontend sur le port 3001.

# Sécurisation 
## Analyse de la sécurité

### Biens à protéger


- Le code
- La DB
- Le serveur
- L'accès aux fonctionnalités administrateur

### Risques

Risques sur le code:

- Accès à certaines variables
- Modification du code en se connectant au serveur

Risques sur la DB:
- Modifications du contenu de la DB
- Requêtes excessives

Risques sur le serveur
- Connection non-autorisée 

Risques sur le site
- Accès non-autorisé aux fonctionnalités administrateur

### Contre-mesures

Risques sur le code:

- Accès à certaines variables : Assurer qu'aucune variable n'est accessible depuis la console

Risques sur la DB:
- Modifications du contenu de la DB: Assurer qu'aucun accès non-autorisé à la DB n'est possible, nous avons un mot de passe, mais il est plutot simple. Pour éviter les injections SQL, nous utilisons un format placeholder pour les requêtes qui reçoivent des éléments provenant du frontend. Ce format traîte tout en format string, donc impossible d'injecter une requête sql.
- Requêtes excessives: Nous réinitialisons chaque champ texte afin d'éviter les doubles envois, nous limitons certaines requêtes et empêchant de cliquer plusieurs fois à la suite, ou d'envoyer un champ vide.

risques sur le serveur
- Connection non-autorisée: sécurisation ssh, clé avec passphrase, réduire les ports ouverts

Risques sur le site
- Accès non-autorisé aux fonctionnalités administrateur: sécuriser les routes avec JWT


### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

## Cadre légal

### Contraintes légales

Nous devons pouvoir effacer le contenu d'un client a tout moment.

### Mise en œuvre de ces contraintes

Assurer aucunes dépendance de données sur l'existence d'un client.

## Bilan de la sécurisation

Nous sommes encore tous débutant dans la compréhension des risques de sécurités et des moyens de s'en défendre, il y a donc certainement beaucoup de faille dont nous ignorons l'existence.
