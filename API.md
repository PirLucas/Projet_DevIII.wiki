# API

## Choix de conception

Les routes seront nommées suivant la ressource qu'elles concernent (rendez-vous, client, etc...)

Nous essayeront d'utiliser swagger pour gérer les endpoints.

les méthodes du framework react représentent la partie frontend de l'api, la gestion des routes et des échanges avec la DB se font avec node.js/express.


[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)


### Ressources:

* La DB
   * clientNom
   * clientPrénom
   * rdvDate
   * rdvHeure
   * rdvLieu
   * contenuTemoignage
   * contenuAnamnèse
   * contenuMedia


=>obtenus lors de l'affichage d'un rendez-vous avec "GET /rendezVous/:clientId"


### liste des endpoints

GET:
* /rendez-vous/:clientId
  * récuppere les information sur les rendez-vous d'un client
  * => [ { clientNom: str, clientPrénom: str, rdvDate: date, ... })
* /rendez-vous/:rdvDate
  * récuppere les information sur les rendez-vous d'une date
  * => [ { clientNom: str, clientPrénom: str, rdvDate: date, ... })
* /medias/:mediaId
  * récuppere le contenu d'un média
  * => [ {media: BLOB})
* /anamnèse/:clientId
  * récuppere le contenu de l'anamnese (le suivi) d'un client
  * => [ { clientNom: str, clientPrénom: str, anamnèseContenu: longstr})
* temoignages/:temoignageId
  * récuppere le contenu d'un témoignage
  * => [ {contenuTemoignage: longStr })

post

* rendez-vous/{clientNom, clientPrénom, rdvDate, rdvLieu, rdvHeure}
  * ajoute un rendez vous, et si c'est le premier rendez vous du client, ajoute le client
* client/{clientNom, clientPrénom}
  * ajoute le client
* temoignage/{clientNom, clientPrénom}
  * ajoute un temoignage
* post media (admin)
  * ajoute un média
* post anamnese/{clientNom, clientPrénom}
  * ajoute une anamnese

put
* anamnese/{clientId, anamneseId}
  * modifie l'anamnese d'un client
* media/:médiaId
  * modifie un média


delete
* temoignage/{temoignageId}
  * supprime un témoignage
* media{médiaId}
  * supprime un média
* anamnese/{anamneseId}
  * supprime une anamnese





[ Pour rappel : 



- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage(nomderoute.js), technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
- "Pour chaque ressource, une section détaille : 
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]