# Week 1

## Maandag - 4 november 2019

Op maandagochtend hebben we een introductie gehad voor functional programming. In dit vak gaan we aan de slag met het creëren van (statische) datavisualisaties met d3.

Vlak na deze introductie kwam Rik langs om ons wat te vertellen over de wensen die hij en het NMVW hebben op het gebied van interactieve datavisualisaties. Hij vertelde dat het Tropenmuseum begin 2020 een vaste opstelling wil plaatsen in het museum die meer over het verleden van het Tropenmuseum en de collectie van het NMVW verteld. Wij krijgen de mogelijkheid om voor deze opstelling een visualisatie te bedenken die de collectie van het NMVW visualiseert. Hierbij gaf Rik voorbeelden, zoals bijv. een top 10 met de meest voorkomende trefwoorden of een top 10 met de meest voorkomende voorwerp materialen.

Na deze presentatie ben ik begonnen met het brainstormen voor een concept voor een datavisualisatie. In eerste instantie dacht ik al snel aan iets met een (wereld)kaart. Dit vond ik eerst niet zo'n heel interessant idee, waardoor ik even uitweek naar iets in de categorie "Ontspanning, sport en spel", en hoe de objecten in deze categorie over de jaren zijn veranderd. Maar, toen ik wat dieper in de data dook zag ik dat er veel objecten zijn die onder deze categorie vallen, maar er eigenlijk niet helemaal bij passen (bijv. "Model van een kip" en "Bundel pakpapier"). Omdat de objecten die ik in deze categorie tegen kwam tegenvielen, heb ik dit idee geschrapt. Later gaf Laurens aan dat de GeoNames + Latitude en Longitude van objecten binnenkort in de database van het NMVW beschikbaar zullen zijn, waardoor ik toch graag iets met de locatie van de objecten wil doen.

Ik vond het behoorlijk lastig om tot een concreet concept te komen.

Uiteindelijk heb ik voor dit concept gekozen: Een wereldkaart waar per land/regio staat aangeven welk van de categorieen het meest voorkomt. Dit is later evt. uit te breiden door interactie toe te voegen waarin een specifieke tijdsperiode kan worden aangegeven voor deze data. 

![Conceptvoorbeeld](https://i.imgur.com/Gkgmqew.png)

_De gebruikte termen in dit voorbeeld zijn volledig willekeurig en zijn NIET gebaseerd op de data uit de database_

Meer informatie over het concept kun je vinden op de concept pagina in deze wiki!

## Dinsdag 5 november

Aan het begin van de dinsdag heb ik nog even een kleine aanpassing gemaakt in het voorbeeld van hoe ik wil dat de visualisatie er uit komt te zien. In dit voorbeeld heb ik wat kleur toegevoegd, wat het visueel wat aantrekkelijker en speelser maakt.

![Aangepast conceptvoorbeeld](https://i.imgur.com/BmB3guS.png)

Verder hebben we op dinsdag presentaties gehad over functional programming en de voordelen hiervan. Sinds ik codeer, ben ik eigenlijk altijd al **heel erg** object-oriented geweest in mijn JavaScript code. Toen ik tijdens deze presentatie hoorde dat de uiteindelijke code die ik oplever zo functioneel mogelijk moet zijn, gebaseerd op functional programming dus. Ik denk dat dit een behoorlijke stap gaat zijn voor mij, dus ik vrees er wel een beetje voor dat ik langer doe over het schrijven van de code. De presentatie was wel erg duidelijk, dus ik hoop dat ik het snel op kan pakken.

Ook heb ik op dinsdag mijn concept aan Cindy laten zien. Cindy leek benieuwd naar de uitwerking, en ze stelde een paar goede vragen. Ik merkte vooral dat ik eigenlijk geen doelgroep heb op dit moment, werken met een doelgroep in je achterhoofd maakt het makkelijker om te focussen. Op dit moment wil ik vooral graag weten of mijn uitwerking technisch mogelijk is, anders kan ik overgaan op een nieuw concept. Op woensdag komt Ivo weer langs en hoop ik antwoord te krijgen op deze vraag, zodat ik me kan stortten op de uitwerking of een nieuw concept.

Ik heb ook een oefening gedaan omtrent het opschonen van data. Dit heb ik eerst erg object-oriented geschreven. De data die ik hiervoor gebruikte was de door studenten ingevulde survey resultaten van Datavis #2. Hier heb ik de vraag "Wat is je lievelingskleur? (hex code)" aangepakt. Hier stonden vooral veel hex codes zonder # in, maar ook plain text antwoorden als "Donkergrijs". Ik heb wat code geschreven die een # toevoegt waar het nodig is en antwoorden die niet in het HEX code format passen leeg maakt.

Omdat ik deze code eerst met een object-oriented mindset had geschreven, was deze code behoorlijk lang.
<details>
  <summary>De object-oriented werkende code (click me!)</summary>

```javascript
var favouriteColorString = `#306B6D
turqoise
#FFD733
#f5e2e3
#b02727
#309E9E
#5E80CE
b23535
#00a2ff

#E7CC84
#562f7e
64e5c9
#71EADB
#00ffef
cecb9f
#000218
 #40E0D0
#77dd77

eb9c98
#ff6781
000000
AAF0D1
Donkergrijs
 #17AB98
#2271b3 
#008080
#01BABA
#BBD3DF
#28d37e
#333333
Navy blue
#ff793f
#ff0000
9.26E+05
#0c0075
alle kleuren op zijn tijd
45150d
#00d5eb
a85418
ffa4b5
#346d0c
#F83064
57AFE2
cc7833
#ED8FAD
0014d0
#f8bdc6
#00ffe1
#5a005a
#006699
40E0D0
#1caed3
FCE900
#2c3e50

#832032
#567787
#e7b0f7
#24bbe0
296a9d
#f98b88
#000
#FF0000
#000080
FFF
#000000
#654321
#7F0000
blouw
#2a476f
D0021B
#55168c
000
#0042b5
5BBBE8

#a8ceeb
#72313e
#f2ecdf
#48d1cc
`

var favouriteColorArray = favouriteColorString.split('\n');

function addHashtags(fedArray){
    var arrayWithAddedHashtags = [];
    var currentString = "";
    for (currentString of fedArray){
        currentString = removeWhiteSpace(currentString);
        var doesStringNeedHashtag = checkIfHashtagIsNeeded(currentString);
        var isStringCorrectLength = checkIfStringLengthIsCorrect(currentString);


        if (doesStringNeedHashtag == 1 && isStringCorrectLength == 1){
            arrayWithAddedHashtags.push("#" + currentString);
        } else if (doesStringNeedHashtag == 1 && isStringCorrectLength == 0) {
            currentString = "";
            arrayWithAddedHashtags.push(currentString);
            console.log("This string is unfitting for this format, making it empty");
        } else {
            arrayWithAddedHashtags.push(currentString);
        }
    }
    return arrayWithAddedHashtags
}

function removeWhiteSpace(stringThatNeedsWhiteSpaceRemoved){
    return stringThatNeedsWhiteSpaceRemoved.replace(/\s/g, '');
}

function checkIfStringLengthIsCorrect(stringThatNeedsLengthCheck){
    if (stringThatNeedsLengthCheck.length == 6 || stringThatNeedsLengthCheck == 3 ){
        return 1;
    } else {
        return 0;
    }
}

function checkIfHashtagIsNeeded(stringThatNeedsHashtagCheck){
    if (stringThatNeedsHashtagCheck.charAt(0) == "#"){
        console.log("String doesn't need hasthag")
        return 0;
    } else {
        console.log("String needs hashtag")
        return 1;
    }
}

addHashtags(favouriteColorArray);
```

</details>

Daarna ben ik begonnen met het herschrijven van de code met een functional programming mindset. Op dinsdag ben ik tot deze code gekomen, hier wil ik woensdag evt. nog even mee verder gaan.

<details>
   <summary>De eerste stap richting functional programming werkende code (v1) (click me!)</summary>

```javascript
var favouriteColorString = `#306B6D
turqoise
#FFD733
#f5e2e3
#b02727
#309E9E
#5E80CE
b23535
#00a2ff

#E7CC84
#562f7e
64e5c9
#71EADB
#00ffef
cecb9f
#000218
 #40E0D0
#77dd77

eb9c98
#ff6781
000000
AAF0D1
Donkergrijs
 #17AB98
#2271b3 
#008080
#01BABA
#BBD3DF
#28d37e
#333333
Navy blue
#ff793f
#ff0000
9.26E+05
#0c0075
alle kleuren op zijn tijd
45150d
#00d5eb
a85418
ffa4b5
#346d0c
#F83064
57AFE2
cc7833
#ED8FAD
0014d0
#f8bdc6
#00ffe1
#5a005a
#006699
40E0D0
#1caed3
FCE900
#2c3e50

#832032
#567787
#e7b0f7
#24bbe0
296a9d
#f98b88
#000
#FF0000
#000080
FFF
#000000
#654321
#7F0000
blouw
#2a476f
D0021B
#55168c
000
#0042b5
5BBBE8

#a8ceeb
#72313e
#f2ecdf
#48d1cc
`

var favouriteColorArray = favouriteColorString.split('\n');

function addHashtags(fedArray){
    var arrayWithAddedHashtags = [];
    var currentString = "";
    for (currentString of fedArray){
        currentString = removeWhiteSpace(currentString);

        if (checkIfHashtagIsNeeded(currentString) && checkIfStringLengthIsCorrect(currentString)){
            arrayWithAddedHashtags.push("#" + currentString);
        } else if (doesStringNeedHashtag == true && isStringCorrectLength == false) {
            currentString = "";
            arrayWithAddedHashtags.push(currentString);
            console.log("This string is unfitting for this format, making it empty");
        } else {
            arrayWithAddedHashtags.push(currentString);
        }
    }
    return arrayWithAddedHashtags
}

function removeWhiteSpace(stringThatNeedsWhiteSpaceRemoved){
    return stringThatNeedsWhiteSpaceRemoved.replace(/\s/g, '');
}

function checkIfStringLengthIsCorrect(stringThatNeedsLengthCheck){
    return (stringThatNeedsLengthCheck.length == 6 || stringThatNeedsLengthCheck == 3)
}

function checkIfHashtagIsNeeded(stringThatNeedsHashtagCheck){
    return (stringThatNeedsHashtagCheck.charAt(0) != "#")
}

addHashtags(favouriteColorArray);
```

</details>

Aan het eind van de dag heeft Laurens nog een presentatie gegeven over het opschonen van data binnen d3 en wat voor mogelijkheden je daarmee hebt. Het was al wat laat, dus ik heb niet alles even goed kunnen volgen. Ik ben benieuwd wat ik allemaal zou kunnen maken met d3, maar ben voor nu vooral bezorgd om mijn concept en het ophalen van de benodigde data ervan. Ik ga morgen (woensdag) aan Ivo vragen of het mogelijk is om de benodigde data op te halen, anders moet ik overgaan op een ander concept.

## Woensdag 6 november

Op woensdag begon ik waar ik dinsdag mee eindigde, het herschrijven van mijn code met een functional programming mindset. Na het lezen van documentatie, kijken van tutorials en het onderzoeken van de functies die in ES6 zitten, heb ik wat aanpassingen gemaakt aan de code waar ik gistermiddag mee eindigde. De code is waarschijnlijk nog niet perfect, maar ik heb wel weer een stap kunnen zetten.

<details>
<summary>De tweede stap richting functional programming werkende code (v2) (click me!) </summary>

```javascript
const favouriteColorString = `#306B6D
turqoise
#FFD733
#f5e2e3
#b02727
#309E9E
#5E80CE
b23535
#00a2ff

#E7CC84
#562f7e
64e5c9
#71EADB
#00ffef
cecb9f
#000218
 #40E0D0
#77dd77

eb9c98
#ff6781
000000
AAF0D1
Donkergrijs
 #17AB98
#2271b3 
#008080
#01BABA
#BBD3DF
#28d37e
#333333
Navy blue
#ff793f
#ff0000
9.26E+05
#0c0075
alle kleuren op zijn tijd
45150d
#00d5eb
a85418
ffa4b5
#346d0c
#F83064
57AFE2
cc7833
#ED8FAD
0014d0
#f8bdc6
#00ffe1
#5a005a
#006699
40E0D0
#1caed3
FCE900
#2c3e50

#832032
#567787
#e7b0f7
#24bbe0
296a9d
#f98b88
#000
#FF0000
#000080
FFF
#000000
#654321
#7F0000
blouw
#2a476f
D0021B
#55168c
000
#0042b5
5BBBE8

#a8ceeb
#72313e
#f2ecdf
#48d1cc
`

const favouriteColorArray = favouriteColorString.split('\n');

function addHashtags(fedArray){
    return newArray = fedArray.map(function(currentString) {
        currentString = removeWhiteSpace(currentString);
        if (checkIfHashtagIsNeeded(currentString) && checkIfStringLengthIsCorrect(currentString)){
            currentString = "#" + currentString;
        } else if (checkIfHashtagIsNeeded(currentString)) {
            currentString = "";
        } else {
            currentString;
        } return currentString
    })
}

function removeWhiteSpace(stringThatNeedsWhiteSpaceRemoved){
    return stringThatNeedsWhiteSpaceRemoved.replace(/\s/g, '');
}

function checkIfStringLengthIsCorrect(stringThatNeedsLengthCheck){
    return (stringThatNeedsLengthCheck.length == 3 || stringThatNeedsLengthCheck.length == 6)
}

function checkIfHashtagIsNeeded(stringThatNeedsHashtagCheck){
    return (stringThatNeedsHashtagCheck.charAt(0) != "#")
}

addHashtags(favouriteColorArray);
```
</details>

Ook heeft Ivo mij geholpen met het bedenken van een manier waarop ik de benodigde data op kan halen uit de database. Het duurde even voordat we een oplossing hadden, maar uiteindelijk heeft Ivo een manier bedacht;

Ik haal voor iedere categorie binnen de database op hoeveel items ieder land heeft binnen deze categorie. Dit gebeurt server side. Om de gehele collectie te kunnen pakken, moet ik dus 19(!) sparql requests doen. Wanneer ik al deze data heb, moet ik per land alle aantallen per categorie met elkaar gaan vergelijken om er zo achter te komen welke categorie de meeste items bevat en dus de meestvoorkomende categorie is.

Ik weet niet of dit problemen op gaat leveren, het feit dat ik 19 requests moet uitvoeren.

<details>
<summary>De sparql query op dit moment</summary>

```javascript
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
    <https://hdl.handle.net/20.500.11840/termmaster2091> skos:narrower* ?subcategorie .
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
```

</details>

Om uit een andere categorie de object aantallen op te halen, moet ik in ```<https://hdl.handle.net/20.500.11840/termmaster2091> skos:narrower* ?subcategorie .```  de termmaster aanpassen.

Ik heb direct een [SPARQL query](https://github.com/DaanKos/functional-programming/wiki/SPARQL-query) pagina in m'n wiki aangemaakt om de query in stappen op te delen om het duidelijk te houden voor mezelf.

Op donderdag wil ik verder werken aan het verwerken van de data die ik met deze query ophaal. Ik moet namelijk best nog wat doen met de opgehaalde data om het bruikbaar te maken.

Ik heb, om het voor mezelf allemaal op een rijtje te krijgen, opgeschreven wat de stappen zijn die de data moet doorlopen:

**Start loop**

1. Voeg mainCategory toe aan ieder item in de array

_De opgehaalde data geeft alleen de labels van de subcategorieen, en niet van de hoofdcategorie die om de subcategorieen heen zit. Ik heb met Ivo besproken of dit anders kon, maar hij dacht dat het verstandiger is om de subcategorieen op te halen. In de toekomst kan ik deze stap misschien nog in de SPARQL query verwerken, maar voor nu is dit de eerste stap die ik neem_

2. Check of er al een object in de temporary array is die hetzelfde landlabel heeft als het huidige item in de loop

3. Antwoord op 2 is nee? Maak object in temporary array aan met hetzelfde landlabel en choCount als het huidige item in de loop

4. Antwoord op 3 is ja? Zoek het object met hetzelfde landlabel, pak daarvan de choCount. Voeg de choCount value van het huidige item in de loop toe aan de choCount value van het object met hetzelfde landlabel in de temporary array. Zet het resultaat van deze berekening als choCount value bij het object in de temporary array.

Op deze manier zou ik een nieuwe, temporary array maken waar per land zichtbaar is hoeveel items er onder de mainCategory vallen. Ik tel dus alle waardes waarbij het landLabel gelijk is (per land dus) bij elkaar op, waardoor ik weet hoeveel items een land heeft onder bijv. de categorie "Wapens".

Morgen wil ik een oplossing bedenken voor hetgene wat ik eigenlijk echt wil weten, welke categorie de meeste objecten heeft, per land.

## Donderdag 7 november
Op donderdag was ik ziek en ben ik thuis gebleven. Ik heb op donderdag dus helaas weinig kunnen doen. Wel heb ik nog het een en ander geprobeerd met mijn code, maar ik kon me slecht concentreren.

Bij het verwerken van de opgehaalde data loop ik tegen wat problemen aan. Ik weet vrij zeker dat hier oplossingen voor zijn, maar ik moet er even met een helder hoofd naar kijken en dat lukt op dit moment niet. Ik hoop dat ik hier op vrijdag uit ga komen.

## Vrijdag 8 november
Op vrijdag ben ik direct verder gegaan met waar ik gebleven was. In de ochtend heeft Kris Kuiper mij geholpen met het opzetten van een goede code structuur, ik neigde weer wat richting object-oriented programming te gaan in mijn code, wat natuurlijk niet de bedoeling is.

Een goede eerste stap die ik nu neem in mijn code is het verwerken van de opgehaalde data in nieuwe JavaScript objecten met een makkelijker werkbare structuur.

Opgehaalde data
```javascript
choCount: Object { type: "typed-literal", datatype: "http://www.w3.org/2001/XMLSchema#integer", value: "14120" }
landLabel: Object { type: "literal", value: "Indonesia" }
subcategorie: Object { type: "uri", value: "https://hdl.handle.net/20.500.11840/termmaster1840" }
subcategorieLabel: Object { type: "literal", value: "werpwapens, projectielen, vuurwapens en accessoires" }
```

Data in nieuwe structuur
```javascript
landLabel: "Indonesia"
mainCategory: mainWapens
objectCount: 14120
subCategory: "werpwapens, projectielen, vuurwapens en accessoires"
```

<details>
<summary>Om dit te verwerkelijken gebruik ik deze code (click me!)</summary>

```javascript
export default function(mainCategory, results) {
    return results
        .map(result => {
            return {
                mainCategory,
                subCategory: result.subcategorieLabel.value,
                landLabel: result.landLabel.value,
                objectCount: Number(result.choCount.value)
            }
        })
}
```

</details>

Hierbij is mainCategory een waarde die je zelf mee moet geven, dit verschilt per SPARQL query.

Op deze manier versimpel ik de data waar ik mee aan de slag ga, zo is het aantal objecten nu een nummer en bevatten de objecten alleen de data die ik ook echt gebruik.

Ook heb, samen met Kris Kuiper, een functie geschreven waarbij ik een nieuwe array met een nieuw format creëer. In deze array worden alle objectCount's van de subcategorieën bij elkaar opgeteld per land. Zo kom ik er achter wat de objectCount van de hoofdcategorie is, per land.

<details>
<summary>De code waar de data wordt vergeleken en een nieuwe array wordt aangemaakt (click me!)</summary>

```javascript
.reduce((newItems, currentItem) => {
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
		}, []
```

</details>

Ook heb ik op vrijdag een check-up gehad bij Laurens. Hij zei dat ik goed op weg was, en mijn huidige concept uitdagend genoeg is voor mij. Dit was natuurlijk fijn om te horen.