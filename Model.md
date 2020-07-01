# DESCRIPTION
Le modèle est composé d'un objet. Cet objet est nommé "schéma" car il represente l'utilisateur (firstname, pseudo, mail...). Il sera utilisé lors des requêtes du CRUD du contrôleur.

## ÉLÉMENTS REQUIS
Pour construire ce schéma, il faut obligatoirement mongoose car nous travaillons avec la base de données MongoDB
```js
const mongoose = require('mongoose');
```

## CONSTRUCTION DE L'OBJET
Le schéma est un objet qui renferme plusieurs objets. Par exemple : 
```js
firstname: {
   type: String,
   required: true
},
```
Chaque objet doit être typé et dire s'il est obligatoire ou non.


## EXPORTS
Il faut ensuite exporter le model afin que le reste de l'API puisse l'utiliser.
```js
module.exports = mongoose.model('RunningMap_model', runningSchema);
```