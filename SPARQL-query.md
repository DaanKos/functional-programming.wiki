# SPARQL query

Voor het verwerkelijken van het concept was het nodig om data uit de database van het NMVW te halen doormiddel van een SPARQL request.

Tijdens de eerste week die ik aan dit project hebt gewerkt, heb ik mijn opgedane kennis over het gebruik van SPARQL geraadpleegd. Hierbij heeft Ivo Zandhuis mij geholpen, hij is 1 dag aanwezig geweest om ons persoonlijk te kunnen helpen met onze SPARQL vragen en wensen.

Samen met Ivo heb ik een SPARQL query opgezet.

Ik haal voor iedere hoofdcategorie binnen de database op hoeveel items ieder land heeft binnen de subcategorieën bij deze hoofdcategorie. Van ieder land haal ik ook de geonames link + lat en long op. Helaas kan ik niet in een keer ophalen hoeveel items ieder land per hoofdcategorie heeft, dit moet ik zelf gaan uitzoeken door de data op te schonen met JavaScript. Om de gehele collectie te kunnen pakken, moet ik dus 19(!) sparql requests doen. Wanneer ik al deze data heb, moet ik per land alle aantallen per subcategorie bij elkaar optellen zodat ik weet hoeveel items er bij ieder land in de hoofdcategorie vallen. Wanneer ik dit bij alle 19 hoofdcategorieën heb gedaan, moet ik deze resultaten met elkaar vergelijken. Hierbij kijk ik per land naar het aantal objecten dat onder een hoofdcategorie valt. De hoofdcategorie met de meeste objecten is dan de meest voorkomende categorie in dit land.

Op deze pagina zal ik mijn SPARQL query toe lichten.


## De query
De SPARQL query die ik in mijn applicatie gebruik is als volgt:
```javascript
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
SELECT ?subcategorie ?subcategorieLabel ?lat ?long ?land ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
<https://hdl.handle.net/20.500.11840/termmaster${termMasterId}> skos:narrower* ?subcategorie .
?cho edm:isRelatedTo ?subcategorie .
?cho dct:spatial ?plaats .
?subcategorie skos:prefLabel ?subcategorieLabel .
?plaats skos:exactMatch/gn:parentCountry ?land .
?land wgs84:lat ?lat .
?land wgs84:long ?long .
?land gn:name ?landLabel .
}
GROUP BY ?lat ?long ?land ?subcategorie ?landLabel ?subcategorieLabel
ORDER BY DESC(?choCount)
LIMIT 1000
```


## Breakdown

```javascript
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
```

Hier worden prefixes vastgesteld, deze prefixes zijn aangeleverd door Ivo en zorgen ervoor dat ik mijn query op een overzichtelijke manier kan samenstellen.

***

```javascript
SELECT ?subcategorie ?subcategorieLabel ?lat ?long ?land ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
```

Hier geef ik aan dat ik het aantal objecten per subcategorie per land wil ophalen. Verder geef ik mee welke properties ik in de rest van de query wil gebruiken.

***

```javascript
<https://hdl.handle.net/20.500.11840/termmaster${termMasterId}> skos:narrower* ?subcategorie .
```

In dit stukje code specificeer ik de hoofdcategorie van waarvan ik de subcategorieën wil gebruiken. Voor de 19 verschillende SPARQL query's is ```${termMasterId}``` het enige stukje code dat bij iedere query anders is. Ik heb een array gemaakt waarin ik alle termMasterId's heb gespecificeerd, ik loop door alle objecten in deze array heen met deze query, waardoor ik dus 19 verschillende queries uitvoer.

***

```javascript
?cho edm:isRelatedTo ?subcategorie .
?cho dct:spatial ?plaats .
?subcategorie skos:prefLabel ?subcategorieLabel .
```

Hier haal ik de objecten op van deze subcategorie en plaats.

***

```javascript
?plaats skos:exactMatch/gn:parentCountry ?land .
?land wgs84:lat ?lat .
?land wgs84:long ?long .
?land gn:name ?landLabel .
```

Hier specificeer ik dat ik de parentCountry van de objecten wil hebben, waar dus alleen landen uit voort komen. Daarna geef ik aan dat ik van dit land de lat en long wil hebben, en het label dat bij dit land hoort.

***

```javascript
GROUP BY ?lat ?long ?land ?subcategorie ?landLabel ?subcategorieLabel
ORDER BY DESC(?choCount)
LIMIT 1000
```

Hier geef ik aan hoe het gegroepeerd en geordend moet worden, en geef ik een limiet van 1000 resultaten mee.

***

De data die ik ophaal met deze query moet nog opgeschoond worden, hoe ik dat doe kun je lezen bij de [data ophalen en verwerken](https://github.com/DaanKos/functional-programming/wiki/Data-ophalen-en-verwerken) pagina.