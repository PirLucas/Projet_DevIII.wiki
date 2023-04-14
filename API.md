# API

## Choix de conception

Les routes seront nommées suivant la ressource qu'elles concernent (rendez-vous, client, etc...)

Nous utiliserons Postman pour tester les endpoints.

les méthodes du framework react représentent la partie frontend de l'api, la gestion des routes et des échanges avec la DB se font avec node.js/express.


[Lien vers la liste des endpoints documentés](https://github.com/PirLucas/Projet_DevIII/wiki/API#liste-des-endpoints)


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


### liste des endpoints

https://devweb-feetdreams.postman.co/workspace/New-Team-Workspace~588525f5-18bf-4c73-91b6-43cedb961dee/overview

=> regrouper par routes, puis chaque action


**GET:**

* /rendez-vous/{clientId}
  * récuppere les information sur les rendez-vous d'un client
  * => [ { clientNom: str, clientPrénom: str, rdvDate: date, ... })
* /rendez-vous/{rdvDate}
  * récuppere les information sur les rendez-vous d'une date
  * => [ { clientNom: str, clientPrénom: str, rdvDate: date, ... })
* /medias/{mediaId}
  * récuppere le contenu d'un média
  * => [ {media: BLOB})
* /anamnèse/{clientId}
  * récuppere le contenu de l'anamnese (le suivi) d'un client
  * => [ { clientNom: str, clientPrénom: str, anamnèseContenu: longstr})
* temoignages/:temoignageId
  * récuppere le contenu d'un témoignage
  * => [ {contenuTemoignage: longStr })

**POST:**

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

**PUT:**

* anamnese/{clientId, anamneseId}
  * modifie l'anamnese d'un client
* media/{médiaId}
  * modifie un média


**DELETE:**

* temoignage/{temoignageId}
  * supprime un témoignage
* media/{médiaId}
  * supprime un média
* anamnese/{anamneseId}
  * supprime une anamnese





