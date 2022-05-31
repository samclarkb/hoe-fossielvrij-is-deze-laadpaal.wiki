## Week 1
Om 14:00 werden mijn klasgenoten en ik verwacht bij het kantoor (Amsterdam) van De Voorhoede. Dit was de eerste kennismaking met de opdrachtgevers van dit project. Na afloop van deze meeting heb ik de debrief afgemaakt. Klik [hier](https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/wiki/debrief) om de debrief te bekijken. Tijdens de meeting hebben we ook gelijk 4 vervolgafspraken gemaakt. Tijdens deze meetings bespreken we met elkaar de voortgang van het project.

We kregen de keuze uit vier verschillende user scenario's. Uit de vier opties heb ik gekozen voor de user scenario die te maken heeft met het vinden van de beste laadpaal. Toen ik deze usr scenario las, had ik gelijk een beeld in mijn hoofd hoe ik het eruit wilde laten zien. Dit is dan ook de reden waarom ik heb gekozen voor dit user scenario.

Nadat ik voor mezelf had vastgesteld wat ik wilde gaan doen, kon ik beginnen met het maken van de eerste schetsen. Ik heb drie schermen getekend. Deze schermen geven mij houvast tijdens het programmeren en over twee werkdagen hebben we alweer de volgende meeting, dus vind ik het fijn om dan iets te kunnen laten zien.

<img src='https://github.com/samclarkb/hoe-fossielvrij-is-deze-laadpaal/blob/main/public/images/wireframeMeesterproef.jpg' width='1000px' />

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


