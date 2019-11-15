# D3 datavisualisatie

Het maken van de datavisualisatie doe ik met d3.js.

Ik vond het werken met d3 lastig, maar gelukkig hebben we voorbeelden gekregen waarop we onze code konden baseren.

Het voorbeeld dat ik heb gebruikt is de [wereldkaart van Laurens](https://beta.vizhub.com/Razpudding/6b3c5d10edba4c86babf4b6bc204c5f0?edit=files&file=index.js).

De code van Laurens zijn wereldkaart is als volgt:
```javascript
import { select, json, geoPath, geoNaturalEarth1 } from 'd3';
import { feature } from 'topojson';

const query = `PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?svcn ?lat ?long ?landLabel WHERE {
 ?svcn skos:exactMatch/wgs84:lat ?lat .
 ?svcn skos:exactMatch/wgs84:long ?long .
 ?svcn skos:exactMatch/gn:parentCountry ?land .
 ?land gn:name ?landLabel .
} LIMIT 1500`
//Please use your own endpoint when using this 
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-40/sparql"

const svg = select('svg')
const circleDelay = 10
const circleSize = 8
const projection = geoNaturalEarth1()
const pathGenerator = geoPath().projection(projection)

setupMap()
drawMap()
plotLocations()

function setupMap(){
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap() {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
    const countries = feature(data, data.objects.countries);
    svg
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator)
  })
}

function plotLocations() {
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
    .then(results => {
    //TODO: clean up results in separate function
    	results.forEach(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
      })    
    	console.log(results)
      
    svg
        .selectAll('circle')
        .data(results)
        .enter()
        .append('circle')
        .attr('class', 'circles')
        .attr('cx', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('cy', function(d) {
          return projection([d.long, d.lat])[1]
        })
        .attr('r', '0px')
    		//Opacity is quite heavy on the rendering process so I've turned it off	
    		//.attr('opacity', .5)
        .transition()
    				.delay(function(d, i) { return i * circleDelay; })
            .duration(1500)
            .ease(d3.easeBounce)
            .attr('r', circleSize+'px')
  })
}
```

Mijn huidige d3 code is als volgt:
```javascript
import createFinalArray from "./utils/createFinalArray";
import * as d3 from 'd3'
import { feature } from 'topojson';
const { select, geoPath, geoNaturalEarth1 } = d3;

function createViz() {
  createFinalArray().then(result => {
    console.log("Result given to create final array: ", result);
    console.log("Can create viz in this function, result is available...");

    const svg = select('svg')
    const projection = geoNaturalEarth1()
    const pathGenerator = geoPath().projection(projection)

    setupMap()
    drawMap(result)

    function setupMap(){
      svg
        .append('path')
        .attr('class', 'sphere')
        .attr('d', pathGenerator({ type: 'Sphere' }))
    }

    function drawMap(result) {
      d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
        .then(data => {
          const countries = feature(data, data.objects.countries);
          svg
            .selectAll('path')
            .data(countries.features)
            .enter()
            .append('path')
            .attr('class', 'country')
            .attr('d', pathGenerator)

            plotCategoryPerCountry(result)
        })
    }

    function plotCategoryPerCountry(result) {
        console.log("This is result in d3: ", result);
        
        svg
            .selectAll('text')
            .data(result)
            .enter()
            .append('text')
            .attr('class', 'categoryLabel')
            .attr('x', function(d) {
              return projection([d.countryLong, d.countryLat])[0]
            })
            .attr('y', function(d) {
              return projection([d.countryLong, d.countryLat])[1]
            })
            .text(d => d.categoryWithMostObjects.slice(4))
            .style("text-anchor", "middle")
    }
  })
}

createViz();
```


***

## Wat heb ik weggehaald t.o.v. de code van Laurens

Ik heb de volgende stukken code weggehaald, omdat ik op het moment dat ik d3 ga gebruiken al de data die ik wil hebben beschikbaar heb.
```javascript
const query = `PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?svcn ?lat ?long ?landLabel WHERE {
 ?svcn skos:exactMatch/wgs84:lat ?lat .
 ?svcn skos:exactMatch/wgs84:long ?long .
 ?svcn skos:exactMatch/gn:parentCountry ?land .
 ?land gn:name ?landLabel .
} LIMIT 1500`
//Please use your own endpoint when using this 
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-40/sparql"
```

Hetzelfde geldt voor plotLocations.
```javascript
function plotLocations() {
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
    .then(results => {
    //TODO: clean up results in separate function
    	results.forEach(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
      })    
    	console.log(results)
      
    svg
        .selectAll('circle')
        .data(results)
        .enter()
        .append('circle')
        .attr('class', 'circles')
        .attr('cx', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('cy', function(d) {
          return projection([d.long, d.lat])[1]
        })
        .attr('r', '0px')
    		//Opacity is quite heavy on the rendering process so I've turned it off	
    		//.attr('opacity', .5)
        .transition()
    				.delay(function(d, i) { return i * circleDelay; })
            .duration(1500)
            .ease(d3.easeBounce)
            .attr('r', circleSize+'px')
  })
}
```

En de in plotLocations gebruikte consts heb ik verwijderd.
```javascript
const circleDelay = 10
const circleSize = 8
```

***

## Wat heb ik toegevoegd t.o.v. de code van Laurens

Bij mij wordt de visualisatie aangemaakt wanneer ik de benodigde data binnen heb. Dit gebeurt dus in een functie, waarbij ik wacht tot createFinalArray klaar is, waardoor ik de daar uit voortkomende array kan gebruiken in de visualisatie.

```javascript
function createViz() {
  createFinalArray().then(result => {
```

In de drawMap functie geef ik result mee, dit doe ik omdat ik pas na de drawMap wil beginnen met plotCategoryPerCountry, en plotCategoryPerCountry heeft de opgehaalde data nodig.

```javascript
drawMap(result)

function drawMap(result) {
      d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
        .then(data => {
          const countries = feature(data, data.objects.countries);
          svg
            .selectAll('path')
            .data(countries.features)
            .enter()
            .append('path')
            .attr('class', 'country')
            .attr('d', pathGenerator)

            plotCategoryPerCountry(result)
        })
    }
```

De plotCategoryPerCountry functie. Deze is qua structuur en opbouw gebaseerd op de plotLocations functie van Laurens. In deze functie gebruik ik de lat/long om op de juiste plek op de kaart de categoryWithMostObjects te weergeven.

```javascript
function plotCategoryPerCountry(result) {
    console.log("This is result in d3: ", result);

    svg
        .selectAll('text')
        .data(result)
        .enter()
        .append('text')
        .attr('class', 'categoryLabel')
        .attr('x', function(d) {
            return projection([d.countryLong, d.countryLat])[0]
        })
        .attr('y', function(d) {
            return projection([d.countryLong, d.countryLat])[1]
        })
        .text(d => d.categoryWithMostObjects.slice(4))
        .style("text-anchor", "middle")
}
```

***

Alles bij elkaar levert deze visualisatie op:

![Afbeelding huidige uitwerking concept](https://i.imgur.com/FBgKnYd.png)