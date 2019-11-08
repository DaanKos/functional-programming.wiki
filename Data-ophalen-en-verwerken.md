# Data ophalen en verwerken

Op deze pagina zal ik uitleggen hoe ik de opgehaalde data heb opgeschoond. De data wordt opgehaald met meerdere SPARQL queries. Meer over de gebruikte SPARQL queries vind je op de [SPARQL query](https://github.com/DaanKos/functional-programming/wiki/SPARQL-query) pagina.

Dit is het huidige proces dat plaatsvind in mijn applicatie, hier zullen nog de nodige wijzigingen aan worden doorgevoerd:

## Prefixes aanmaken
Om de juiste queries op te kunnen stellen, heb ik voor nu wat prefixes aangemaakt. Dit is niet heel mooi, maar het is wel nodig om te kunnen laten zien dat het patroon op alle queries werkt.

```
const popularcultureTermMasterId = 10045782;
const jachtvisserijvoedselgaringTermMasterId = 2803;
const wapenTermMasterId = 2091;
const landtuinenbosbouwTermMasterId = 2819;
const veeteeltenproductenTermMasterId = 1843;
const voedingdrankgenotmiddelenTermMasterId = 2839;
const kledingenpersoonlijkeversieringTermMasterId = 2704;
const lichaamsverzorginggeneeskundepersoonlijkcomfortTermMasterId = 2718;
const vestigingTermMasterId = 2726;
const nijverheidhandelendienstverleningTermMasterId = 2754;
const vervoerTermMasterId = 2624;
const communicatieTermMasterId = 2634;
const sociaalpolitiekjuridischTermMasterId = 2642;
const levenscyclusTermMasterId = 2649;
const religieenritueelTermMasterId = 2652;
const kunstTermMasterId = 2657;
const ontspanningsportenspelTermMasterId = 2676;
const onbepaaldTermMasterId = 1834;
const strijdenoorlogTermMasterId = 16239;
```

## runQuery
Nu run ik een query waar 2 argumenten worden meegegeven; de naam van de mainCategory en de termMasterId van deze categorie.
Deze query wordt dus 19 keer uitgevoerd met de 19 verschillende mainCategory's

```
runQuery("mainPopularCulture", popularcultureTermMasterId);
```

## Vaststellen van url en query
Ik stel vast wat de url is waar de query op moet worden uitgevoerd. Ook zet ik hier alvast een fetch op en dat ik opgehaalde json wil gaan gebruiken. _De volgende stap op deze pagina gaat in op wat queryCollection doet._

```
const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-17/sparql"
const query = queryCollection(termMasterId);
fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
      .then(res => res.json())
      .then(json => {
```

## queryCollection
In de queryCollection functie pas ik de eerder opgestelde SPARQL query aan naar een query die de meegegeven termMasterId gebruikt.

```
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
        # tel aantallen per land
        SELECT ?subcategorie ?subcategorieLabel ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
        # haal van een term in de thesaurus de subcategorieen op
        <https://hdl.handle.net/20.500.11840/termmaster${termMasterId}> skos:narrower* ?subcategorie .
        # haal de objecten van deze subcategorieen en de plaats
        ?cho edm:isRelatedTo ?subcategorie .
        ?cho dct:spatial ?plaats .
        ?subcategorie skos:prefLabel ?subcategorieLabel .
        # haal het landLabel op van de plaats
        ?plaats skos:exactMatch/gn:parentCountry ?land .
        ?land gn:name ?landLabel .
        }
        GROUP BY ?subcategorie ?landLabel ?subcategorieLabel
        ORDER BY DESC(?choCount)
        LIMIT 1000
        `
    }
```

## De opgehaalde data verwerken
De volgende stap in de runQuery is het verwerken van de opgehaalde data. Hier gebruik ik de formatData functie voor. _De volgende stap op deze pagina gaat in op wat formatData doet._

```
let results = json.results.bindings;
console.log("Following array is based on: ", mainCategory);
console.log(formatData(mainCategory, results))
```

## formatData
In deze stap zet ik de opgehaalde data eerst om naar een format waar ik wat beter mee kan werken, en waar alleen de noodzakelijke dingen van de opgehaalde data in staan.

Daarna loop ik door de array met objecten heen. Er wordt gekeken of er al een object met hetzelfde landlabel in de nieuwe array bestaat. Bestaat deze niet? Dan wordt deze aangemaakt met de benodigde properties. Bestaat deze wel? Dan wordt de objectCountTotal waarde van dit object in de nieuwe array gepakt en wordt de objectCount value van het huidige object daarbij opgeteld.

```
export default function(mainCategory, results) {
    return results
        .map(result => {
            return {
                mainCategory,
                subCategory: result.subcategorieLabel.value,
                countryLabel: result.landLabel.value,
                objectCount: Number(result.choCount.value)
            }
        }).reduce((newItems, currentItem) => {
            // Is there an item that has a country property that's equal to the current item country property?
            const foundItem = newItems.find(item => item.country === currentItem.countryLabel)

            // If the country doesn't exist in the new item array, create it as a new object with the necessary properties
            if (!foundItem) {
                const newItem = {
                    country: currentItem.countryLabel,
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

## Het resultaat
Wat ik op dit moment heb zijn 19 arrays, 1 per query, waarin voor ieder land een object is aangemaakt met deze properties:
* Country
* MainCategory
* ObjectCountTotal 