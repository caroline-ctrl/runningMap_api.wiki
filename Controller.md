# DESCRIPTION
Le controller est composé de l'ensemble des requetes représentant le CRUD = create, read, update et delete. 

## ÉLÉMENTS REQUIS
Le controller a besoin du modèle donc du schéma réalisé précédemment. Ainsi, il pourra se baser sur une trame lors des requêtes.
```js
const UserModel = require('../models/User_model');
```

## CONSTRUCTION D'UNE REQUETE DU CRUD
Chaque requête a la même base : 
```js
exports.nom_methode = (req, res) => { contenu.promise }
```
Chaque partie du CRUD a sa methode. J'ai choisi de ne pas faire un _vrais_ delete mais une sorte d'archivage afin de permettre à l'utilisateur de ne pas supprimer son compte définitivement. De ce fait, le schema comporte **is_active** (c'est un boolean) donc true quand le compte est actif et false quand il est archivé.    
Concernant le hachage du mot de passe, j'ai installé bcrypt 
`
npm install bcrypt-nodejs
`
Cette dépendance permet de hacher le mot de passe. 

## EXPORTS
Chaque méthode est exportée afin que le reste de l'API puisse l'utiliser.
