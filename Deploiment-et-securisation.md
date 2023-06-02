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

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

L'accès aux fonctionnalités administrateur

### Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

risques sur le code:

- Acces à certaines variables
- Modification du code en se connectant au serveur

risques sur la DB:
- modifications du contenu de la db
- Requetes excessives

risques sur le serveur
- Connection non-autorisée 

Risques sur le site
- Acces non-autorisé aux fonctionnalités administrateur

### Contre-mesures


risques sur le code:

- Acces à certaines variables : Assurer qu'aucune variable n'est accessible depuis la console

risques sur la DB:
- modifications du contenu de la db: Assurer qu'aucun acces non-autorisé à la db n'est possible, éviter les injections SQL
- Requetes excessives: Bien réinitialiser chaque champ texte afin d'éviter les doubles envois, limiter certaines requetes 

risques sur le serveur
- Connection non-autorisée: securisation ssh, cle avec passphrase, reduire les ports ouverts

Risques sur le site
- Acces non-autorisé aux fonctionnalités administrateur: securiser les routes avec JWT

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

## Cadre légal

### Contraintes légales

Nous devons pouvoir effacer le contenu d'un client a tout moment.

[Présentation des contraintes légales s'appliquant à votre application]

### Mise en oeuvre de ces contraintes

Assurer aucunes dépendance de données sur l'existence d'un client.

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































