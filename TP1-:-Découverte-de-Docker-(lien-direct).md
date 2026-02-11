
Noms des auteurs :  Amqrane Sofiane

Date de réalisation : 05/02/26


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

- Après l’exécution de docker run hello-world, Docker a téléchargé l’image depuis Docker Hub (car elle n’était pas en local), puis a créé et exécuté un container qui affiche le message de test.

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 

- 6835627d51f9

2. Quel est son nom ? 

- musing_lichterman

3. Quel est son état ? 

- Exited (0) (le programme s'est exécuté puis arrêté)

4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  

- hello-world

5. Quelle commande le container a-t-il exécuté? 

- "/hello"

6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 

- je n'ai installer Docker Desktop

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

- La commande docker image ls affiche : le nom du repository, le tag, l’ID de l’image, la date de création et sa taille et le lien observé auparavant c'est qu'on retrouve l’image hello-world téléchargée à la question 1.1 qui a servi à créer le container observé en 1.2.

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique. 

- /
 
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

- docker rmi hello-world

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

- -i permet de garder l’entrée standard ouverte, et -t crée un terminal interactif. Cela permet d’utiliser le shell du container.

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

- bash

3. Dans le container, quels sont les processus présents?  Et leurs PIDs?

- Il y a principalement le processus bash avec le PID 1 et la commande ps aux avec le PID 10 
 
4. Avec quel utilisateur êtes-vous loggé? 

- root

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

- /

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

- 172.17.0.2

2.  Votre container a-t'il des **ports** ouverts?  

- aucun port

### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

Lors du premier lancement (docker run -d --name mon-serveur-web nginx), le container Nginx tourne sans redirection de port. Dans docker ps, la colonne PORTS est vide, ce qui signifie que le serveur Nginx est accessible uniquement à l’intérieur du container : 

<img width="682" height="144" alt="image" src="https://github.com/user-attachments/assets/a371dbec-6ffe-4c54-98f3-5deea561f836" />

Après avoir relancé le container avec la commande docker run -d -p 80:80 --name mon-serveur-web nginx, la colonne PORTS affiche 0.0.0.0:80->80/tcp. Cela indique que le port 80 de l’hôte est redirigé vers le port 80 du container, rendant le serveur accessible depuis l’extérieur.

<img width="686" height="142" alt="image" src="https://github.com/user-attachments/assets/8731209b-c832-4cfa-b38c-98c13e4ec7c9" />


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python