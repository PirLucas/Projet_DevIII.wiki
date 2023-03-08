# Architecture 

![image](https://user-images.githubusercontent.com/93054207/223759457-df1a5fba-31a5-4f09-9a58-ffb4566c3d04.png)



L'utilisateur interagit avec le frontend, ce qui enverra des requêtes GET ou POST au serveur web. Le code en node.js reçoit ces requêtes et les transmets à la base de donnée si nécessaire. Une fois la réponse reçue, le serveur renvoie un fichier json qui sera reçu par le frontend.

La base de donnée contiendra notamment des vidéos et très long textes.


# Backend

**Node.js**

1. Justification du choix 

Nous avons choisit Node.js pour notre backend par rapport à ses concurrent pour plusieurs raisons : 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

2. Organisation du code

![image](https://user-images.githubusercontent.com/93054207/223770202-6580ab5f-2ac4-4b0e-8e27-d5543c85abd2.png)

Etant donné que l'app sera single page, les différentes routes seront unifiées à l'avenir. La structure des fichiers est fort susceptible de changer.

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

Exemple d'une requête GET: Quand l'utilisateur entre une url dans le navigateur, cela envoie une requête HTTP GET vers le serveur web, le fichier app.js contiens les différentes routes utilisées par le site, si l'url correspond à l'une des routes, le fichier correspondant du dossier routes contient les actions a effectuer. Cette action peut être d'envoyer une requête SQL à la base de donnée, avec laquelle le serveur s'est connecté au préalable avec le fichier "dbPool.js", le serveur récupere la réponse qu'il peut ensuite traiter. Dans ce cas-ci il va la renvoyer sous format JSON vers le navigateur.

# Base de données 

[Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
