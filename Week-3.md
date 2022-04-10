## Visual Studio Code

### Thema + Colors
Zelf gebruik ik Visual Studio Code al 5/6 jaar, dus heb ik niet echt verder research gedaan naar verschillende thema's en kleuropties voor dit project, omdat ik dit al heb gedaan. Ik heb wel een klein lijstje met de thema en opties die ik gebruik voor mijn Visual Studio Code.
Thema:
- Material Dark Soda
- VSCode Icons
- Git bash Terminal

### Extensies
Wel heb ik gekeken naar verschillende extensies die mij kunnen helpen bij het schrijven van code. Deze lijst bestaat uit bestaande extensies die ik al had en nieuwe die specifiek voor dit project zijn geïnstalleerd.

**Nieuwe extensies:**
- Handlebars
- Handlebars Snippets
- Express Snippets
- Expressjs Snippets
- ExpressJs 4 Snippets
- Nodejs Snippets
- Mongo Snippets


**Bestaande extensies:**
- HTML Snippets
- HTML CSS Support
- StandardJS
- JavaScript (ES6) code snippets
- tabnine (Wordt gebruikt om te voorspellen wat je als volgende woord/variabel zou kunnen typen)
- RDoc README Previewer (Wordt gebruikt om de readme te kunnen previewen)

## Coding Standards
Om ervoor te zorgen dat mijn code netjes en consistent is, maak ik gebruik van bepaalde extensies en linters.

### Linting
Er zijn verschillende soorten linters. Een paar van de bekendste linters zijn: JSLint, JSHint en ESLint.
Ik ben dus tussen deze 3 linters gaan onderzoeken welke het beste past mij bij.
JSLint viel eigenlijk wel gelijk af om het feit dat je eigenlijk geen configuraties kon maken en je eigen regels kan toepassen.
Dus ben ik verder gaan kijken tussen JSHint en ESLint.

Het eerste wat mij gelijk opviel is dat ESLint 7.7miljoen keer wordt gebruikt in vergelijking tot 283 duizend.
Dat betekent niet perse dat ESLint gelijk beter is, maar het laat wel zien dat veel meer mensen gebruik ervan maken en dat de support ook veel groter is.
Los daarvan ben ik er ook achtergekomen dat ESLint veel meer opties heeft in vergelijking met JSHint. Er zijn dus bepaalde rules die niet in andere linters voor komen en je kan de linter extenden met plugins om bijvoorbeeld ook de fromatting te doen.

Daarom heb ik gebruik gemaakt van Eslint. Los van de hierboven benoemde punten kende ik ESLint zelf al en werd de linter ook al veel besproken bij de studenten. Dus dit versterkte mijn keuze voor ESLint ook.
Mijn settings voor de linter zijn als volgt.
```json
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["off", "double"],
        "indent": ["error", "tab"]
    }
```
Deze regels zorgen ervoor dat ik een semicolon op de juiste plekken plaats. De quotes altijd double quotes moeten zijn, maar dit vond ik op het moment niet zo fijn dus heb ik die uitgeschakeld voor dit moment. En als laatst dat ie zorgt dat mijn code ook goed genest is met in tab naar rechts.

### Formatting
Als formatter maak ik gebruik van Prettier en deze extend ik ook aan mijn linter(Eslint), zodat wanneer ik mijn code opsla, deze ook gelijk wordt geformat naar de regels van mijn code, dus 1 tab inspringen en een semicolon waar deze nodig is.

```json
{
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
    },
    "eslint.validate": ["javascript"]
}
```

## CSS Preprocessors

Voor dit project maak ik voor de CSS gebruik van een CSS preprocessor.
Een CSS preprocessor extend eigenlijk de basis functionaliteit van normale css met extra functionaliteiten met behulp van een scripting taal. Er zijn verschillende css preprocessors, zoals: Sass, Less en Stylus om maar even de populairste op te noemen. Deze hebben elk hun eigen scripting taal/syntax.

Maar als je kijkt naar de functionaliteiten van deze preprocessors, lijken deze best wel veel op elkaar. Ze kunnen allemaal gebruik maken van variablen:
Sass
```scss
$mainColor: #0982c1;
 
body {
  color: $mainColor;
}
```

Less
```less
@mainColor: #0982c1;
 
body {
  color: @mainColor;
}
```

Stylus
```styl
mainColor: #0982c1;
 
body {
  color mainColor;
}
```

Ze kunnen ook allemaal gebruik maken van nesting op dezelde manier. Dus omdat deze functionaliteiten best hetzelfde zijn, ben ik gaan kijken welke het meest populair en integrated is bij andere developers. En van deze 3 preprocessors en eigenlijk alle preprocessors is Sass de bekendste en meest gebruikte preprocessor die wordt gesupport door een hele grote en actieve community. Ook wordt sass veel gebruikt in populaire frontend frameworks.
Dus om deze reden heb ik er voor gekozen om ook sass te gebruiken.

Hoe ik mijn sass/scss gebruik in plaats van css.
```scss
$body-color
```
in plaats van
```css
var(--body-color)
```

En hier een voorbeeld hoe ik de nesting heb toegepast.
```scss
header{
    position: fixed;
    bottom:0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    height: $footer-height;
    padding: 10px 20px;
    background-color: $header-color;
    box-shadow: 0px 0px 2px black; 
    z-index: 99;

    ul {
        display: flex;
        justify-content: space-evenly;
        width: inherit;
        gap: 0.5em;

        li {
            position: relative;
            padding: 5px 10px;
            height: 50px;
            width: 50px;
            background-color: $btn-color;
            border-radius: 50%;
            
            a{
                color: black;
                display: grid;
                place-items: center;
                height: 100%;
                width: 100%;
            }
```

En dit wordt dan omgezet naar standaard CSS. Om de Sass van mijn project te compilen(omzetten) naar CSS maak ik gebruik van node-sass. Ik heb een script in mijn package.json staan die ik tijdens het programmeren run, zodat ik alleen op hoef te slaan en dan wordt de Sass gecompiled.

```json
"scripts": {
    ---,
    ---,
    "sass": "node-sass --watch resources/sass/app.scss -o public/css --output-style compressed",
},
```

## Backend
Om mijn functie uit te werken ben ik gaan kijken naar het gebruik van forms en request. Om de data uit mijn formulier te halen maak ik gebruik van de body-parser package. De informatie komt dan in de body van het request object in je route. 

Verder heb ik het routersysteem heb ik iets verder uitgewerkt en verder opgesplitst voor een nog betere MVC structuur door voor elke pagina een andere "controller" file aan te maken. Zodat ik gelijk weet in welk bestand ik moet zijn als ik iets wil aanpassen.

## Frontend
Bij het maken van de views met express-handlebars en Sass heb ik ook frontend javascript toegevoegd voor een kleine micro interactie, wanneer je een restaurant toevoegt aan je favorieten. Het hartje doet dan een kleine animatie.
