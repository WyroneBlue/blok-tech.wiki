## Version Control Strategie
Voor dit project maak ik gebruik van git om mijn voortgang geregeld bij te houden en aanpassingen terug te draaien als dit nodig zal zijn. Na elke werkende aanpassing, zal ik mijn aanpassingen committen en pushen naar git. Dit zorgt ervoor dat elke versie die op github staat werkend is.

## Backend
Om dit concept te realiseren, wordt er voor de backend gebruik gemaakt van NodeJS in combinatie met express om de server op te zetten en de routes in te stellen. Verder wordt er gebruik gemaakt van body-parser en express-handlebars. De body-parser package wordt gebruikt om data uit een request te halen en de express-handlebars wordt gebruikt om dynamische views te returnen als je naar een bepaalde route gaat.

Als laats maak ik ook gebruik van nodemon om de js bestanden te "watchen", zodat ik tijdens het programmeren niet elke keer de pagina hoef te refreshen. Nodemon kan ik runnen door "nodemon server.js" te runnen of in het kort "npm run dev". Dit is wel alleen voor lokaal, want in production moet "node server.js" of npm start gerund worden.

## Frontend