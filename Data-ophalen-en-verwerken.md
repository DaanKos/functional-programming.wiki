# Data ophalen en verwerken

Op deze pagina zal ik uitleggen hoe ik de opgehaalde data heb opgeschoond. De data wordt opgehaald met meerdere SPARQL queries. Meer over de gebruikte SPARQL queries vind je op de [SPARQL query](https://github.com/DaanKos/functional-programming/wiki/SPARQL-query) pagina.

Dit is het huidige proces dat plaatsvind in mijn applicatie:

## SETUP: Array met benodigde info aanmaken
Om de juiste queries op te kunnen stellen, heb ik een array gemaakt waarin ik alle mainCategory's en de bijbehorende termMasterId's heb opgeslagen. Op een later moment in het proces loop ik door deze array heen in de functie waar ik alle queries run.

```javascript
export default [
    {
        categoryName: "mainPopularCulture",
        termMasterId: 10045782,
    },
    {
        categoryName: "mainJachtVisserijVoedselgaring",
        termMasterId: 2803,
    },
    {
        categoryName: "mainWapens",
        termMasterId: 2091,
    },
    {
        categoryName: "mainLandTuinEnBosbouw",
        termMasterId: 2819,
    },
    {
        categoryName: "mainVeeteeltEnProducten",
        termMasterId: 1843,
    },
    {
        categoryName: "mainVoedingDrankGenotmiddelen",
        termMasterId: 2839,
    },
    {
        categoryName: "mainKledingEnPersoonlijkeversiering",
        termMasterId: 2704,
    },
    {
        categoryName: "mainLichaamsVerzorgingGeneeskundePersoonlijkcomfort",
        termMasterId: 2718,
    },
    {
        categoryName: "mainVestiging",
        termMasterId: 2726,
    },
    {
        categoryName: "mainNijverheidHandelEnDienstverlening",
        termMasterId: 2754,
    },
    {
        categoryName: "mainVervoer",
        termMasterId: 2624,
    },
    {
        categoryName: "mainCommunicatie",
        termMasterId: 2634,
    },
    {
        categoryName: "mainSociaalPolitiekJuridisch",
        termMasterId: 2642,
    },
    {
        categoryName: "mainLevenscyclus",
        termMasterId: 2649,
    },
    {
        categoryName: "mainReligieEnRitueel",
        termMasterId: 2652,
    },
    {
        categoryName: "mainKunst",
        termMasterId: 2657,
    },
    {
        categoryName: "mainOntspanningSportEnSpel",
        termMasterId: 2676,
    },
    {
        categoryName: "mainOnbepaald",
        termMasterId: 1834,
    },
    {
        categoryName: "mainStrijdEnOorlog",
        termMasterId: 16239,
    }
  ];
```

## Opzet
Ik heb mijn code in modules opgedeeld, zo houdt ik het overzichtelijk en zijn de functies gescheiden. Ik zal het proces beschrijven zoals het wordt uitgevoerd.

## PROCES - 1: runQuery's
Ik run deze functie voor iedere query die ik heb gemaakt op basis van de array die ik bij setup heb beschreven. Hierin wordt de data opgehaald en loopt het door een eerste opschoningspatroon.

```javascript
import formatData from "./formatData";
import queryCollection from "./queryCollection";

export default async function runQuery(mainCategory, termMasterId) {
    // The following piece of code was written by user Razpudding (Laurens), from https://codepen.io/Razpudding/pen/LKMbwZ
    // I have edited the code to fit my needs and use my own endpoint
    //Github CMDA
    const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-17/sparql"
  
    //Note that the query is wrapped in es6 template strings to allow for easy copy pasting
    const query = queryCollection(termMasterId);
  
    // Call the url with the query attached, output data
    let formattedDataResponse = await fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
    .then(res => res.json())
    .then(json => {
      // Put received json in a let
      let results = json.results.bindings;
      // Format the received data
      let formattedData = formatData(mainCategory, results)
  
      // Return formatted data
      return formattedData
    });
  
    // Return formatted data response from the executed fetch
    return formattedDataResponse;
}
```

## PROCES - 1: queryCollection
In de runQuery functie maak ik gebruik van queryCollection. In dit bestand staat de opzet voor de SPARQL query met de mogelijkheid om een klein deel van de SPARQL query aan te passen aan de hand van een meegegeven parameter. Dit is de termMasterId, hetgene dat de hoofdcategorie aangeeft.

```javascript
export default function(termMasterId) {
return `
#+ summary: Wapens query - haalt alle aantallen van de wapens subcategorieen op per land
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
# tel aantallen per land
SELECT ?subcategorie ?subcategorieLabel ?lat ?long ?land ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
# haal van een term in de thesaurus de subcategorieen op
<https://hdl.handle.net/20.500.11840/termmaster${termMasterId}> skos:narrower* ?subcategorie .
# haal de objecten van deze subcategorieen en de plaats
?cho edm:isRelatedTo ?subcategorie .
?cho dct:spatial ?plaats .
?subcategorie skos:prefLabel ?subcategorieLabel .
# haal het landLabel op van de plaats
?plaats skos:exactMatch/gn:parentCountry ?land .
?land wgs84:lat ?lat .
?land wgs84:long ?long .
?land gn:name ?landLabel .
}
GROUP BY ?lat ?long ?land ?subcategorie ?landLabel ?subcategorieLabel
ORDER BY DESC(?choCount)
LIMIT 1000
`
}
```

## PROCES - 1: formatData
In de runQuery functie maak ik gebruik van formatData. In de formatData functie wordt de meegegeven data opgeschoond. In de parameters voor deze functie wordt aangegeven wat de mainCategory is, en wordt de opgehaalde data meegegeven. Eerst zet ik ieder item in de opgehaalde data om naar een format waar ik beter mee kan werken. De onnodige dingen worden weggehaald. Daarna gebruik ik reduce. In reduce loop ik door alle objecten in de opgehaalde data, ik check of er al een object in de newArray is met hetzelfde land als het huidige object in de loop. Is dit er niet? Dan maak ik er een aan met de properties van het huidige object in de loop. Is dit er wel? Dan tel ik de objectCount van het huidige object in de loop op bij de objectCountTotal van het desbetreffende object in de newArray. Dit resulteert in een nieuwe array waarin ik voor ieder land een object heb waarin alle item aantallen van de subcategorieen bij elkaar zijn opgeteld. Zo weet ik per land hoeveel items er in deze hoofdcategorie zitten. Dit gebeurt dus voor alle queries.

```javascript
export default function(mainCategory, results) {
    return results
        .map(result => {
            return {
                mainCategory,
                subCategory: result.subcategorieLabel.value,
                countryLabel: result.landLabel.value,
                countryGeo: result.land.value,
                countryLat: Number(result.lat.value),
                countryLong: Number(result.long.value),
                objectCount: Number(result.choCount.value)
            }
        }).reduce((newItems, currentItem) => {
            // Is there an item that has a country property that's equal to the current item country property?
            const foundItem = newItems.find(item => item.country === currentItem.countryLabel)

            // If the country doesn't exist in the new item array, create it as a new object with the necessary properties
            if (!foundItem) {
                const newItem = {
                    country: currentItem.countryLabel,
                    countryGeo: currentItem.countryGeo,
                    countryLat: currentItem.countryLat,
                    countryLong: currentItem.countryLong,
                    mainCategory: currentItem.mainCategory,
                    objectCountTotal: currentItem.objectCount
                }

                // Push the new item to the newItems array
                newItems.push(newItem)
            } else {
                // If the country does exist in the new item array, add current item objectCount to objectCountTotal of that item
                foundItem.objectCountTotal = foundItem.objectCountTotal + currentItem.objectCount
            }

            // Return newItems array
            return newItems
		}, [])
}
```

## PROCES - 2: combineArrays
Stap 2 in het proces is het combineren van de resulterende arrays van stap 1 in het proces, wat ik met deze functie doe.

```javascript
import runQuery from "./runQuery";
import categoryArray from "./categoryArray";

export default function combineArrays() {
    let combinedArray = [];
  
    categoryArray.map(categoryItem => {
      combinedArray.push(runQuery(categoryItem.categoryName, categoryItem.termMasterId));
    });
  
    return Promise.all(combinedArray).then(data => {
      // The following line of code was written by user Gumbo from https://stackoverflow.com/a/10865042
      // It merges the array of arrays (that was fed) to a single array
      let merged = [].concat.apply([], data);
      return merged
    })
}
```

## PROCES - 3: compareArray
Na de vorige stap is het tijd om de objecten in de gigantische array, waarin de 19 arrays zijn samengevoegd, met elkaar te gaan vergelijken. Ook hier maak ik weer gebruik van reduce. Eigenlijk is dit bijna dezelfde functie als formatData. Ik voeg iedere keer dat ik een nieuw land tegenkom, een kopie van dit item toe aan een nieuwe array. Mocht het land van het huidige item al in de nieuwe array staan, dan check ik of de objectCountTotal hoger/lager is dan die van het huidige item. Is hij lager, dan gebeurt er niets. Is hij hoger, dan worden de objectCountTotal en categoryWithMostObjects overschreven. Nadat de functie over alle items heeft geloopt resulteert dit in een lijst van 120 landen met een categoryWithMostObjects property. In deze property staat de hoofdcategorie met de meeste objecten voor dit land.

```javascript
export default function(results) {
    return results.reduce((newItems, currentItem) => {
        
        // Is there an item that has a country property that's equal to the current item country property?
        const foundItem = newItems.find(item => item.country === currentItem.country)

        // If the country doesn't exist in the new item array, create it as a new object with the necessary properties
        if (!foundItem) {
            const newItem = {
                country: currentItem.country,
                countryGeo: currentItem.countryGeo,
                countryLat: currentItem.countryLat,
                countryLong: currentItem.countryLong,
                categoryWithMostObjects: currentItem.mainCategory,
                objectCountTotal: currentItem.objectCountTotal,
            }

            // Push the new item to the newItems array
            newItems.push(newItem)
        } else if (foundItem.objectCountTotal < currentItem.objectCountTotal) {
            // If the country does exist in the new item array, check if it's mainCategory objectCountTotal is bigger than the one of the country in the array
            // Is it bigger? Replace the categoryWithMostObjects and objectCountTotal
            // Is it smaller? Do nothing, as this means this mainCategory isn't the biggest of the country in question
            foundItem.categoryWithMostObjects = currentItem.mainCategory
            foundItem.objectCountTotal = currentItem.objectCountTotal
        }

        // Return newItems array
        return newItems
    }, [])
}
```

## Afsluitend
Als laatste is er nog een functie waarin ik de eerder genoemde functies op de juiste volgorde aanroep. Na deze functie kan ik met de data aan de slag in d3.

```javascript
import compareArray from "./compareArray";
import combineArrays from "./combineArrays";

export default function createFinalArray() {
    return combineArrays().then(result => {
      console.log("Result from combine array: ", result);
      let compared = compareArray(result);
      return compared
    })
}
```

In principe kun je het doorgelopen proces tekstueel als volgt zien:
1. Ik heb 19 verschillende arrays met verschillende objecten, waarin de objectaantallen per subcategorie van een hoofdcategorie, per land staan
2. Ik heb 19 verschillende arrays met verschillende objecten, waarin de objectaantallen per hoofdcategorie, per land staan
3. Ik heb 1 gigantische array met verschillende objecten, waarin alle objecten van de 19 arrays van stap 2 staan
4. Ik heb 1 array met verschillende objecten, waarin de categorie met de meeste objecten, per land staan.