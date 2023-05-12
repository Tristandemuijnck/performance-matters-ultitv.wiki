# Setup
De bouwfase van dit project is begonnen met het opzetten van het project. Hier wordt gebruik gemaakt van de volgende commands:
* `npm init`
* `npm install express ejs nodemon dotenv`

Vervolgens hebben we de basis code in de server.js file gezet. Hieronder valt het importeren van benodigde functies uit packages, het instellen van de server en het opzetten van een index get.

```javascript
import express from "express";
import bodyParser from "body-parser"
```

```javascript
const server = express();

server.set("view engine", "ejs")
server.set("views", "./views")
server.set("port", process.env.PORT || 8000)

server.use(express.static("public"))
server.use(bodyParser.json())
server.use(bodyParser.urlencoded({extended: true}))

server.listen(server.get("port"), () => {
    console.log(`Application started on http://localhost:${server.get("port")}`)
})
```

```javascript
server.get("/", async (req, res) => {
    res.render("index")
})
```

Daarnaast hebben we de mappenstructuur opgezet met daarin:
* **Public** folder voor _assets_, _fonts_, _scripts_ & _styles_.
* **Views** folder voor alles wat te maken heeft met pages. Denk hierbij aan een _modules folder_, _partials folder_ en een _index.ejs_ file.
* **.gitignore** file om ervoor te zorgen dat de een aantal files en folders niet mee worden gestuurd met een commit, zoals de _node_modules_ folder.
<br>
De rest van deze bouwfase wikipage is verdeeld over de individuele teamleden. Hier wordt uitgelegd wat er is gemaakt en hoe. 

***

# [Tristan](https://github.com/Tristandemuijnck)

## Projectgrenzen
Ik ben binnen dit project verantwoordelijk voor de volgende onderdelen:
* Players list
* Extra player info
* Responsive ondersteuning van bovenstaande punten

Ook ben ik als losstaand project bezig met het maken van de api waar data binnen dit project op is gebaseerd. 
<br>
Voor extra info over de api heb ik een [aparte wiki](https://github.com/Tristandemuijnck/Ultitv-api/wiki/Bouwen) geschreven.

## Player list - static data
Ik werk binnen dit project volgens het mobile first principe. Dit houdt in dat ik tijdens het stylen van de website begin met de mobiele versie. Vervolgens voeg ik styling toe voor grotere schermen.

De player list is onderverdeeld in 2 delen. De players van team 1 en de players van team 2. Elke player krijgt een eigen card, of in dit geval een 'row', met daarin het rugnummer, de naam en de statistieken van de player tijdens de wedstrijd. Ik heb niet meteen gebruik gemaakt van dynamische data uit de api, omdat deze data nog niet beschikbaar was.

```html
<!-- Player row -->
<div class="player-card">
	<div class="card-left">
		<p class="player-number">1</p>
		<p class="player-name">John Smith</p>
	</div>
	<div class="card-right">
		<div class="actions">
			<p class="action goal">1</p>
			<p class="action assist">2</p>
			<p class="action block">0</p>
			<p class="action turnover">2</p>
		</div>
	</div>
</div>
```

## Modules
Tijdens het maken van de player list ben ik er achter gekomen dat het handig is om beide teams van elkaar gescheiden te houden. Dit zorgt ervoor dat het schuiven binnen de layout makkelijker wordt. 

Een handige manier om dit op te lossen is het maken van modules. Ik heb hiervoor de volgende modules aangemaakt:
* TeamOne - Module voor alle spelers uit team 1.
* TeamTwo - Module voor alle spelers uit team 2.
* Actions - Module voor de statistieken van een speler tijdens een wedstrijd.

Het plaatsen van een module binnen html code gaat als volgt: 
```javascript
<%- include('./modules/Players/TeamOne') %>
```

## Player list - dynamic data
Binnen het api project heb ik vooruitgang geboekt wat betreft het op kunnen halen van player data. Deze api data kan ik nu gaan gebruiken om de player list dynamisch te maken. 

Ten eerste begin ik met het aanmaken van een variabele voor de basis url van de api. 
```javascript
// Api url
const apiUrl = "https://ultitv-api.netlify.app/api/v2"
```

Vervolgens maak ik gebruik van een functie om de data op te halen uit de api. 
```javascript
// Api call function
async function dataFetch(url) {
    const data = await fetch(url)
        .then((response) => response.json())
        .catch((error) => error)
    return data
}
```

Binnen de get van de index route maak ik vervolgens een aantal variabele aan waar de basis url van de api wordt samengevoegd met de gewenste endpoint van de api. Vervolgens stuur ik deze data mee naar de index.ejs.
```javascript
server.get("/", async (req, res) => {
    const gameData = await dataFetch(`${apiUrl}/games?id=111`)
    const playerData = await dataFetch(`${apiUrl}/players`)
    const gameStats = await dataFetch(`${apiUrl}/stats?id=111`)

    res.render("index", { gameData, playerData, gameStats })
})
```

Met deze data kan ik nu per speler het rugnummer, de naam en de statistieken weergeven.
<br><br>
Als eerst maak ik gebruik van de `filter` functie binnen javascript. Deze functie zorgt ervoor dat ik een nieuwe array kan maken met de data die ik wil hebben. In het geval van de team 1 players list zijn dit alle spelers die bij team 1 horen.

```javascript
const team1Players = playerData.players.filter(player => player.team.name === gameData.games[0].team1.name)
```
Ten tweede kan ik aan de slag gaan met het loopen door deze nieuw gemaakte array. Binnen de module 'TeamOne' wil ik het rugnummer en de naam van de speler weergeven. Dit kan ik bereiken met behulp van een `forEach` loop op de 'team1Players' array. 

```javascript
<% team1Players.forEach(player => { %>
	<div class="player-card">
		<div class="card-left">
			<p class="player-number"><%- player.jerseyNumber %></p>
			<p class="player-name"><%- player.name %></p>
		</div>
		<div class="card-right">
			<div class="actions">
				<%- include('./actions', { player:player, gameStats }) %>
			</div>
		</div>
	</div>
<% }) %>
```

### Actions data
De actions data heb ik in een aparte module in elkaar gezet. Dit houdt de code overzichtelijk en makkelijk aan te passen. Ik kan het player object en de benodigde statistieken json meegeven met de volgende line code:

```javascript
// TeamOne.ejs
<%- include('./actions', { player:player, gameStats }) %>
```

Binnen Actions.ejs maak ik voor elke statistiek een variabele aan. 
* Goals - Het ophalen van het totaal aantal goals per speler in een wedstrijd wordt gedaan met de `filter` functie. Vervolgens gebruik ik `.length` om het aantal elementen binnen de array bij elkaar op te tellen, om zo tot een totaal aantal goals te komen. 
* Assists - Dit zelfde principe pas ik toe voor het berekenen van het aantal assists.
```javascript
let goal = gameStats.stats[0].point.filter(pt => pt.scoredBy.id === player.id).length
let assist = gameStats.stats[0].point.filter(pt => pt.assistBy.id === player.id).length
```

Het berekenen van blocks en turnovers is iets complexer, omdat dit velden betreft die uit meerdere waardes kan bestaan. 
<br><br>
Ik gebruik de `reduce` functie om de waardes binnen de array bij elkaar op te tellen. De waarde is afhankelijk van het feit dat er een block heeft plaatsgevonden. Als er een block heeft plaatsgevonden wordt er gekeken naar hoeveel blocks er zijn gedaan. Dit wordt gedaan met behulp van de `filter` functie in combinatie met de `.length` functie, net zoals dat wordt gedaan bij de goals en assists. Voor turnovers geldt hetzelfde principe, `reduce` om op te tellen en `filter` om het aantal te vinden om op te tellen.

```javascript
let block = gameStats.stats[0].point.reduce((count, pt) => {
    return (pt.blockPlayers ? count = count + pt.blockPlayers.filter(bp => bp === player.id).length : count = 0)
}, 0)

let turnover = gameStats.stats[0].point.reduce((count, pt) => {
    return (pt.turnoverPlayers ? count = count + pt.turnoverPlayers.filter(tp => tp === player.id).length : count = 0)
}, 0)
``` 
Nu alle variabele een juiste waarde hebben gekregen kan ik beginnen met het printen van deze statistieken. Ik maak een array aan van 'actions'. Hierin staan de 4 verschillende variabelen. 

```javascript
const actions = ["goal", "assist", "block", "turnover"] 
```

Deze waardes binnen de array gebruik ik vervolgens in een `forEach` loop. Reden voor de array is het efficient maken van de foreach loop. Het is de bedoeling dat statistieken die een waarde hebben van 0, doorzichtig worden. Dit bereik ik met het gebruiken van een if statement om te checken of het getal hoger is dan 0. Ook maak ik gebruik van de `eval` functie. Deze zorgt ervoor dat ik strings om kan zetten naar bruikbare variabele. Dit zorgt ervoor dat ik maar 1 if statement hoef te schrijven i.p.v. 1 voor elke statistiek.

```javascript
actions.forEach(action => {
    if (eval(action) > 0) { %>
        <p class="action <%- action %>"><%- eval(action) %></p>
    <% } else { %>
        <p class="action <%- action %> reduced-opacity"><%- eval(action) %></p>
    <% }
})
```

## Player facts modal
Ik heb de player facts modal gemaakt met behulp van de `dialog` tag in html. Deze zorgt ervoor dat ik op een simpele manier een modal kan maken. Het modal component wordt in de `forEach` loop van de player card gezet, en het player object wordt meegestuurd met het component.

```
<%- include('./FactsModal', { player }) %>
```

Vervolgens gebruik ik een `if` statement om te checken of er facts beschikbaar zijn voor een speler. Als dit niet het geval is komt de tekst 'No facts available' tevoorschijn. Als er wel facts beschikbaar zijn wordt er met een `forEach` loop door de verschillende facts gelooped. In de facts card wordt dan de vraag en het antwoord weergegeven. 

```javascript
<div class="dialog-content">
            <% if (player.facts.length > 0){ %>
                <% player.facts.forEach(fact => { %>
                    <div class="fact-group">
                        <div class="fact-title">
                            <p><%- fact.question.title %></p>
                        </div>
                        <div class="fact-answer">
                            <p><%- fact.answer %></p>
                        </div>
                    </div>
                <% }) %>
            <% } else { %>
                <div class="fact-group">
                    <div class="fact-title">
                        <p>No facts available</p>
                    </div>
                </div>
            <% } %>
        </div>
```



***

# [Siem](https://github.com/Siem-P)

## Projectgrenzen

In dit project heb ik aan de volgende onderdelen gewerkt:
* Forms & serverside script voor de afhandeling (samen met Tristan)
* Gescoorde punten


## Scored Points - Static version

In de Hi-fi schets heb nagedacht over hoe het compact weergeven van gescoorde punten zou kunnen werken. Na het maken van de schets ben ik begonnen van met het bouwen van de `section` waarin alle elementen die ik nodig had van te pas zouden komen.

In de scoreboard staan punten die gescoord worden. In eerste instantie was het de bedoeling dat de spelernamen weergegeven op elk een nieuwe regel en met  Jersey nummer + een icoontje voor het visualiseren van een **Offensive point** of **Defensive point**. Uiteindelijk zijn deze er niet bijgekomen. Het scoreboard is onderverdeeld in 3 onderdelen. Als wrapper is er een grid-container waarmee controle is over de rest van de elementen. Dan komt het speler kaartje, in het midden een bulletpoint om te laten zien dat er een nieuw punt gemaakt is. En aan de rechter zijde de score huidige na het maken van een nieuw punt.

![image](https://github.com/Tristandemuijnck/performance-matters-ultitv/assets/64197688/97cf441c-cea2-4461-a9f7-a15cc198b78d)

Daarnaast zou elk punt voorzien worden van de minuut waarop het punt gescoord wordt. 

## Modules 

Aan de hand van [Tristan zijn manier van werken met modules](https://github.com/Tristandemuijnck/performance-matters-ultitv/wiki/Bouwen#modules) en het scheiden van stukken code heb ik ook modules gebruikt voor de componenten. Dit zorgte voor makkelijke implementatie van stukken code en houdt het hoofd bestand erg overzichtelijk.

Dit is nogmaals voor andere stukken code ook gebruikt, bijvoorbeeld:

* Scoreboard
* Formulieren - Voor het maken van nieuwe players, teams, facts & questions.

Voor de forms hebben we een snelle oplossing gebruikt en elk formulier bij elkaar gezet. Dit was niet helemaal de bedoeling, deze moeten eigenlijk ieder een eigen plek krijgen op de website.

![image](https://github.com/Tristandemuijnck/performance-matters-ultitv/assets/64197688/338a615c-bebe-461f-9ae1-a3839d0334d9)

## Scoreboard - upgrade naar dynamische Data

Na het maken van de statische versie is het tijd om te upgraden naar wat dynamische data. Hiervoor heb ik de API nodig en wat variabelen. Ik kan gebruik maken van al een voor gedefiniëerde variabele die ergens anders voor wordt gebruikt, om ook mijn compononent te voorzien van data.

Hiervoor moest ik eerst de data fetchen uit de API. Met deze URL:

```JavaScript
// Api url
const apiUrl = "https://ultitv-api.netlify.app/api/v2"
```

Met een functie kan ik daarna de data uit de API halen en in een variabele genaamd data stoppen.

```JavaScript
// Api call function
async function dataFetch(url) {
    const data = await fetch(url)
        .then((response) => response.json())
        .catch((error) => error)
    return data
}
```

Verder maak ik gebruik van een eerder gebruikt variabel `const gameStats` aan om de data die ik nodig heb hier in te zetten. Deze variabel is nu gevuld met data uit de API.

![image](https://github.com/Tristandemuijnck/performance-matters-ultitv/assets/64197688/0f1b6f09-1593-4748-a868-e85e7bba8572)

Vervolgens wordt deze gerendered naar de index en kan ik gebruik maken van deze data. In de `gameStats` variabel zit nu al deze data en ik wil graag alles onder het **point** object gebruiken. 

![image](https://github.com/Tristandemuijnck/performance-matters-ultitv/assets/64197688/0965c409-2228-48c2-8bbd-86fab7152143)


## Formulieren & backend

Voor het maken van de formulieren hebben we ook API data gebruikt. In het formulier voor het maken van nieuwe **Questions** & **Facts **, worden data gebruikt van bestaande questions, teams & players. 


# [Elina](https://github.com/elina2022)
## Projectgrenzen
Ik heb gedurende dit project gewerkt aan de header, gamescore en de navigatie.

## Werkwijze
Ik heb deze componenten elk één voor één in de mobiele versie gebouwd. Dit vond ik erg handig werken omdat ik daarna makkelijk kom ombouwen naar de tablet en desktop versie in plaats van juist naar een kleiner scherm. Toen ik dat ging doen heb ik gebruik gemaakt van media queries in CSS. [Hier](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L55) heb ik bijvoorbeeld een media query met een range tussen 48 en 90rem. Die wordt gebruikt voor het tablet design.

## Header
Het ontwerp van de header bestond uit het Commentary Source-logo en verschillende tags over de game, zoals de divisie en de naam. Vanwege beperkte schermruimte moest het ontwerp dynamisch zijn. Om dit effect te bereiken, heb ik ervoor gezorgd dat de li's (tags) naast elkaar werden geplaatst met behulp van '[white-space: nowrap;](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L126)'. Doordat deze in een container zaten waar een [overflow: hidden;](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L100) op zat, overflowde ze niet tot de rand van de pagina.

Om de tekst heen en weer te laten bewegen, heb ik gebruik gemaakt van een [keyframe](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L113-L123). Ik heb 'transform: translateX(0)' toegepast op 0% en 100%, en 'transform: translateX(-20%)' op 50%. Vervolgens heb ik deze keyframe als [animatie](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L110) toegepast op de ul binnen de container. Door de waarde 'infinite' hieraan toe te voegen, blijft de animatie constant bewegen.


## Gamescore
De gamescore was compleet statisch en er hoefde ook geen JavaScript op worden toegepast. Ik heb hier dus enkel de elementen (vlaggen en score) in een [flexbox](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/styles/style.css#L188-L189) geplaats om zet netjes naast elkaar weer te geven. 


## Navigatie
De navigatie was om ervoor te zorgen dat gebruikers er zelf voor konden kiezen wat er getoond zou worden op het scherm. Als je eerst de website opent staat alleen het scoreboard getoond en de players staan op 'display: none;'. Maar aangezien dit is aangegeven binnen JS zou je je als de pagina zonder JS opent wel allebei de componenten gewoon zien. Dit zorgt voor progressive enhancement. 

Om de navigatie werkend te krijgen heb ik eerst [elk element in een variabele opgeslagen](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/scripts/script.js#L1-L9). Vervolgens heb ik met if else statement aangegeven wanneer er bepaalde components wel en niet moesten worden weergegeven. Boven 90rem/1440px was er namelijk genoeg ruimte om alles tegelijk weer te geven. De navigatie was dan dus überhaupt niet zichtbaar.
[Deze functie](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/scripts/script.js#L1-L9) checkt eerst of de elementen op block of none staan. Als er op wordt geklikt veranderd de display naar het gene waar die niet op staat. Zo kan je elk stuk toggelen en kijken hoe je de pagina het liefst gebruikt.
Tot slot heb ik de functie met een '[addEventListener](https://github.com/Tristandemuijnck/performance-matters-ultitv/blob/103f3b11f4e827274d0b5c5af6a1d50e0ad38d51/public/scripts/script.js#L18-L20)' op de navigatie buttons gezet en als argument het bijhorende block meegegeven. 