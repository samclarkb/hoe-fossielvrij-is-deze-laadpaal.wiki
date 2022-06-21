## Week 1
Om 14:00 werden mijn klasgenoten en ik verwacht bij het kantoor (Amsterdam) van De Voorhoede. Dit was de eerste kennismaking met de opdrachtgevers van dit project. Na afloop van deze meeting heb ik de debrief afgemaakt. Klik [hier](https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/wiki/debrief) om de debrief te bekijken. Tijdens de meeting hebben we ook gelijk 4 vervolgafspraken gemaakt. Tijdens deze meetings bespreken we met elkaar de voortgang van het project.

We kregen de keuze uit vier verschillende user scenario's. Uit de vier opties heb ik gekozen voor de user scenario die te maken heeft met het vinden van de beste laadpaal. Toen ik deze usr scenario las, had ik gelijk een beeld in mijn hoofd hoe ik het eruit wilde laten zien. Dit is dan ook de reden waarom ik heb gekozen voor dit user scenario.

Nadat ik voor mezelf had vastgesteld wat ik wilde gaan doen, kon ik beginnen met het maken van de eerste schetsen. Ik heb drie schermen getekend. Deze schermen geven mij houvast tijdens het programmeren en over twee werkdagen hebben we alweer de volgende meeting, dus vind ik het fijn om dan iets te kunnen laten zien.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/wireframeMeesterproef.jpg' width='750px' />

## Week 2
Ik ben best een tijdje bezig geweest om de map de volledige hoogte van het scherm mee te geven. Het eerste wat in me opkwam is om de height op 100vh te zetten en om de breedte op 100vw te zetten. Alleen had dit helaas geen invloed op het uiterlijk van de map. Na een tijdje kwam ik erachter dat er op de map inline CSS werd toegepast. Na de onderstaande inline CSS weg te halen, is het mij gelukt om de map de volledige hoogte van het scherm te geven.

```js
<div id="map" style="width: 400px; height: 300px"></div>
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/heightBug.png' width='250px' height='400px'/> <img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/greenCaravanStyling.png' width='250px' height='400px'/>


Om de app een leuk en niet te standaard uiterlijk te geven heb ik de kleuren van Green Caravan toegepast op de map. Ik heb de RGBA codes van de kleuren die op de website van Green Caravan staan overgenomen. Met studio.mapbox kan je heel gemakkelijk een custom style aanbrengen aan de map. Je kunt bijvoorbeeld per element aangeven welke kleur deze moet hebben.


```js
const succesLocation = position => {
	setupMap([position.coords.longitude, position.coords.latitude])
}

const errorLocation = () => {
	setupMap([-2.24, 53.48])
}

navigator.geolocation.getCurrentPosition(succesLocation, errorLocation, {
	enableHighAccuracy: true,
})

const setupMap = center => {
	const map = new mapboxgl.Map({
		container: 'map',
		style: 'mapbox://styles/samclarkb/cl3tx4jtp003x14ny7qk1yfs3', // refers to my custom styling
		center: center,
		zoom: 12,
	})
}
```
Het leek mij ook erg waardevol om aan de gebruiker te laten zien waar hij/zij zich op het moment bevindt. In de documentatie van MapBox staat duidelijk beschreven wat je moet doen om deze functie toe te passen. Voordat de bovenstaande code zijn werk deed, was ik ook weer een kwartier verder. Er stond een z-index van -1 op het _map_ element waardoor je niet op de button kon klikken. Gelukkig kwam ik hier naar een tijdje achter en heb ik het opgelost door de z-index van -1 weg te halen. Vervolgens heb ik een z-index van 1 op de zoekbalk gezet, zodat deze voor de map komt te staan.


```js
map.addControl(new mapboxgl.GeolocateControl({
	positionOptions: {
		enableHighAccuracy: true,
	},
	// When active the map will receive updates to the device's location as it changes.
	trackUserLocation: true,
	// Draw an arrow next to the location dot to indicate which direction the device is heading.
	showUserHeading: true,
})
)
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/currentLocation.png' width='250px' />

De icoontjes die ik uiteindelijk wil tonen in de applicatie moet duidelijk zijn voor de gebruiker. Daarom wil ik de app voorzien van een legenda en eventueel een uitleg van de applicatie. Deze informatie wil ik weergeven in een popup die de gebruiker te alle tijden kan bekijken. Op de plek waar nu 'hallo daar' staat, wil ik uiteindelijk een legenda plaatsen. Ik heb de popup gemaakt door eventlisteners toe te voegen op de buttons. op het click event wordt de class _show_ aangeroepen en wanneer er op het kruisje wordt geklikt wordt deze class verwijderd. de _show_ class zet de popup op opacity 100, terwijl deze bij default op 0 staat.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popup.png' width='250px' />

De volgende stap is om de locaties van alle laadpaal binnen een bepaalde radius te plotten op de kaart. Hiervoor heb ik de geolocation van de gebruiker nodig op de server. Ik moet dus een manier vinden om de geolocation vanaf de client naar de server te sturen.

Vlak voor de meeting met de Voorhoede kreeg ik een foutmelding, waardoor ik mijn prototype niet kon laten zien. Na, voor mijn gevoel alles, geprobeerd te hebben om de error te verhelpen, heb ik Daan (student assistent) een bericht gestuurd met de vraag of hij me erbij kan helpen. We hebben afgesproken om er dinsdag 7 juni samen naar te kijken.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/navigatorError.png' width='750px' />

## Week 3 
Vanwege Pinksteren begon deze week op een dinsdag. Ik met Daan afgesproken, maar helaas kwam hij redelijk laat waardoor ik een best lange tijd vast liep. Zelf ben ik ook niet uit de error gekomen, dus heb ik Lotte geholpen met haar project. We hebben samen functies geschreven die ik ook kan en wil gebruiken voor mijn eigen project. Het was geen verloren dag, maar ik ben niet veel opgeschoten met mijn eigen project. Gelukkig is het wel gelukt om de error te verhelpen. Uiteindelijk heb ik een oude commit gepakt en toe deed de app het op magische wijze. Ik heb geen idee wat de issue was, maar ik ben blij dat ik verder ben.

Vervolgens is het is me gelukt om de geolocation van de gebruiker vanaf de client naar de server te sturen. De onderstaande code laat zien hoe ik dat doe. door middel van een post request op de client verstuur ik de geolocation van de user naar de server.

```js
        let lat = position.coords.latitude // coordinates of the user
	let lon = position.coords.longitude // coordinates of the user
	const data = { lat, lon }

	const options = {
		method: 'POST', // post method for posting data to the server
		headers: { 'Content-type': 'application/json' },
		body: JSON.stringify(data),
	}
	fetch('/', options)
```

Server side:

``` js
app.post('/', (req, res) => {
	console.log(req.body)
})
```

De volgende stap is om de data van alle laadpalen in de buurt van de gebruiker op te halen. Het is de bedoeling dat ik deze data vervolgens weer naar de client verstuur zodat ik de locaties van de laadpalen kan weergeven. Ik heb de data van de laadpalen binnen gehaald door middel van een fetch op de server. De reden dat ik twee keer naar lon en twee keer naar lat refereer, is zodat ik een gebied kan maken waar ik alle laadpalen laat zien. Door bij iedere lat en iedere lon één keer - 0.02 en één keer + 0.02 toe te passen, creëer ik een gebied. 

``` js
app.post('/', async (req, res) => {
	let lat = req.body.lat
	let lon = req.body.lon

	console.log(lat)
	console.log(lon)

	try {
		const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${lon - 0.02}/${
			lon + 0.02
		}/${lat - 0.02}/${lat + 0.02}/15`

		const response = await fetch(url)
		const data = await response.json()

		res.json(data)
		console.log(data)
	} catch (error) {
		console.error(error)
		res.json({ error })
	}
})
```

Nu moet ik deze data naar de client verzenden. Ik heb eerst geprobeerd om de data op te halen door middel van GET request vanaf de client naar de server. Ik heb dat geprobeerd met de onderstaande code. Helaas werkte dit niet. Als resultaat kreeg te zien data data undefined was.

```js
fetch('/', {
	method: 'GET',
	headers: {
		'Content-Type': 'application/json',
	},
	body: JSON.stringify(data),
})
```

Het is me eindelijk gelukt op de data naar de client te verzenden. Het enige probleem waar ik nu tegen aanloop is dat de data alleen verzonden wordt, wanneer ik statische coordinaten invul. Wanneer ik de lat en long van de gebruiker meegeef, krijg ik een lege array terug. Ik geef de data mee op de onderstaande manier. Het gekke van alles is dat ik via een console log de coördinaten van de gebruiker wel te zien krijg.

```js
let lat = req.body.lat
let long = req.body.long
```

Ik wil dat de gebruiker zijn eigen locatie gelijk te zien krijgt wanneer hij/zij de app opent. Dit heb ik gedaan door de _map_ variable globaal te maken, zodat ik hem overal kan aanspreken. Vervolgens heb ik hier de functie .flyTo op toegepast. Deze functie zorgt ervoor dat de app vliegt naar de huidige locatie van de gebruiker. In eerste instantie vloog de app helemaal naar de oceaan en ik begreep niet waarom. Na tijdje gekeken te hebben kwam ik erachter dat ik eerst  de latitude aanriep i.p.v. de longitude.

```js
map.flyTo({
		center: [long, lat],
		speed: 1,
	})
```

Ik weet nu eindelijk wat er mis gaat, ik weet alleen niet hoe ik het moet oplossen. Bij de tweede fetch op client heeft de promise nog geen toegang tot de coördinaten. Hij voert dus een functie uit terwijl er nog geen response is van de server. Ik moet dus een manier vinden dat de functie wacht met uitvoeren totdat het een response heeft gekregen van de server. Op het moment zit ik te denken aan async await, maar daar moet ik even onderzoek naar doen.

## Week 4
Vorige week vrijdag heb ik besloten om het concept lichtelijk aan te passen om te voorkomen dat Koen, Lotte en ik alle drie hetzelfde werk leveren. Ik ben van plan om twee soorten filters te gaan maken. Eén filter laat de duurzaamheid van de laadpalen zien ten opzichte van elkaar. Deze filter is bedoeld voor gebruikers die geen tijd hebben om te wachten en onmiddellijk de meest duurzame laadpaal willen bereiken. De andere filter geeft de duurzaamheid weer op basis van een absolute schaal. Zo ziet de gebruiker of het een goed moment is om te laden of niet. Het idee is om gebruikers die in staat zijn om te wachten met laden van hun auto, te motiveren om het beste moment uit te kiezen.

Vorige week vrijdag had ik al een poging gedaan om de markers op de map te customizen. Ik wil de punaises veranderen in charging icons. Het was me afgelopen vrijdag niet gelukt, maar vandaag (maandag) gelukkig wel. voor ieder element maak ik een div aan, waaraan ik de classname van _marker_ mee geef. Deze class refereert naar een CSS class die de van de marker aanpast. Door er een background image aan mee te geven, heb ik ervoor gezorgd dat de punaise is veranderd in een oplaad icoon. 

```js
const charger = document.createElement('div')
charger.classList.add('marker')

const marker = new mapboxgl.Marker(charger, {
      scale: 0.9,
})
```

De default kleur van het icoontje is nu groen, maar dat is natuurlijk niet de bedoeling. De volgende stap is om de absolute schaal maken. 

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/chargingIcon.png' width='250px' />

Voordat ik de de schaal ben gaan maken heb ik de legenda 'afgemaakt'. ik heb de icoontjes met behulp van Inkscape gemaakt. Ik heb een groen, oranje en rood icoontje gemaakt om de mate van duurzaamheid aan te geven. De benaming/schaal die erachter staat wordt nog gedetailleerder, maar daar moet ik nog even over na denken. Ik denk dat ik tijdens de design review ga vragen wat een betere vervanger is. En het grijze icoontje heb ik gemaakt om aan te geven welke laadpalen er niet beschikbaar zijn.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popupNew.png' width='250px' />

Op dinsdag ben ik begonnen met het proberen te laten weergeven of een laadpaal beschikbaar is of niet. In eerste instantie heb ik de onderstaande code in de foreach gezet. Het leek mij logisch dat dit stukje zou werken, maar helaas was dit niet het geval. 

```js
if (data.status == 'Occupied') {
	charger.classList.add('occupied')
} else if (data.status == 'Available') {
	charger.classList.add('marker')
}
```
Door een beetje met console log te spelen kwam ik erachter dat data data[0].status wel gelogd werd in de console, maar data.status niet. Ik had hier in eerste instantie geen rekening mee gehouden omdat het if statement in een foreach staat. maar data[0].status is natuurlijk niet wat ik nodig heb, ik heb de informatie van alle laadpalen in de buurt nodig i.p.v. van één specifieke laadpaal. Danny wees mij op data.shift(). Data.shift() verwijderd het eerste object uit een array, maar omdat het in een foreach staat wordt deze functie uitgevoerd totdat de array leeg is. Door data.length > 0 toe te voegen zorg ik ervoor dat de functie alleen word uitgevoerd wanneer data bestaat. Wanneer de array dus uiteindelijk leeg is, stopt de functie met runnen. Ik kwam er ook achter dat naast available en occupied ook unknown en unavailable mogelijke statussen zijn. Bij beide mogelijke statussen is het niet mogelijk om je auto eraan op te laden. Wegens deze reden heb ik ervoor gekozen om ze onder dezelfde schaal te schalen als occupied.

```js
if (data.length > 0) { // if there is data then do...
if (data[0].status == 'Occupied' || data[0].status == 'Unavailable' || data[0].status == 'Unknown') {
	charger.classList.add('occupied')
} else if (data[0].status == 'Available') {
	charger.classList.add('marker')
}
}
data.shift() // removes the first object out of an array
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/occupiedCharger.png' width='250px' />

Hierna heb ik het uiterlijk van de popup veranderd. Het zijn kleine aanpassingen die het naar mijn mening net wat mooier maken. Mijn doel was vooral om het pijltje dezelfde kleur te laten hebben als de popup zelf. Ik ben door inspect te gebruiken in de browser, erachter gekomen welke klas ik moest aanspreken om het uiterlijk van het pijltje aan te passen. De linker afbeelding is een foto van vóór de aanpassing en de rechter is een foto van na de aanpassing. 

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popupBefore.png' width='200px' /><img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popupAfter.png' width='200px' />

``` CSS
.mapboxgl-popup-anchor-bottom .mapboxgl-popup-tip {
	border-top-color: rgba(6, 15, 81, 100);
}
.mapboxgl-popup-anchor-top .mapboxgl-popup-tip {
	border-bottom-color: rgba(6, 15, 81, 100);
}
.mapboxgl-popup-anchor-right .mapboxgl-popup-tip {
	border-left-color: rgba(6, 15, 81, 100);
}
.mapboxgl-popup-anchor-left .mapboxgl-popup-tip {
	border-right-color: rgba(6, 15, 81, 100);
}
```

Over hoe de inhoud wordt weergegeven binnen de popup was ik nog niet tevreden. Ik heb meer witruimte en contrast toegepast, zodat de inhoud makkelijker te lezen is. En om het wat op te vrolijker heb ik er een icoontje aan toegevoegd. De volgende stap is het kloppend maken van de data die zich in de popup bevindt. Hij geeft nu overal available weer, terwijl sommige laadpalen grijs zijn. En de uitstoot van de laadpaal wordt ook nog niet weergegeven.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/popupChargerNewStyle.png' width='350px' />

In het gesprek van gister gaf Koop aan dat ik me ook bezig moet houden met verschillende states van de app. Ik ben begonnen met het toevoegen van een loading state. Wanneer de gebruiker de app opent ziet hij/zij een loader, omdat het een tijdje duurt voordat de gebruiker naar zijn/haar locatie wordt genavigeerd in de map. Op deze manier is het duidelijk dat de gebruiker eventjes moet wachten voordat hij/zij de app kan gebruiken. Ik heb de onderstaande regel na de functie map.flyto() gezet. Hiermee zeg ik dat de loader onzichtbaar moet zijn nadat de gebruiker naar zijn/haar locatie wordt genavigeerd.

``` js
loading.style.display = 'none'
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/loadingState.png' width='300px' />

Ik liep een beetje vast op hoe ik de co2 uitstoot van iedere laadpaal ga weergeven. Wegens deze reden ben ik me even gaan focussen op iets anders en vraag ik morgen, tijdens de design review, om hulp. Mapbox heeft een functie die de gebruiker in staat stelt om locaties op te zoeken via een search bar. Ik heb het geïmplementeerd door de documentatie van Mapbox te volgen. In deze documentatie staat dat je de onderstaande code aan je project moet toevoegen om de functie aan je project te koppelen. Helaas ging dit niet gelijk goed.

```js
map.addControl(
	new MapboxGeocoder({
		accessToken: mapboxgl.accessToken,
		mapboxgl: mapboxgl,
	})
)
```

Na een tijdje kwam ik erachter dat ik de functie ook in de head moest toevoegen om hem werkend te krijgen. Ik heb de volgende regel code toegevoegd aan de head: ```	<script src="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-geocoder/v5.0.0/mapbox-gl-geocoder.min.js"></script> ```. De searchbar werkt nu in principe. De volgende stap is om bij de gekozen locatie ook de beschikbare laadpalen te laten zien. 

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/searchBar.png' width='300px' />

Na een tijdje is het me ook gelukt om de locaties van de laadpalen weer te geven in een opgezocht gebied. Door gebruik te maken van geocoder.on('result') is het me gelukt om de coordinaten op te halen van de laadpalen van een opgezocht gebied. Geocoder.on('result') wordt uitgevoerd wanneer de user gebruikt maakt van de searchbar. Geocoder.on('result') heeft een event object en binnen dit object staan de coordinaten van het opgezochte gebied. Deze coordinaten stuur ik vervolgens door middel van een fetch naar de server. Onder deze fetch staat dan vervolgens weer dezelfde code die ik gebruikt heb voor het ophalen van de laadpalen binnen de locatie van de gebruiker.

``` js
geocoder.on('result', event => {
	const long = event.result.center[0] 
	const lat = event.result.center[1]
	const data = { long, lat }

	map.flyTo({
		center: [long, lat],
		speed: 1,
	})

	const options = {
		method: 'POST',
		headers: { 'Content-type': 'application/json' },
		body: JSON.stringify(data),
	}
fetch('/', options)
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/geocoderWorks.png' width='300px' />

Het is gelukt om een absolute schaal te maken. Op de server stuur ik de mate van duurzaamheid naar de client side Javascript. Vervolgens maak ik een absolute schaal door in de if else bepaalde kleuren toe te wijzen aan bepaalde mate van duurzaamheid.

```js
if (data.length > 0) {
if (data[0].status == 'Occupied' || data[0].status == 'Unavailable' || data[0].status == 'Unknown') {
charger.classList.add('occupied')
} else if (data[0].status == 'Available' && data[0].sustain <= 125) {
charger.classList.add('marker')
} else if (data[0].status == 'Available' && data[0].sustain > 125 && data[0].sustain < 250) {
charger.classList.add('markerOrange')
} else if (data[0].status == 'Available' && data[0].sustain >= 250) {
charger.classList.add('markerRed')
}
}
```

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/absoluteSchaal.png' width='300px' />

Tijdens de design review met Vasilis heb ik samen met hem besproken wat de beste optie is om zowel een absolute schaal als relatieve schaal te implementeren in de applicatie. In eerste instantie had ik bedacht om een switch button te maken, zodat de gebruiker kan kiezen welke schaal hij/zij gebruikt. Vasilis kwam toen met het, in mijn ogen briljante, idee om icoontjes te ontwerpen die beide data in één keer laat zien. Zo sla je twee vliegen in een klap en voorkom je een extra interactie. Ik heb toen een ontwerp gemaakt waarbij de buitenste kleur van het icoontje staat voor de relatieve schaal en de binnenste kleur voor de absolute schaal. 

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/chargerNewImages.png' width='300px' />


De absolute schaal heb ik al, dus de volgende stap is het maken van een relatieve schaal.

Alleen het probleem is nu dat ik de laadpalen die undefined als uitstoot weergeven, mee worden genomen met de berekening.  Dit zorgt ervoor dat de het gemiddelde niet klopt. Ik moet dus een manier zin te vinden om de niet bruikbare data uit de berekening te halen. 


## Week 5
Ik begon de laatste week met een gesprek samen met Koop. Hier hebben we besproken wat ik in de laatste week nog kan aanpassen/toevoegen om de app te optimaliseren. Hieronder even een opsomming van de dingen die ik deze week ga doen:

- Landing pagina maken
- Kleur en icoon van de laadpaal meegeven aan de popup
- Red.me schrijven 
- Intro tekst schrijven voor de legenda (context geven)
- De laadpalen met 0 emission verwijderen uit de data.length
- code comments toevoegen.

Ik ben begonnen met het maken van een landing pagina. Wanneer de gebruiker op 'start now' drukt begint de app met laden. Koop gaf als advies om een landing pagina te maken. Zo geef je de gebruiker meer context en weet de gebruiker wat hij/zij mee bezig is.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/landingPage.png' width='300px' />

Het volgend wat ik heb veranderd is wat extra context in de popup. Zoals je in het onderstaande voorbeeld kunt zien wordt er een status van de laadpaal meegegeven aan de popup. Inplaats van één popup object heb ik nu drie verschillende objecten gemaakt met ieder een andere status. D.m.v. een if else statement voeg ik de status aan een bepaalde laadpaal toe.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/quiteSus.png' width='300px' height='325px'/><img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/unsus.png' width='300px' height='325px' />

```js
if (data.sustain < 125) {
geojson.features.push(stationData)
} else if (data.sustain >= 125 && data.sustain <= 285) {
geojson.features.push(stationData2)
} else if (data.sustain >= 285) {
geojson.features.push(stationData3)
}
```

In het rechter voorbeeld van hierboven zie je dat de rechter popup een erg lang nummer achter de comma heeft staan. Ik heb de nummers achter de comma verwijderd, zodat het wat leesbaarder wordt. Ik heb dit gedaan door parseInt() te gebruiken. Deze Javascript methode haalt alles cijfer achter de comma weg.
Hierna heb ik de popup veranderd. Ik heb wat meer tekst toegevoegd, zodat de gebruiker weet waar ieder icoon betekent.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/finalPopup.png' width='300px' />

Om het gemiddelde te berekenen van de duurzaamheid heb ik de score van alle ingeladen laadpalen bij elkaar opgeteld. Vervolgens heb ik dat getal gedeeld door het aantal ingeladen laadpalen. het probleem met deze berekening is dat de laadpalen zonder duurzaamheid score ook in de berekening werden meegenomen. Hierdoor was het resultaat van mijn berekening onjuist. De onderstaande code zorgt ervoor dat alleen de laadpalen met een property _sustain_ worden toegevoegd aan de array met alle objecten. vervolgens deel ik de score niet door data.length, maar door newLength.length.

```js
const newLength = data.filter(d => {
if ('sustain' in d) {
console.log(d)
return d
}
})
```












