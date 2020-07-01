# DESCRIPTION
Les routes assurent le routing des requêtes. Sans elles, l'API ne pourrait pas fonctionner car elle ne saurait pas quel verbe du protocole http utilisé et quelle méthode du controller utiliser.

## ÉLÉMENTS REQUIS
Pour construire les routes, il faut récupérer le controller qui contient toutes les requêtes ainsi que le framework Express.
```js
const userController = require('../contoller/user_controller');
const express = require('express');
const router = express.Router();
```

## CONSTRUCTION D'UNE ROUTE
Toutes les routes sont construites de la même façon : 
```js
router.verbe('/nom_route', nom_controller.nom_methode);
```
Exemple : 
```js
router.post('/create', userController.createUser);
```


## EXPORTS
Il faut ensuite exporter router.
```js
module.exports = router;
```