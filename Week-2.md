# Week 2

## Maandag 11 november
Op maandag heb ik in de ochtend 2 college's gevolgd. Deze waren voor alle Information Design studenten.

Daarna heeft Laurens in de middag een eerste introductie over d3.js gegeven. Ik was zelf niet fit, dus vond het lastig om te volgen. Ik heb zelf nog kort de documentatie doorgelezen en de slides van Laurens nogmaals bekeken om toch een idee te krijgen van hoe d3.js in elkaar zit en werkt.


## Dinsdag 12 november
Op dinsdag was ik ziek.

Ik heb een poging gedaan om toch wat aan de slag te gaan maar ik kon mij niet concentreren. Ik heb besloten dat het beter was om het rustig aan te doen. Ik heb op dinsdag dus weinig werk kunnen verrichten.

## Woensdag 13 november
Op woensdag ben ik wel weer richting Leiden gegaan.

In de trein richting Leiden heb ik mijn de feedback van Laurens op mijn wiki nog even verwerkt, en heb ik mijn wiki (bijna) up-to-date gemaakt.

Ik heb op woensdag, naar aanleiding van de voorbeelden die Laurens liet zien, ook de geonames link van de landen in mijn SPARQL query opgenomen.

De woensdag stond vooral in het teken van het afronden van mijn data clean up. Op de vrijdag in week 1 eindigde ik met 19 verschillende array's waarin ik per land kon zien hoeveel objecten er onder een mainCategory vallen. Deze data is al interessant, maar hiermee kan ik nog niet de visualisatie maken die ik voor ogen heb.

Ik liep best wel wat achter op de rest omdat ik op maandag en dinsdag weinig heb kunnen doen.

Ik vond het erg lastig, ik liep tegen veel async problemen aan en moest aan de slag gaan met promises. In principe had ik de logica wel redelijk in mijn hoofd, maar het vertalen naar code ging lastig. Ik was nog niet helemaal fit, dus ik heb veel hulp gezocht bij klasgenoten, Robert en Laurens.

Ik kan hier nu alle niet werkende experimenten opschrijven, maar dan ben ik morgen nog bezig.

Toen het opschoon patroon vrijwel af was, kwam ik erachter dat er een manier was waarop ik de lat en long van een parentCountry kan vinden. Het hebben van lat en long data is erg handig voor wanneer ik in d3 ga werken. Het ophalen van de lat en long was erg simpel.
```javascript
?cho dct:spatial ?plaats .
?plaats skos:exactMatch/gn:parentCountry ?land .
?land wgs84:lat ?lat .
?land wgs84:long ?long .
```

Voor de uiteindelijke, volledige SPARQL query kun je de [SPARQL query](https://github.com/DaanKos/functional-programming/wiki/SPARQL-query) pagina bekijken.

De uiteindelijke, volledig werkende code is te vinden op de [data ophalen en verwerken](https://github.com/DaanKos/functional-programming/wiki/Data-ophalen-en-verwerken) pagina in deze wiki.

Aan het eind van de dag had ik wel eindelijk de data die ik hoopte te krijgen, dus ik kan op donderdag eindelijk aan de slag met d3.


## Donderdag 14 november
Op donderdag ben ik in de trein richting Leiden alvast aan de slag gegaan met het up to date maken van mijn wiki.

Ik ben op donderdag eindelijk aan de slag gegaan met d3. Een van mijn eerst experimenten was het verwerken van mijn opgeschoonde data in een visualisatie. De visualisatie die hieruit voort kwam was niet mooi, sommige dingen waren niet zichtbaar in de window. Maar het belangrijkste voor mij was dat ik zag dat er elementen werden aangemaakt op basis van de data die ik gaf, en de inhoud daarvan ook gebaseerd was op de data.

De code die ik voor dit experiment heb gebruikt komt van [een voorbeeld van Laurens](https://beta.vizhub.com/Razpudding/5ec6296c16c04227bf92a817d6ba4595), ik heb hier een paar dingen aan aangepast zodat het pastte bij mijn wensen, maar de code is grotendeels gelijk gebleven.

<details>
<summary>De code van het eerste d3 experiment (click me!)</summary>

```javascript
const svg = d3.select('svg').attr('width','2000px')

drawMap(result)
    

function drawMap(data){
   console.log("drawmap called with elements", data.length)
   var text = svg.selectAll("text")
     .data(data)
     .enter()
     .append("text")
      
var textLabels = text
  .text(d => d.country)
      
  let circles = svg.selectAll(".dot")
     .data(data)
     .enter()
     .append("circle")
       .attr("class", "dot")
       .attr("r", 8.5)
       .attr("cx", function(d,i){ console.log(d,i); return i * 20})
       .attr("cy", 35)
       .attr("fill", d => d.eyeColor)
}
```

</details>