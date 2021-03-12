# Week 4: Deployment

## Heroku

Ik heb mijn node app live gezet met Heroku. Dit heb ik gedaan door een Heroku account aan te maken, vervolgens een nieuwe app toe te voegen binnen Heroku en deze te koppelen aan mijn Github repository. Op deze manier runt hij de code die in mijn repository staat op Heroku.

Ik struikelde tijdens het deployen wel over een aantal dingen. Mijn sass run build script bleef bijvoorbeeld runnen en zorgde ervoor dat het deployen bleef hangen op deze build script. Het zelfde gebeurde met mijn nodemon script omdat Heroku nodemon niet herkende. 

Deze heb ik uit mijn package.json gehaald om het op de live omgeving werkend te krijgen. 
Verder moest ik een key aan maken binnen Heroku voor mijn URI om connectie te maken met MongoDB. 

### Bronnen

Heroku. (z.d.). Heroku Dashboard - Deploy. Geraadpleegd op 12 maart 2021, van [https://dashboard.heroku.com/apps/tech-app-new/deploy/github](https://dashboard.heroku.com/apps/tech-app-new/deploy/github)

Deploy your first App with Heroku and Node.js. (2018, 21 juli). [Video]. YouTube. [https://www.youtube.com/watch?v=MxfxiR8TVNU&ab_channel=JonnyKalambay](https://www.youtube.com/watch?v=MxfxiR8TVNU&ab_channel=JonnyKalambay)