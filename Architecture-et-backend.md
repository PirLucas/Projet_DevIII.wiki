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

## SGBD

![database](https://user-images.githubusercontent.com/92795126/223783871-695be590-9dc0-462f-bd5b-d03ef3e7df6a.png)


Option choisie : **MariaDB**

1. Justification du choix 

Parmi les options proposées figuraient MariaDB, MongoDB et MySQL.

### MongoDB ?

MongoDB n'a pas été retenu comme option car il s'agit d'un gestionnaire de base de données orienté vers la gestion de bases de données structurées et semi-structurées (dites "NoSQL") et, lorsqu'il s'agit de traiter de grands volumes de données, il offre une meilleure flexibilité dans le traitement de différents types de données (données telles que les images, les fichiers audios et les vidéos). Pour notre projet, où les données que nous traitons sont structurées, c'est-à-dire, en bref, des données qui peuvent être représentées dans un tableau, nous avons un client qui fait une réservation, nous stockons des données telles que ses coordonnées, la date et l'heure du rendez-vous, éventuellement nous pouvons stocker des vidéos et de longues chaînes de caractères pour certaines fonctionnalités du site web, donc MariaDB est suffisant pour notre projet. L'utilisation de MongoDB pourrait être considérée comme excessive par rapport au type de données qui seront traitées dans notre base de données.

![4619ee32345615e203205c8c8eee7432-1908897851](https://user-images.githubusercontent.com/92795126/223784046-bd8d5590-a090-4c9b-b945-5a1c6504279e.png)
Source: https://lawtomated.com/structured-data-vs-unstructured-data-what-are-they-and-why-care/

| Données structurées | Données non structurées |
| --- | --- |
| Peut être affiché en lignes, en colonnes et dans des bases de données relationnelles| Ne peut être affiché dans les lignes, les colonnes et les bases de données relationnelles |
| Nombres, dates et chaînes de caractères | Images, audio, vidéo, fichiers de traitement de texte, courriels, feuilles de calcul (MariaDB est aussi capable) |
| Estimation de 20 % des données d'entreprise (Gartner) | Estimation de 80 % des données d'entreprise (Gartner) |
| Besoin de moins d'espace de stockage | Besoin de plus d'espace de stockage |
| Plus facile à gérer et à protéger avec les solutions existantes | Plus difficile à gérer et à protéger avec les solutions existantes |

### MariaDB et MySQL

MariaDB et MySQL ont de nombreuses similitudes, surtout si l'on considère que MariaDB est un dérivé de MySQL, MariaDB a de meilleures performances que MySQL. En termes de développement, MariaDB est un projet OpenSource et ne nécessite donc pas de frais de licence, ce qui réduit le coût de maintenance du site web de notre client.

### Tests

MariaDB dispose d'un plus grand nombre de tests dans sa suite, il est donc plus facile d'identifier les erreurs lors des tests de la base de données, ce qui améliore les performances de l'équipe de développement pour la mise en œuvre de la base de données.

### Conclusion

MariaDB.

Lorsqu'il s'agit de choisir entre MariaDB et MySQL, il n'y a pas de grande différence en ce qui concerne la quantité de données qui seront traitées dans notre base de données, de sorte que les performances ne sont pas aussi importantes. MariaDB offre plus d'outils dans le développement et la conception de la base de données, au niveau de notre équipe de développement est plus pertinent pour travailler avec une plus grande efficacité, donc MariaDB est l'option choisie.

### Sources:

- awtomated. (2020, February 2). Structured Data vs. Unstructured Data: what are they and why care? Lawtomated. https://lawtomated.com/structured-data-vs-unstructured-data-what-are-they-and-why-care/
- MariaDB versus MySQL - Features. (n.d.). MariaDB KnowledgeBase. https://mariadb.com/kb/en/mariadb-vs-mysql-features/
- Krishnan, A. (n.d.). MariaDB vs MySQL: Everything You Need to Know [2023]. Hackr.io. https://hackr.io/blog/mariadb-vs-mysql
- MariaDB vs. MongoDB vs. MySQL Comparison. (n.d.). https://db-engines.com/en/system/MariaDB%3BMongoDB%3BMySQL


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
