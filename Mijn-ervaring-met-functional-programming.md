# Mijn ervaring met functional programming

Sinds ik codeer, ben ik eigenlijk altijd al **heel erg** object-oriented geweest in mijn JavaScript code. Toen ik tijdens de functional programming presentatie op dinsdag hoorde dat de uiteindelijke code die ik oplever zo functioneel mogelijk moet zijn, gebaseerd op functional programming dus, moest ik even slikken. Ik denk dat dit een behoorlijke stap gaat zijn voor mij, dus ik vreesde er wel een beetje voor dat ik langer zou doen over het schrijven van de JavaScript code. De presentatie was wel erg duidelijk, dus ik had er wel vertrouwen in dat ik het zou kunnen leren.

Om stapsgewijs kennis te maken met functional programming, heb ik een oefening gedaan omtrent het opschonen van data.
Hiervoor heb ik de door studenten ingevulde survey data van Datavis #2 gebruikte.

Hierbij besloot ik om te focussen op de antwoorden op de vraag "Wat is je lievelingskleur? (hex)". Hier stonden vooral veel hex codes zonder # in, maar ook plain text antwoorden als "Donkergrijs". Ik heb wat code geschreven die een # toevoegt waar het nodig is en antwoorden die niet in het HEX code format passen leeg maakt.

Ik heb dit aangepakt door eerst heel erg object-oriented JavaScript code te schrijven en daarna stap voor stap om deze code ombouwen naar functional-programming JavaScript code. Dit proces is te volgen in [Week 1](https://github.com/DaanKos/functional-programming/wiki/Week-1#dinsdag-5-november) in deze wiki.

Na deze oefening heb ik het gevoel dat ik Functional Programming een stuk beter begrijp. De voordelen van Functional Programming zijn erg duidelijk, het don't repeat yourself principe is erg sterk. Bij Functional Programming schrijf je functies die je vaker kunt en moet kunnen gebruiken. Door met zo'n mindset aan het werk te gaan, denk je beter na over wat je code nou precies moet doen en hoe je dat punt bereikt.

Bij Functional Programming is het belangrijk dat de het proces dat de input doorloopt om een output te geven, geen aanpassingen maakt aan dingen buiten dit proces. Je maakt dus geen variabelen aan **buiten** een functie die je daarna met de functie gaat aanpassen, en dus ook aangepast blijven na het proces. Je wilt dus geen globale variabelen gebruiken.

Wel vind ik het nog lastig om alle functies die in ES6 gebakken zitten te begrijpen en in hun volle potentie te gebruiken, maar hier maak ik wel grote sprongen in. Vooral Kris Kuiper heeft me hier goed bij geholpen.
