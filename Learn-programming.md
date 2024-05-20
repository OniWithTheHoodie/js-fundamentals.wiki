## Basic Operators

Voor Learnprogramming.online ben ik eerst begonnen aan de fundementals. 

Ik heb hier wat uitleg gekregen over hoe je variablen kunt gebruiken de eerste variable ging specifiek over let en dat je de let variable en de naam die je het geeft aan kunt spreken op de directe naam van de variable en hergebruiken. 

```js

let x = 2

```

Met daarbij ook de operators die je kunt gebruiken met variables `*,+,-,/` je krijgt uitleg ook over hoe je de operators met variables kunt gebruiken. 

```js 

let a = 10
let b = 5

a * b // 150
a + b // 15
a - b // 5
a / b // 2

```

Console.log is ook handig wat word aangegeven dat je het kunt gebruiken om te zien wat een resultaat gaat zijn of om mee te debuggen.

```js 

let a = 10
let b = 5

console.log(a + b) // 15
console.log(a + b +c) // geeft C is undefined dus hier zou ik een variable voor kunnen maken 

```

vanuit het werken met variables krijg je uitleg over hoe functies werkt een functie is een hergebruikbaar stuk code dat uitgevoerd wordt gebaseerd op een logica en waar je met een `return` statement een resultaat op kunt vragen. 

`return` kan alleen in een functie gebruikt worden 

```js

## Basic Function

// eerst geef je aan dat de stuk code die geschreven wordt een function is. De function geef je een naam in dit geval is de naam double en geef je een parameter mee de parameter zet je in parenthesess `()` een parameter is een placeholder dat kan zijn een string, number of een list. Ik heb hier number als parameter gegeven.

function double(number) {

//hier wil ik dat de functie de parameter number terug stuurt
return number

}

```

```js

function double(number) {

// In de code hierboven gaf ik aan dat ik wil dat de functie number terug stuurt maar dit keer geef ik een operater mee van * 2

return number * 2

}

//nu kan ik ook de functie die ik heb geschreven her gebruiken door de functie naam te roepen en een parameter mee te geven. double is de functie naam en de parameter geef ik een number van 10

double(10) // antwoord is dan 20(10 x 2)

// deze functie kan ik blijven hergebruiken door de parameter mee te geven 

double(2) // antwoord is 4(2 x 2)

// wat er gebeurd is double voert de code die tussen in de functie zit number * 2 en als ik double(10) buiten de functie schrijf dan berekend het het 10 x 2 

// en om de antwoord te controleren of het werkelijk klopt kan ik console.log gebruiken 
console.log(double(10))
of 
console.log(double(2))


```

Hoe je de parameter moet gebruiken. de parameter kun je alleen binnen de functie gebruiken 
```js

// number wordt tussen in de parenthesis gedefineerd
function double(number) {
    // number kan alleen binnen de functie gebruikt worden
    return number * 2
}
// number parameter moet je niet buiten de functie gebruiken

```

## Basic Function 2

functies kunnen meerdere parameters hebben ze moeten met een een spatie en komma geschreven worden maakt het beter leesbaar en ook makkelijker om te hergebruiken 

```js

function triple(number, text) {

return number * 3

}

```

The number variable dat meegegeven is aan de functie triple is een parameter. De 5 en 10 dat is meegegeven aan de tripple zijn argumenten.

```js

function triple(number) {

return number * 3

}

triple(5)
tirple(10)

```

## Variable(.length)

.length is een property(eigendom) van string dat de nummer van een karakter in een string terug stuurt.

Het is de enigste property op een string. Het woord property in dit geval is soort van een eigenschap van een string dat al berekend(computed) is.

Er wordt aangegeven in Learn programming dat er meestal veel gemaakte fouten zijn met het declareren van of gebruikt van `.length`. Veel gemaakte fouten is dat het op deze manier gebruikt wordt. `"city".length` en dat is niet hoe je het hoort te gebruiken. Dit zal altijd het resultaat 4 terug sturen omdat je de lengte van het woord city krijgt en niet het variable city.

Dus City is een variable dat een string vertegenwoordigd. Als je een variable oproept moet het niet gewrapt worden in dubbel quotes.

**voorbeeld**

```js

let city = "Stockholm"
city.length //Dit stuurt terug het resultaat 9, Stockholm heeft in dit geval 9 karakters.

```
## String

Een string is een tekst, een set van karakters dat je kunt schrijven dat verschillende dingen kan vertegenwoordigen zoals naam, stad, land, omschrijving, product, titel etc. Strings beginnen met een double quote '"' en eindigt met een double quote `"`. Het vergeten van de double quotes bij het schrijven van een string zijn vaak voorkomende fouten die gemaakt worden.  

Programeer talen hebben wat we noemen data types, er zijn verschillende soort tyoes dan een variable kan opslaan. In het echte leven, een nummer bijvoorbeeld (35) is een andere dan een naam als voorbeeld (Sam). De een is nummer en de ander een string.

Voorbeeld code waar er 2 variables worden gemaakt

```js

let year = 2020 // year is 2020
let nextDecade = year + 10 // nextDecade heeft de waarde van 2030 omdat year wordt meegegeven dat is 2020 + 10

```

Als je de eerste keer een variable definieert, moet je het defineren met een let, hoe dan ook, De volgende keer je dezelfde variable hergebruikt. moet je het niet nog een keer met een let defineren hier is een voorbeeld.

```js

let year = 2020
year = 2030

```
Hoe weet Javascript dat year een variable is en niet een string ? Omdat het alleen een string zal zijn als het in een double quote zit `"`

Als je `let city = Amsterdam`, codeerd zal de programeer taal denken dat Amsterdam een variable is en dit is niet het geval. Er is geen bestaande variable genaamd Amsterdam. Inplaats daarvan willen we de tekst amsterdam opgeslagen hebben in let city. Dus moet het gewrapped worden in double quotes.

Dit defineerd dat `city` een variable is en Amsterdam een string Amsterdam begint en eindigt met een double quote `"` `let city = "Amsterdam"`.

## Console.log

Bij het schrijven van variables en functions, wordt het moeilijker om te onthouden wat sommige waardes zijn van een variable, Dus is het handig om console.log te gebruiken om het te kunnen realiseren.

Dit is een handige functie voor developers, niet het eind gebruiker.

```js

let name = "Sam"
console.log(name) // zal de waarde Same in de log tonen

let age = 20
console.log(age) // zal de waarde 20 in de log tonen

```

Het voordeel hiervan is dat je waarde van deze variablen kunt realiseren omdat het uiteindelijk ingewikkelder gaat worden bij het schrijven van een block code wat `console.log()` erg waardevol maakt.

`console.log()` helpt je ook om bugs te vinden

Voorbeeld code stel dat je niet weet wat de waarde van number * 2 gaat zijn. En je wilt `console.log()` gebruiken. Moet je het zo gebruiken

```js

function double(number) {

console.log(number * 2)
return number * 2
// In dit geval wird de return in de functie als laatst gerunt en return stopt het functie.

}

```

```js

function double(number) {


console.log(number * 2)
return number * 2

}
let result = double(4)

//resultaat is 8 en ook in de console log zien wij 8

``

`console.log()` vervangt niet return het verander ook niet het resultaat van de functie het laat je alleen de waarde in een string of nummer zien in de console.


Een andere voorbeeld hoe je het kun gebruiken als je bijvoorbeeld meerdere parameters hebt.

```js

function sum(a, b) {

return a + b

}

console.log(sum(3, 5)) // Zal in de console 8 weergeven
console.log(sum(4, 1)) // Zal in de console 5 weergeven

```

## Strings 2

.toUpperCase() geeft de mogelijkheid om een copy te maken van een string en het te converteren van elke karakter naar hoofdletters. bijvoorbeeld van "alex" naar "Alex"

Voorbeeld code:

```

let name = "alex"
let shouting = name.toUpperCase()
console.log(shouting) // resultaat is Alex
console.log(name) // resultaar blijft het zelfde alex

```

Wat ook belangerijk is ondescheid kunnen maken tussen methodes en properties,

name.lenght is een property en name.toUpperCase() is een methode. Methodes hebben parenthesses `()` nodig aan het einde om te werken.

Een methode is een functie met het verschil dat de methode geroepen word op iets. Als voorbeeld `.toUpperCase()` is een methode dat opgeroepen wordt op een string.

```js

let name = "SaM"
let lowercased = name.toLowerCase()
console.log(lowercased) // "sam"
console.log(name) // "SaM" blijft het zelfde
 
```

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/3b8a0fb7-aea9-4389-b7ab-9248e371362b)

