## Deployment
Om de applicatie online te zetten heb ik gekeken naar 3 opties. De webhosting(NodeJS server) van Namecheap Digital Ocean en Heroku. Ik ben gaan kijken naar Namecheap, omdat ik daar zelf ook een webhosting pakket heb waar mijn portfolio op staat, maar helaas zag ik dat de node server steeds crashte als ik deze opstartte en het was ook nog al een gedoe.

Verder heb ik gekeken naar Digital Ocean. Deze zag er niet verkeerd uit, maar deze opdracht is eigenlijk maar een klein project en om digital ocean te gebruiken, moet je dus betalen of gebruik maken van de gratis optie, waarbij je dus je credit card of paypal moet linken en dat vond ik het allemaal niet waar. Als deze "hindernis" er niet was, had ik waarschijnlijk voor Digital Ocean gekozen, omdat deze hosting een cloud based hosting is, dit is sneller dan een normale hosting en een goeie github integratie heeft.

Als laatst heb ik gekeken naar Heroku. Vooral omdat ik deze naam al ken en ik via Github ook een soort extra hosting bonus krijg. Daarnaast is er een hele goeie github integratie, waarbij je eigenlijk alleen je changes hoeft te pushen naar Github zoals je eigenlijk altijd al doet en dan maakt hij de build van je applicatie. Het enige wat er moet gebeuren, en dit hoeft ook maar 1x, is de .env variabelen toevoegen via een menu. Dit is wel een beetje anders dan lokaal, want daar doe je dat via een bestand, maar het was zeker wel duidelijk.

Om deze redenen heb ik dus gekozen voor
![download](https://user-images.githubusercontent.com/82333022/158722982-4da0722c-8aa5-4616-9b1b-49278e3df0ea.png)

## Backend

### Database & Mongoose
Voor de Database wordt gebruik gemaakt van MongoDB in combinatie met Mongoose. ik vind zelf Mongoose wel prettig om mee te werken als je het eenmaal werkend krijgt. De functies die je gebruikt om bijvoorbeeld data op te halen of op te slaan met 
```js
Model.find()
```
lijkt mij heel vanzelfsprekend. Het enige wat wel moeilijk was om te vinden is hoe ik die opgehaalde data dan kon gebruiken in de handlebars view.
Want de data bleek altijd leeg te zijn in de view, maar niet in de controller.

Dit heb ik kunnen fixen door lean toe te voegen
```js
Model.find().lean()
```

### Async await
Bij de data verwerkingen en ophalen van gegevens is het belangrijk dat je ook async await gebruikt of then().
Wanneer er data opgeslagen moet worden en je redirect al, zonder dat het klaar is kan er iets misgaan bij het opslaan en kan de verkeerde data gedisplayd worden. Of Wanneer je een lijst wilt renderen met alle reviews, en hij nog niet klaar is met de lijst op te halen, kan je view misschien geen of niet complete data terug krijgen.
Daarom maak ik dus ook gebruik van async await.

### Model
Om verschillende data op te slaan in de database in een collection, gebruik ik models om de stucuur van zo'n collection te bepalen.
In deze "Model" kan je properties bepalen en wat voor datatype die property moet zijn.
Hieronder een voorbeeld van mijn Review Model.
```js
const ReviewSchema = new Schema({
	restaurant_slug: String,
	rating: Number,
	remark: String,
	anon: Boolean,
	created: {type: Date, default: Date.now},
	user: { type: Schema.Types.ObjectId, ref: 'User' }
});
```
## Frontend
Voor frontend heb ik bij het formulier de progressive enhancement toegepast door vibratie toe te voegen bij de rating input op devices waar dit supported is. Om gebruik te maken van de vibratie moet deze eerst handmatig aangezet worden via de "gebruik trilling" knop. De browser wil eerst een interactie hebben voordat hij dingen zoals geluid, video's en vibraties activeert of afspeelt. Dit heeft Chrome als strengere regel toegevoegd, omdat er dus websites waren die dit gingen misbruiken om de aandacht van de gebruiker te trekken. 

Zoals net vermeld is de vibratie niet supported bij elk device. Bij IOS heb je namelijk geen vibratie API die de browser kan gebruiken. Daarom doe ik in de frontend javascript ook nog eens een dubbele check voor het desbetreffende device die API heeft en die ook toegankelijk is. Als deze er niet is, blijft de button hidden en wordt de trilling functie niet uitgevoerd. Dit heeft verder geen invloed op de werking van het formulier. Dus dan zou je kunnen concluderen dat deze voldoet aan progressive enhancement
### formulier
![image](https://user-images.githubusercontent.com/82333022/158714433-98b6c358-bbd2-4ab1-be52-06f48a5e773d.png)
![image](https://user-images.githubusercontent.com/82333022/158714409-1e52a249-6fc0-4438-aa66-7491ed62bcaa.png)

