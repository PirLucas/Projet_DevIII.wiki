# Présentation globale des tests


Chaque étudiant à effectué des tests unitaires sur son US perso. Ces tests sont réalisés avec le module tests de node js.
Un test d'integration pour tester un endpoint est réalisé avec Postman.
Un test end-to-end est prévu.

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]


## Tests unitaires : Bilan

2 Tests unitaires on étés réalisés pour l'US #15.



[A indiquer : 
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## Tests d'intégration : Bilan 

Un test d'intégration a été réalisé avec postman




## Tests end-to-end : Bilan 

[Idem] 

## Bilan général des tests

Il est indéniable que la validation du projet est faible, un minimum de tests a été réalisé afin d'expérimenter chaque type de tests et de satisfaire les consignes. Nous nous sommes concentré sur la réalisation des fonctionnalités absolument nécessaire à la validation du site.

# Tests individuels

## Etudiant 1 LUCAS PIRONET

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_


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





