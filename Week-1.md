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
  <summary>### **De object-oriented werkende code**</summary>

```
// Note that I had first copy-pasted the full list of answers and saved it as a string, this code is not here because it would make this codeblock 85 lines longer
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
```

</details>

Ik heb deze code, mede met hulp van Kris Kuiper, zo kort mogelijk herschreven waarbij ik een functional programming mindset had. Sommige delen hiervan kostten mij meer moeite om te begrijpen dan anderen.