# Back-end docs

## Connectie MongoDB

### .env
De URI om connectie te maken met MongoDB staat opgeslagen in de **.env** file. Deze .env file staat binnen mijn **.gitignore** file zodat deze niet wordt doorgestuurd naar mijn repository via git. Dit met als reden dat mijn credentials om te verbinden met de database niet openbaar staan wegens veiligheidsoverwegingen. 

### dotenv

Middels de dotenv package die overigens geïnstalleerd is met een ```npm install dotenv``` require ik mijn .env file binnen mijn **connection.js** file zodat ik de gedefinieerde variable om connectie te maken met mijn database kan aanroepen. 

**dotenv en URI:**
```js
require('dotenv').config();

const mongoose = require('mongoose');
const uri = process.env.ATLAS_URI;
```

### Verbinding

```js
require('dotenv').config();

const mongoose = require('mongoose');
const uri = process.env.ATLAS_URI;

const connectDB = async() => {
  await mongoose.connect(uri, {
    useUnifiedTopology: true,
    useNewUrlParser: true
  });
  console.log('Database was succesfully connected');
}

module.exports = connectDB;
```

Ik export hierboven de variable connectDB om deze vervolgens als functie binnen mijn **server.js** file aan te roepen zodat er een verbinding met de database wordt gerealiseerd zodra de node server opgestart is. 

```
require('dotenv').config();
const mongoose = require('mongoose');
const connectDB = require('./connection');
connectDB();
```

## Model

Binnen mijn models/**preferences.js** file heb ik mijn mongoose Schema geschreven. Hierin geef ik de data structure aan waar vervolgens de data uit het formulier in terecht moet komen. 

```js
const mongoose = require('mongoose');
const db = require('../connection');

const PreferenceSchema = new mongoose.Schema({
    username: {
      type: String,
      required: true
    },
    brands: {
      type: Array,
      required: true
    }
});

const preferences = mongoose.model('preferences', PreferenceSchema);

module.exports = preferences;
```

## POST 




