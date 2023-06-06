# Présentation globale des tests


Chaque étudiant à effectué des tests unitaires sur son US perso. Ces tests sont réalisés avec le module tests de node js.
Un test d'integration pour tester un endpoint est réalisé avec Postman.
Un test end-to-end est prévu.



## Tests unitaires : Bilan

2 Tests unitaires ont étés réalisés pour l'US #15.
Résultant sur un code coverage du 66% sur deux fichiers

5 Tests unitaires ont étés réalises pour le calendrier 



## Tests d'intégration : Bilan 

Deux tests d'intégration ont étés réalisés avec postman




## Tests end-to-end : Bilan 



## Bilan général des tests

Il est indéniable que la validation du projet est faible, un minimum de tests a été réalisé afin d'expérimenter chaque type de tests et de satisfaire les consignes. Nous nous sommes concentré sur la réalisation des fonctionnalités absolument nécessaire à la validation du site.

# Tests individuels

## Etudiant 1 LUCAS PIRONET




Unit
Ce sont des tests assez direct, vérifiant le bon affichage du component.

Un test vérifie qu'il est bien possible d'écrire dans le champ texte
Un test vérifie que les témoignages apparaissent bien en se basant sur la base de donnée

Intégration

Celui-ci teste les endpoints "POST temoignage" et "GET temoignage"
Il envoie un témoignage et vérifie si celui-ci est bien arrivé dans la base de donnée.

![image](https://github.com/PirLucas/Projet_DevIII/assets/93054207/d7d4dd59-a9b1-42b8-a302-b35375fd31e9)

![image](https://github.com/PirLucas/Projet_DevIII/assets/93054207/b7f9a506-7fc7-43ac-8584-7819b2c25ca4)


_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## Etudiant 2

## Etudiant 3 CARLOS IGLESIAS GARCIA
Unit
Le module jest avec un fichier test qui fait quelques vérifications comme le render des élements nécessaires

![image](https://github.com/PirLucas/Projet_DevIII/assets/92795126/0e77305e-bfea-4e3f-be91-9a7f1e094b98)


Intégration

Test d'intégration pour tester qu'on reçoit correctement les requêtes GET

![image](https://github.com/PirLucas/Projet_DevIII/assets/92795126/702999cb-5e9b-42d7-b052-758fb5049e4e)





