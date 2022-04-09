## Markdown en Readme
Om de documentatie van het project in de wiki en de korte samenvatting in de readme te schrijven, wordt er gebruik gemaakt van Markdown language.
Markdown is een hele lichte markup language. Dit is handig voor mensen die niet heel makkelijk HTMLkunnen schrijven. Voor de mensen die dit wel kunnen, kunnen nog steeds HTML schrijven in een markdown bestand.


## Version Control Strategie
Voor dit project maak ik gebruik van git om mijn voortgang geregeld bij te houden en aanpassingen terug te draaien als dit nodig zal zijn. Na elke werkende aanpassing, zal ik mijn aanpassingen committen en pushen naar git. Dit zorgt ervoor dat elke versie die op Github staat werkend is. Ik ben wel blij dat ik al redelijk goed kan omgaan met git en markdown door voorgaande projecten en opleiding, zodat ik daar niet echt heel veel aandacht aan hoefde te besteden.

### Command Line Interface
Om commands te runnen, zoals: npm packages installeren, commits te maken en scripts te runnen maak ik gebruik van de Visual Studio Code integrated Git bash. Deze gebruik ik eigenlijk altijd en nooit problemen mee gehad, dus ik heb geen reden gehad om te switchen naar iets anders.


## Backend
Om dit concept te realiseren, wordt er voor de backend gebruik gemaakt van NodeJS in combinatie met Express om de server op te zetten en de routes in te stellen. 
Om een goede structuur aan te houden maak ik gebruik van een MVC structuur die wordt gebruikt bij heel veel verschillende talen. Dit houdt in dat je routes, functies en views allemaal opgesplitst zijn in verschillende bestanden. Dit is goed voor de leesbaarheid, goed te navigeren, maar ook makkelijker te debuggen.

Hierna ben ik dus begonnen met de lege views te maken met de titel van de pagina of alles wel goed verliep en het routersysteem ook goed werkte. En om te kijken of de variabelen goed werden doorgegeven naar de views testte ik dit met hardcoded objects die nog niets uit de database kwamen, maar gewoon uit de route/functie zelf.

## Frontend
Voor de frontend views mogen we dus een template engine naar keuze gebruiken. Een template engine kan je gebruiken om data, die verstuurd is vanaf de backend server, dynamisch in te laden in je HTML met een speciale syntax, zodat bijvoorbeeld een ingelogde user niet "Hallo user" ziet, maar "Hallo Ymaro Blue" ziet, zonder dat dit hardcoded in de HTML staat.

Ik heb naar verschillende template engines gekeken, zoals: Blade, EJS en Handlebars.
Blade ken ik toevallig van een PHP framework Laravel die ik gebruik, dus dat vond ik wel grappig om even naar te kijken. Uiteindelijk bleek dit niet dezelfde Blade te zijn. Dus heb ik dit maar achterwege gelaten.

Dus daarna ben ik verder gaan kijken naar EjS en Handlebars.
Als ik kijk naar de documentatie van ejs om te gebruiken in combinatie met express, lijkt dit veel makkelijker om op te zetten dan hbs.

Maar als ik dan kijk naar de syntax die voor ejs gebruikt wordt lijkt deze voor mij persoonlijk heel onoverzichtelijk. De manier hoe je loops maakt en variablen displayt op EJS:

```ejs
<ul>
    <% users.forEach(function(user) { %>
        <li>
            <h2><%= user.username%></h2>
            <p><%= user.name%></p> 
        </li>
    <% }); %>
</ul>
```
en

```ejs
<p><%= name %></p>
```

Vind ik dus veel onoverzichtelijker dan hoe je dat schrijft in Handlebars:
```hbs
<ul>
    {{#each users}}
        <li>
            <h2>{{ username }}</h2>
            <p>{{ name }}</p>
        </li>
    {{/each}}
</ul>
```
en

```hbs
<p>{{ name }}</p>
```

Dus uiteindelijk heb ik dus toch gekozen voor Handlebars. Ik zag wel dat deze iets lastiger was om werkend te krijgen, maar ik wilde mezelf ook een beetje een challenge geven.

Voor de views maak ik dus gebruik van Handlebars en dan specifiek de package "express-handlebars". Deze package is beter te combineren met express en maakt de opzet van originele Handlebars korter en simpeler. "express-handlebars" wordt gebruikt om dynamische views te returnen als je naar een bepaalde route gaat.
Wat ook erg handig is bij express-handlebars is de manier hoe je partials kan toevoegen en dus eigenlijk 1 main template maakt, waardoor je de head en navigatie maar 1 keer hoeft toe te voegen.

```hbs
<!DOCTYPE html>
<html lang="en">
{{> head }}
<body>
    {{> nav }}
    <main>
        {{{body}}}
    </main>
    {{!-- {{> footer }} --}}
    <script src="/public/js/app.js"></script>
</body>
</html>
```

En de onderstaande navigatie wordt dan bij de ```{{> nav}}``` ingeladen
```html
<header>
    <ul>
        <li>
            <a href="/"><img src="/public/images/icons/home.svg" alt="Home icon"></a>
        </li>
        <li>
            <a href="/restaurants"><img src="/public/images/icons/restaurants.svg" alt="Restaurant icon"></a>
        </li>
        <li>
            <a href="/matches"><img src="/public/images/icons/matches.svg" alt="Matchcards icon"></a>
        </li>
        <li>
            <a href="/messages"><img src="/public/images/icons/msg.svg" alt="Message icon"></a>
        </li>
        <li>
            <a href="/profile"><img src="/public/images/icons/profile.svg" alt="Profile icon"></a>
        </li>
    </ul>
</header>
```

En de plek van de ```{{{ body }}}``` is de view die wordt geladen die in een route staat, maar dat is dan alleen de body zonder head, header, navigatie of footer.
