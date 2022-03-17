## Markdown en Readme
Om de documentatie van het project in de wiki en de korte samenvatting in de readme te schrijven, wordt er gebruik gemaakt van Markdown language
Markdown is een hele lichte markup language. Dit is handig voor mensen die niet heel makkelijk hmtl kunnen schrijven. Voor de mensen die dit wel kunnen, kunnen nog steeds html schrijven in een markdown bestand.


## Version Control Strategie
Voor dit project maak ik gebruik van git om mijn voortgang geregeld bij te houden en aanpassingen terug te draaien als dit nodig zal zijn. Na elke werkende aanpassing, zal ik mijn aanpassingen committen en pushen naar git. Dit zorgt ervoor dat elke versie die op github staat werkend is. Ik ben wel blij dat ik al redelijk goed kan omgaan met git en markdown door voorgaande projecten en opleiding, zodat ik daar niet echt heel veel aandacht aan hoefde te besteden.

### Command Line Interface
Om commands te runnen, zoals: npm packages installeren, commits te maken en scripts te runnen maak ik gebruik van de Visual Studio Code integrated Git bash. Deze gebruik ik eigenlijk altijd en nooit problemen mee gehad, dus ik heb geen reden gehad om te switchen naar iets anders.


## Backend
Om dit concept te realiseren, wordt er voor de backend gebruik gemaakt van NodeJS in combinatie met express om de server op te zetten en de routes in te stellen. 
Om een goede structuur aan te houden maak ik gebruik van een MVC structuur die wordt gebruikt bij heel veel verschillende talen. Dit houdt in dat je routes, functies en views allemaal opgesplitst zijn in verschillende bestanden. Dit is goed voor de leesbaarheid, goed te navigeren, maar ook makkelijker te debuggen.

Hierna ben ik dus begonnen met de lege views te maken met de titel van de pagina of alles wel goed verliep en het routersysteem ook goed werkte. En om te kijken of de variabelen goed werden doorgegeven naar de views testte ik dit met hardcoded objects die nog niets uit de database kwamen, maar gewoon uit de route/functie zelf.

## Frontend
Voor de frontend views mogen we dus een template engine naar keuze gebruiken. Een template engine kan je gebruiken om data, die verstuurd is vanaf de backend server, dynamisch in te laden in je html met een speciale syntax, zodat bijvoorbeeld een ingelogde user niet "Hallo user" ziet, maar "Hallo Ymaro Blue" ziet, zonder dat dit hardcoded in de HTML staat.

Ik heb naar verschillende template engines gekeken, zoals: Blade, EJS en Handlebars.
Blade ken ik toevallig van een php framework Laravel die ik gebruik, dus dat vond ik wel grappig om even naar te kijken. Uiteindelijk bleek dit niet dezelfde Blade te zijn. Dus heb ik dit maar achterwege gelaten.

Daarnaast keek ik naar EJS, omdat die vooral in de slides werd gebruikt, maar de syntax om de variabelen te displayen met `<%= name %>` vond ik helemaal niks. Dus uiteindelijk heb ik dus toch gekozen voor handlebars. Ik zag wel dat deze iets lastiger was om werkend te krijgen, maar ik wilde mezelf ook een beetje een challenge geven.
Voor de views maak ik dus gebruik van handlebars en dan specifiek de package "express-handlebars". Deze package is beter te combineren met express en maakt de opzet van originele handlebars korter en simpeler. "express-handlebars" wordt gebruikt om dynamische views te returnen als je naar een bepaalde route gaat.