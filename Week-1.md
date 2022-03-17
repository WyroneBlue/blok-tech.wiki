## Git Research

## Concept
Mijn concept is een restaurant test matching app, waarbij je dus met andere mensen restaurants kan bezoeken die op dezelfde plek willen eten. Dit hoeft niet per se een date te zijn, maar kan natuurlijk ook vriendschappelijk. 

_**Voor dit concept heb ik een paar Job Stories geschreven:**_

### Job Stories
* Wanneer ik **een restaurant heb gekozen**, wil ik **de route weten**, zodat **ik weet waar ik heen moet**.
* Wanneer ik **zin heb in een bepaald gerecht**, wil ik **filteren op het gerecht waar ik zin in heb**, zodat **ik restaurants kan zien die het gerecht hebben**.
* Wanneer ik **een nieuw restaurant wil proberen**, wil ik **kijken of andere mensen ook willen iets nieuws willen proberen**, zodat **ik het restaurant met andere mensen samen kan proberen**.
* Wanneer ik **naar een restaurant ben geweest**, wil ik **het restaurant kunnen raten**, zodat **ik kan bijhouden welke restaurants ik lekker vind**.
* Wanneer ik **gematcht ben met iemand**, wil ik **die persoon een bericht kunnen sturen**, zodat **ik een afspraak zou kunnen maken**.

Voor de individuele opdracht moeten we 1 feature maken. En de Job Story die daar bij hoort, is: 
"* Wanneer ik **naar een restaurant ben geweest**, wil ik **het restaurant kunnen raten**, zodat **ik kan bijhouden welke restaurants ik lekker vind**."

### Requirements List
* Register/loginsysteem
* Routekaart/verwijzing
* Matchingsysteem
* Een ratingsysteem
* Een berichtsysteem
* Restaurant toevoegen/Todo

Ik hoef nu dus alleen het ratingsysteem te maken, omdat we maar 1 feature hoeven te maken.

### Doelgroep
De doelgroep van de Matchtaurant app is minimaal jongeren vanaf 16 jaar tot jongvolwassenen die interesse hebben in het bezoeken van nieuwe restaurants en cafe's en daarbij ok graag nieuwe mensen willen ontmoeten. De minimale leeftijd hoort erbij omdat we niet willen hebben dat kinderen van 9/10/11 zomaar iedereen gaan ontmoeten, vooral omdat kinderen steeds jonger een telefoon hebben. 

### Concept Research
[De Suppr App](http://www.suppr-app.com/) heeft/had ook een soortgelijk concept, waarbij je bepaalde restaurants/cafe's waar je bent geweest kan reviewen en met mensen kunt connecten die dezelfde restaurants als jij willen bezoeken. Een goed iets wat zij hebben gedaan, is ervoor zorgen dat je bepaalde functionaliteiten ook kunt doen zonder in te loggen. Waar ik denk dat er verbeteringen liggen, is in het loginsysteem zelf, want je moest via facebook inloggen en dit moet eigenlijk een vrije keuze zijn.

 
### Wireframe/Design
Bij Blok Tech gaat het minder om het design en meer om de functionaliteit. Ondanks dit wil ik toch een mooi en strak design hebben die ik kan gaan uitwerken. Voor het design heb ik gekozen voor iets wat makkelijk te gebruiken lijkt. En voor de kleuren heb ik gekozen voor 2 tinten geel en wit, omdat ik wil dat de app veel aandacht krijgt. En geel is een kleur die daarvoor kan zorgen https://jenndavid.com/colors-that-influence-food-sales-infographic/

![Restaurant Detail](https://user-images.githubusercontent.com/82333022/157040211-d40792ff-c227-4e08-89b7-460316a8b94a.png)
![Restaurant All Reviews](https://user-images.githubusercontent.com/82333022/157040224-3ee0681c-2eaf-40b2-a2e3-849afecf22b8.png)
![Restaurant Review](https://user-images.githubusercontent.com/82333022/157040233-911ecf3a-29b2-4684-b2d7-bd7b07686897.png)

## Backend
De applicatie gaat voor de backend gebruik maken van NodeJS. NodeJS is een backend Javascript omgeving die Javascript buiten de browser om kan runnen. Dit is best handig, want als je bij je frontend ook vooral javascript gebruikt hoef je niet per se meerdere talen te gebruiken, maar gebruik je dus Javascript voor de frontend en voor de backend. Voor NodeJS gebruik ik ook het 'Express' framework. Deze is heel handig voor het opzetten van een server en routersysteem.

Voor de NodeJS en Express met er ook gebruik gemaakt worden van verschillende packages die handig zijn voor de app zelf en voor de development "devDependencies". Nodemon is bijvoorbeeld een van de eerste dependencies die we hebben gebruikt om de JS bestanden te "watchen", zodat ik tijdens het programmeren niet elke keer de pagina hoef te refreshen. Nodemon kan ik runnen door "nodemon server.js" te runnen of in het kort "npm run dev". Dit is wel alleen voor lokaal, want in production moet "node server.js" of npm start gerund worden.

## Frontend
Voor frontend gaan we ons focussen op het schrijven van goede en moderne Javascript(ES6) en het gebruik van "Progressive Enhancement". Progressive enhancement is eigenlijk een bepaald soort functie of element dat de experience van de gebruiker beter kan maken, maar dat het zonder de functie nog steeds kan blijven werken. Dit zal dus op een of andere manier ook toegepast moeten worden in de applicatie.
