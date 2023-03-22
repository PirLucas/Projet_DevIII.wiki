# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)


### Ressources:

* La DB
   * clientNom
   * clientPrénom
   * rdvDate
   * rdvHeure
   * rdvLieu

=>obtenus lors de l'affichage d'un rendez-vous avec "GET /rendezVous/:clientId"


### liste des endpoints

GET:
* rendez-vous/:clientId
* rendez-vous/:rdvDate
* medias/:mediaId
* anamnèse
* temoignages/:temoignageId

post

* rendez-vous/{clientNom, clientPrénom, rdvDate, rdvLieu, rdvHeure}
* client/{clientNom, clientPrénom}
* temoignage/{clientNom, clientPrénom}
* post media (admin)
* post anamnese/{clientNom, clientPrénom}

put
* anamnese
* media/:médiaId


delete
* temoignage
* media
* anamnese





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