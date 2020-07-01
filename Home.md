# ACCUEIL - API nodeJS - Running Map
## API NodeJS
Cette API travaille en symbiose avec l'application [Angular](https://github.com/caroline-ctrl/runningMap_angular) et l'application [Ionic](https://github.com/caroline-ctrl/runningMap_ionic). 
Elle permet de lancer des requêtes sur la base de données mongoDB. Cette base comprend une collection user.

## Squelette
L'api est composé 
* **d'un modèle** : il renferme le schema d'un user qui est envoyé à la bdd lors de la requête "create" ou utilisé lors du "update", "delete" ou "get".
* **d'un contrôleur** : il contient la totalité des requêtes du CRUD. J'ai choisi de ne pas implémenter un vrais "delete", c'est a dire la suppression définitive d'un user mais plutôt un archivage qui permet au user de pouvoir réactiver son compte a tout moment en gardant toutes les informations le concernant.
* **des routes** : C'est sur ce fichier que sont présentes les routes. Les routes sont composées du verbe http en fonction de la demande, du nom de la route ainsi que de la méthode du contrôleur. 
* **app.js** : Ce fichier assure la connexion à la base de données mongoDB. Dans cette connexion, il y est intégré 
```js
useNewUrlParser: true,
```
useNewUrlParser permet d'éviter "l'analyseur de chaine d'url actuel est obsolète" en le  définissant sur true
```js
useUnifiedTopology: true 
```
useUnifiedTopology permet d'utiliser le nouveau moteur de découverte et de surveillance du serveur en le definissant sur true

* **server.js** : le code permet d'écouter le port 3000.


## DOCUMENTATIONS OFFICIELLES
[Node.js](https://nodejs.org/en/docs/guides/)     
[MongoDB](https://www.mongodb.com/fr)