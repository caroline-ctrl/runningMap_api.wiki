# DESCRIPTION
Ce fichier créé la connexion à MongoDB.Il utilise les routes et parse en json.

## ÉLÉMENTS REQUIS
Pour construire ce fichier, il faut :
```js
const express = require('express');
const bodyParser = require('body-parser'); 
const mongoose = require('mongoose');
const userRoute = require('./routes/user_routes');
const app = express();
```

## CONSTRUCTION DU FICHIER
Il faut, au préalable, avoir créé une base de donnée ainsi qu'une collection. Si vous avez l'application de MongoDB en local, utiliser "http://localhost:3000". Par contre si vous ne l'avez pas en local, il faut inserer la _string connection_ avec votre identifiant, mot de passe et nom de la base de données :    
`mongodb+srv://<username>:<password>@cluster0-fbriu.gcp.mongodb.net/<dbname>?retryWrites=true&w=majority`


## EXPORTS
Il faut ensuite exporter app.
```js
module.exports = app;
```