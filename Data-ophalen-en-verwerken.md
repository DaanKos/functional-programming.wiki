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