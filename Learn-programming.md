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
## Project Calculator

Als eerste project was er al calculator gemaakt en die moest afgemaakt worden door 4 gemaakte verder uit te werken om een eind resultaat te hebben waar de calculator bruikbaar is.

**Voorgeschreven**

```html

<nav class="navbar">
    <h1 class="nav-brand">Calculator</h1>
</nav>

<main class="container">
  <input type="text" id="output" readonly />
  <div id="calculator">
    <button class="number">1</button>
    <button class="number">2</button>
    <button class="number">3</button>
    <button class="operation" data-action="divide"> ÷ </button>
    <button class="number">4</button>
    <button class="number">5</button>
    <button class="number">6</button>
    <button class="operation" data-action="multiply"> × </button>
    <button class="number">7</button>
    <button class="number">8</button>
    <button class="number">9</button>
    <button class="operation" data-action="subtract"> - </button>
    <button class="number zero">0</button>
    <button class="equal"> = </button>
    <button class="operation" data-action="sum"> + </button>
  </div>
</main>

```

```css

:root {
  --white: #fff;
  --black: #000;

  /* Primary colors*/
  --primary-1: #D07A1C;
  --primary-2: #E79E4F;
  --primary-3: #E1B98E;
  --primary-4: #F8D9B7;
  --primary-5: #FCF0E3;

  /* Neutral colors */
  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  /* Accent-blue colors */
  --accent-1: #970e3d;
  --accent-2: #c43464;
  --accent-3: #de7699;
  --accent-4: #e6c3ce;
  --accent-5: #fff2f7;
}

body {
  background-color: var(--neutral-5);
  margin: 0;
}

h1 {
  font-size: 36px;
  font-weight: 600;
}

h2 {
  font-size: 28px;
  font-weight: 500;
}

h3 {
  font-size: 24px;
  font-weight: normal;
}

p {
  line-height: 30px;
  font-size: 18px;
}

a {
  color: var(--primary-2);
  font-weight: bold;
  text-decoration: none;
}
a:hover {
  text-decoration: underline;
}

.rounded {
  border-radius: 30px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

/* BUTTONS */
.btn {
  border-radius: 3px;
  display: inline-block;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  padding: 13px 40px;
  border: 0;
  transition: background-color 200ms, color 200ms;
}

.btn-default {
  color: var(--white);
  background-color: var(--primary-1);
}

.btn-default:hover,
.btn-outline:hover {
  color: var(--white);
  background-color: var(--primary-2);
  text-decoration: none;
}

.btn-default:active,
.btn-outline:active {
  color: var(--primary-1);
  background-color: var(--primary-4);
}

.btn-default[disabled],
.btn-outline[disabled] {
  color: var(--primary-4);
  background-color: var(--primary-5);
  cursor: default;
}

.btn-accent {
  color: var(--white);
  background-color: var(--accent-1);
}

.btn-accent:hover {
  color: var(--white);
  background-color: var(--accent-2);
  text-decoration: none;
}

.btn-accent:active {
  color: var(--accent-1);
  background-color: var(--accent-4);
}

.btn-accent[disabled] {
  color: var(--accent-4);
  background-color: var(--accent-5);
  cursor: default;
}

.btn-outline {
  color: var(--primary-1);
  background-color: var(--primary-4);
  border: var(--primary-1) 2px solid;
  box-shadow: 1px 1px 7px #c4c4c4;
  padding: 8px 25px;
  border-radius: 10px;
}

/* FORMS */
.form h2 {
  font-size: 24px;
  font-weight: 400;
}

.form h3 {
  font-size: 20px;
  font-weight: 300;
  margin-bottom: 15px;
}

.form-section {
  border-bottom: var(--neutral-4) solid 1px;
  margin-bottom: 20px;
}

.input-required {
  color: var(--primary-2);
  text-decoration: none;
  font-weight: bold;
  padding: 0 1px;
}

.label {
  display: block;
  font-weight: 500;
}

.input {
  font-size: 16px;
  margin-top: 1em;
  margin-bottom: 1.5em;
  padding: 0.75em 0.5em;
  min-width: 200px;
  border: none;
  border-left: 7px solid var(--neutral-4);
  transition: border-left-color 160ms;
  background-color: white;
}

::placeholder {
  color: var(--neutral-3);
}

.input:focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

/* NAVBAR */
.navbar {
  background-color: white;
  padding: 10px;
  box-shadow: 0px 3px 7px 1px rgba(0, 0, 0, 0.07),
    0px -3px 7px 1px rgba(0, 0, 0, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.nav-brand {
  font-weight: 450;
  text-decoration: none;
  padding-left: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  color: initial;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background-color: var(--primary-1);
  color: white;
  border: 1px solid white;
}

.table th {
  padding: 15px;
}
.table td {
  padding: 10px;
}

.table tbody {
  font-size: 18px;
  border: 1px solid white;
}
.table tbody tr:nth-child(2n) {
  background-color: white;
}

.table tbody tr:nth-child(2n + 1) {
  background-color: var(--neutral-5);
}

/*********/

.names-input {
    display: grid;
    grid-template-columns: 1fr 1fr;
}

#output {
    margin-bottom: 20px;
    font-size: 24px;
    outline: none;
    border-radius: 5px;
    padding: 10px 5px;
    border: 0;
}
#calculator {
    display: grid;
    grid-template-columns: repeat(4, 50px);
    grid-template-rows: repeat(4, 50px);
    grid-gap: 10px;
    max-width: 230px;
    background-color: #dcdcdc;
    padding: 15px;
    border-radius: 4px;
}
#calculator button {
    border-radius: 4px;
    outline: none;
    border: 1px solid var(--neutral-3);
}
#calculator button:active {
    background-color: var(--primary-1);
    color: white;
}
.zero {
    grid-column: 1 / span 2;
}
.operation,
.equal {
    font-weight: bold;
    font-size: 16px;
}

```

```js

import {sum, subtract, multiply, divide} from "./calculator.js"

let output = document.querySelector("#output")

let firstNumber = 0
let operation = null
let resetAfterOperation = false

document.querySelectorAll("#calculator .number").forEach(button => {
    button.addEventListener("click", event => {
        let value = event.currentTarget.textContent
        if (resetAfterOperation) {
            output.value = value
            resetAfterOperation = false
        } else {
            output.value += value
        }
    })
})

document.querySelectorAll("#calculator .operation").forEach(button => {
    button.addEventListener("click", event => {
        firstNumber = Number.parseInt(output.value)
        operation = event.currentTarget.dataset.action
        resetAfterOperation = true
    })
})

const equal = document.querySelector("#calculator .equal")
equal.addEventListener("click", () => {
    if (!operation){
        return
    }
    resetAfterOperation = true
    let secondNumber = Number.parseInt(output.value, 10)

    if (operation === "sum") {
        output.value = sum(firstNumber, secondNumber)
    } else if (operation === "subtract") {
        output.value = subtract(firstNumber, secondNumber)
    } else if (operation === "multiply") {
        output.value = multiply(firstNumber, secondNumber)
    } else if (operation === "divide") {
        output.value = divide(firstNumber, secondNumber)
    }
    //reset operation
    operation = null
})

```

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/3b8a0fb7-aea9-4389-b7ab-9248e371362b)

Code die ik verder moest uitwerken door het implimenteren van de +, -, x en / functie

```js

export function sum(a, b) {
    return a + b
}

export function subtract(a, b) {
    return a - b 
}

export function multiply(a, b) {
    return a * b
}

export function divide(a, b) {
    return a / b
}

```

## Project recap

* Defineren van variables
* gebruik van operatorer
* functies verder uitwerken
* werken met nummers
* werken met strings

## Project 2 Name variation app

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/26be63f6-05c6-4570-a295-fd0bd11e944f)

**Voorgeschreven code**

```html

<nav class="navbar">
    <h1 class="nav-brand">Name variations</h1>
</nav>

<main class="container">
    <div>
        <label class="label" for="component-name">Enter your name</label>
        <input type="text" class="input" placeholder="Your name" id="your-name" autocomplete="off">
    </div>

    <table class="table" border="1">
        <thead>
            <tr>
                <th width="200px">Variation</th>
                <th>Result</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Number of characters</td>
                <td id="answer1"></td>
            </tr>
            <tr>
                <td>Lower case</td>
                <td id="answer2"></td>
            </tr>
            <tr>
                <td>Upper case</td>
                <td id="answer3"></td>
            </tr>
        </tbody>
    </table>
</main>

```

```css

:root {
  --white: #fff;
  --black: #000;

  /* Primary colors*/
  --primary-1: #D07A1C;
  --primary-2: #E79E4F;
  --primary-3: #E1B98E;
  --primary-4: #F8D9B7;
  --primary-5: #FCF0E3;

  /* Neutral colors */
  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  /* Accent-blue colors */
  --accent-1: #970e3d;
  --accent-2: #c43464;
  --accent-3: #de7699;
  --accent-4: #e6c3ce;
  --accent-5: #fff2f7;
}

body {
  background-color: var(--neutral-5);
  margin: 0;
}

h1 {
  font-size: 36px;
  font-weight: 600;
}

h2 {
  font-size: 28px;
  font-weight: 500;
}

h3 {
  font-size: 24px;
  font-weight: normal;
}

p {
  line-height: 30px;
  font-size: 18px;
}

a {
  color: var(--primary-2);
  font-weight: bold;
  text-decoration: none;
}
a:hover {
  text-decoration: underline;
}

.rounded {
  border-radius: 30px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

/* BUTTONS */
.btn {
  border-radius: 3px;
  display: inline-block;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  padding: 13px 40px;
  border: 0;
  transition: background-color 200ms, color 200ms;
}

.btn-default {
  color: var(--white);
  background-color: var(--primary-1);
}

.btn-default:hover,
.btn-outline:hover {
  color: var(--white);
  background-color: var(--primary-2);
  text-decoration: none;
}

.btn-default:active,
.btn-outline:active {
  color: var(--primary-1);
  background-color: var(--primary-4);
}

.btn-default[disabled],
.btn-outline[disabled] {
  color: var(--primary-4);
  background-color: var(--primary-5);
  cursor: default;
}

.btn-accent {
  color: var(--white);
  background-color: var(--accent-1);
}

.btn-accent:hover {
  color: var(--white);
  background-color: var(--accent-2);
  text-decoration: none;
}

.btn-accent:active {
  color: var(--accent-1);
  background-color: var(--accent-4);
}

.btn-accent[disabled] {
  color: var(--accent-4);
  background-color: var(--accent-5);
  cursor: default;
}

.btn-outline {
  color: var(--primary-1);
  background-color: var(--primary-4);
  border: var(--primary-1) 2px solid;
  box-shadow: 1px 1px 7px #c4c4c4;
  padding: 8px 25px;
  border-radius: 10px;
}

/* FORMS */
.form h2 {
  font-size: 24px;
  font-weight: 400;
}

.form h3 {
  font-size: 20px;
  font-weight: 300;
  margin-bottom: 15px;
}

.form-section {
  border-bottom: var(--neutral-4) solid 1px;
  margin-bottom: 20px;
}

.input-required {
  color: var(--primary-2);
  text-decoration: none;
  font-weight: bold;
  padding: 0 1px;
}

.label {
  display: block;
  font-weight: 500;
}

.input {
  font-size: 16px;
  margin-top: 1em;
  margin-bottom: 1.5em;
  padding: 0.75em 0.5em;
  min-width: 200px;
  border: none;
  border-left: 7px solid var(--neutral-4);
  transition: border-left-color 160ms;
  background-color: white;
}

::placeholder {
  color: var(--neutral-3);
}

input:focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

/* NAVBAR */
.navbar {
  background-color: white;
  padding: 10px;
  box-shadow: 0px 3px 7px 1px rgba(0, 0, 0, 0.07),
    0px -3px 7px 1px rgba(0, 0, 0, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.nav-brand {
  font-weight: 450;
  text-decoration: none;
  padding-left: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  color: initial;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background-color: var(--primary-1);
  color: white;
  border: 1px solid white;
}

.table th {
  padding: 15px;
}
.table td {
  padding: 10px;
}

.table tbody {
  font-size: 18px;
  border: 1px solid white;
}
.table tbody tr:nth-child(2n) {
  background-color: white;
}

.table tbody tr:nth-child(2n + 1) {
  background-color: var(--neutral-5);
}

```

Code dat uitgewerkt moet worden

```js

/** @param {string} name */
export function getNumberOfChars(name) {
    // return the number of characters in: name
   return name.length
}


/** @param {string} name */
export function getLower(name) {
    // return name all in lower case (example: "ABC" becomes "abc")
  return name.toLowerCase()
}

/** @param {string} name */
export function getUpper(name) {
    // return name all in upper case (example: "abc" becomes "ABC")
 return name.toUpperCase()
}

```

**eind resultaat**

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/c840b721-4c34-4881-8a9d-3ca3f147b0e0)


## Booleans

Booleans zijn of waar of onwaar 

voorbeeld canVote krijgt een waarde van true `let canVote = true`

dit creëert een variable waar de waarde een boolean is dat waar/true is.

andere voorbeeld 'let canVote = false'  nu is de waarde van de boolean onwaar/false.

Het is belangerijk dat Booleans zonder double quotes geschreven wordt anders werkt het true/false conditie niet en wordt het gezien als een string 

* Booleans kunnen ja/nee antwoorden zijn naar vragen
* Er zijn alleen 2 Boolean waardes true of false.
* Booleans moeten niet in double quotes '""' dat doe je alleen voor strings anders werkt de boolean niet

## Comparisons(Vergelijkingen)

groter dan 

```js

10 > 5 // true(omdat 10 groter is dan 5)
5 > 8 // false(want 5 is kleiner dan 8)
10 > 10 //false want 10 is gelijk aan 10)

```

```js

let a = 20
let b = 10
let result = a > b
console.log(result) // true want a(20) is groter dan b(10) 

```

## Equality comparison

In het code voorbeeld willen wij een vergelijking doen alleen is '=' geen vergelijking maar een opdracht/assignment.

```js

let age = 10
age = 20  // is geen vergelijking. `=` dit is een opdracht die je mee geeft
console.log(age) //20 (is de nieuwe waarde van het variable age)

```

Om een vergelijking te kunnen doen moet er een andere operator gebruikt worden voor vergelijkingen de operator 3 is tekens `===`.

Voorbeeld code met nummers:

```js

15 === 20 // false want 15 is niet gelijk aan 20
20 === 20 // true want 20 is gelijk aan 20
5 === 5 // true want 5 is gelijk aan 5

```

voorbeeld code met variable:

```js

let number = 20

number === 20 // true want de number is 20, wat gelijk is aan 20
number == 10 // false want de number is 20, en is niet gelijk aan 10

```

Er wordt ook verteld waarom geen 2 is tekens gebruiken voor vergelijkingen omdat het veel nadelen heeft.
Er zijn 2 equality comparison met 2 is tekens `==` Maar het is niet aanbevolen en het beter is om ``===`.

het tegenovergestelde van `===` is !== hiermee kun je checken of 2 nummers niet het zelfde zijn.

```js

15 !== 10 //true want 15 en 10 zijn 2 verschillende nummers
5 !== 5 //false want 5 en 5 zijn de zelfde nummers

```

**recap**
de `=` operator is voor asignments/opdrachten
de `===` teken is bedoeld voor vergelijkingen
vergissingen tussen `=` en `===`is een veel voorkomende fout
`!==` is het tegenovergestelde van `===` en geeft true als 2 nummers niet het zelfde zijn 

## if conditions

if conditions geeft ons de mogelijkheid om een stuk code mee te geven met wat voorwaardes.

**Voorbeeld:**

Als ik om 9 uur 's ochtends wakker word, dan ga ik joggen.

Dus de voorwaarde is dat als je voor 9uur wakker wordt je gaat joggen.
als deze voorwaarde in effect gaat is het `true`, dan ga je joggen.
Maar als je later dan 9uur wakker wordt dan is de voorwaarde `false`.

code voorbeeld met if statements:

```js

let grade = 15
if(grade >=  10) {

console.log("Je bent geslaagd")
}

```

* Het trefwoord `if`, wordt gevolgd met een voorwaarde tussen in the parentheses `()`.
* het voorwaarde, is grade >= 10
* Curlybraces `{}` bevatten het stuk code dat voorwaardelijk moet worden uitgevoerd (dit wordt het lichaam van de if genoemd).

grade `>= 10` is net als een vraag. Het is een vraag die je stel aan de computer. in dit geval vraag ik: Is het grade/cijfer groter of gelijk aan 10?. en het antwoord is true or false wat ook een Boolean is.

Als het antwoord true is, runt het de stuk code dat gelijk is aan true. Zo niet wordt het genegeerd.

Als het antwoordt true is, wordt console.log("Je bent geslaagd ") gerunt in de log. 

Als het antwoord false is: 

```js

let grade = 15
if(grade >=  10) {

console.log("Je bent geslaagd")
}

```

Als het antwoord false is word de code tussen de curly braces niet gerund.

**Recap**

* The `if` keywoord geeft de mogelijkheid om code met condities te runnen gebaseerd op bepaalde voorwaardes
* De voorwaardes binnen de if zijn `true` of `false`
* Als het antwoord `true` is wordt de code tussen de braces gerunt
* als hef `false` is wordt de code tussen de braces genegeerd.

Normaal runt de code van boven naar beneden voorbeeld: 

```js

let year = 2020
let nextDecade = year + 10
console.log(NextDecade)

```

De code begin eerst met het eerste regel variable `year`. Dan, runt het de 2de lijn met het variable `nextDecade`. En dan als laatst, runt het `console.log(nextDecade)`.

met `if` condities wordt de code ook van boven naar beneden gerunt, alleen met de voorwaardes wordt er gekeken of de voorwaardes `true` zijn, dan wordt wat in de curly braces zit gerunt. Als het `false` is wordt het genergeerd 

`let age = 15` wordt gerunt

Dan, de voorwaarde `age >= 18` wordt geëvalueerd. het resultaat wordt `false`. Dus, alle code tussen in de curly braces dat is `{console.log("Je kunt stemmen")}`. 

console.log("Einde van het programa") wordt als het waare gerunt.

## Write your own conditions

Het is hier de bedoeling dat ik leer hoe ik zelf `if statments kan schrijven`

voorbeeld code met uitleg

```js

function canVote(age) {

if(age >= 18) {
return true
}

}


```

* Ik begin eerst met het trefwoord `if`
* vervolgens maak ik een open parentheses `(`
* Dan geef ik het voorwaardes als `age` grote is of gelijks is `>=` `18` dit gaat tussen in de parentheses
* vervolgens sluit ik het met een closes/geslote parentheses `)`
* Dan voor het resultaat maak ik de body waar de resultaat in komt te staan. dan open ik het met een curly brace `{`
* dan zeg ik `return true` 
* En sluit ik het met een closed/geslote curly brace `}`

Bij het schrijven van if statements zijn er best voorkomende errors voorbeeld hiervan is 

```js

//Foute code
if (age >= 18) {

```

moet afgeslote worden met  een closing/gesloten curly brace `}`. anders krijg je als error message: Unexpected end of input.

andere voorbeeld:

```js

if age >= 18 {

}

```

Dan krijg je Unexpected identifier om dat het `age >= 18` niet in parentheses zitten `(age >= 18)`

## Multiple if conditions 

Je kunt ook meerdere if statement schrijven in 1 functie schrijven als voorbeeld:

```js

function getVotingMessage(age) {
    if (age >= 18) {
    return "U kunt stemmen"
    } 

    if (age < 18) {
    return "U kunt niet stemmen"
    }
}

```

Hoe het gebruikt kan worden

```js

getVotingMessage(20) //stuurt "U kunt stemmen terug"
getVotingMessage(10) //stuurt "U kunt niet stemmen"

Hier zijn 2 branches gemaakt met if statement 1 waar als `age >= 18`en ander als het de tegenovergestelde is `age < 18`.

Je kunt meerdere if condities hebben in een functie

```
Visualisatie van hoe de if statement wordt uitgevoerd 

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/82f6e52e-48dc-4b95-9a2c-be484e0ff30e)

## project 3 If statements(Shopping list Message)

in dit project was er al html, css en js voorgeschreven. Alleen was het nu de bedoeling dat je if statements moest schrijven in function, maar dan in een branch. je moest if statetments schrijven aan de hand van het voorbeeld, dat er een bericht wordt getoond als de voorwaarden zijn voldaan.

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/f35527e7-50d6-4de7-a79f-fce55b4ebf45)

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/bdd6c1e1-aa47-461e-bbb8-54e39aac6d6c)


Voorgeschreven code:

**index.html**

```html

<nav class="navbar">
    <h1 class="nav-brand">Shopping basket</h1>
</nav>

<main class="container">
    <button id="sub-item" class="btn btn-accent"> - </button>
    <input type="number" id="items-count" value="0" readonly class="textbox" />
    <button id="add-item" class="btn btn-accent"> + </button>

    <p id="message"></p>
</main>

```

**index.css**

```css

:root {
  --white: #fff;
  --black: #000;

  /* Primary colors*/
  --primary-1: #D07A1C;
  --primary-2: #E79E4F;
  --primary-3: #E1B98E;
  --primary-4: #F8D9B7;
  --primary-5: #FCF0E3;

  /* Neutral colors */
  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  /* Accent-blue colors */
  --accent-1: #970e3d;
  --accent-2: #c43464;
  --accent-3: #de7699;
  --accent-4: #e6c3ce;
  --accent-5: #fff2f7;
}

body {
  background-color: var(--neutral-5);
  margin: 0;
}

h1 {
  font-size: 36px;
  font-weight: 600;
}

h2 {
  font-size: 28px;
  font-weight: 500;
}

h3 {
  font-size: 24px;
  font-weight: normal;
}

p {
  line-height: 30px;
  font-size: 18px;
}

a {
  color: var(--primary-2);
  font-weight: bold;
  text-decoration: none;
}
a:hover {
  text-decoration: underline;
}

.rounded {
  border-radius: 30px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

/* BUTTONS */
.btn {
  border-radius: 3px;
  display: inline-block;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  padding: 13px 40px;
  border: 0;
  transition: background-color 200ms, color 200ms;
}

.btn-default {
  color: var(--white);
  background-color: var(--primary-1);
}

.btn-default:hover,
.btn-outline:hover {
  color: var(--white);
  background-color: var(--primary-2);
  text-decoration: none;
}

.btn-default:active,
.btn-outline:active {
  color: var(--primary-1);
  background-color: var(--primary-4);
}

.btn-default[disabled],
.btn-outline[disabled] {
  color: var(--primary-4);
  background-color: var(--primary-5);
  cursor: default;
}

.btn-accent {
  color: var(--white);
  background-color: var(--accent-1);
}

.btn-accent:hover {
  color: var(--white);
  background-color: var(--accent-2);
  text-decoration: none;
}

.btn-accent:active {
  color: var(--accent-1);
  background-color: var(--accent-4);
}

.btn-accent[disabled] {
  color: var(--accent-4);
  background-color: var(--accent-5);
  cursor: default;
}

.btn-outline {
  color: var(--primary-1);
  background-color: var(--primary-4);
  border: var(--primary-1) 2px solid;
  box-shadow: 1px 1px 7px #c4c4c4;
  padding: 8px 25px;
  border-radius: 10px;
}

/* FORMS */
.form h2 {
  font-size: 24px;
  font-weight: 400;
}

.form h3 {
  font-size: 20px;
  font-weight: 300;
  margin-bottom: 15px;
}

.form-section {
  border-bottom: var(--neutral-4) solid 1px;
  margin-bottom: 20px;
}

.input-required {
  color: var(--primary-2);
  text-decoration: none;
  font-weight: bold;
  padding: 0 1px;
}

.label {
  display: block;
  font-weight: 500;
}

.input {
  font-size: 16px;
  margin-top: 1em;
  margin-bottom: 1.5em;
  padding: 0.75em 0.5em;
  min-width: 200px;
  border: none;
  border-left: 7px solid var(--neutral-4);
  transition: border-left-color 160ms;
  background-color: white;
}

::placeholder {
  color: var(--neutral-3);
}

.input:focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

/* NAVBAR */
.navbar {
  background-color: white;
  padding: 10px;
  box-shadow: 0px 3px 7px 1px rgba(0, 0, 0, 0.07),
    0px -3px 7px 1px rgba(0, 0, 0, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.nav-brand {
  font-weight: 450;
  text-decoration: none;
  padding-left: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  color: initial;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background-color: var(--primary-1);
  color: white;
  border: 1px solid white;
}

.table th {
  padding: 15px;
}
.table td {
  padding: 10px;
}

.table tbody {
  font-size: 18px;
  border: 1px solid white;
}
.table tbody tr:nth-child(2n) {
  background-color: white;
}

.table tbody tr:nth-child(2n + 1) {
  background-color: var(--neutral-5);
}

.textbox {
  border: 0;
  min-width: 80px;
  padding: 15px 15px;
  font-size: 16px;
  min-height: 50px;
  border-radius: 3px;
  transition: opacity 200ms ease-out;
  box-shadow: 1px 1px 1px rgba(0, 0, 0, 0.2);
  margin: 0 20px;
}

.btn {
  padding: 10px 20px;
  font-size: 20px;
}

```

**index.js**

```js

import {getMessage} from "./message.js";

let itemsCount = document.querySelector("#items-count");

function renderMessage() {
    let value = Number.parseInt(itemsCount.value, 10)
    let message = getMessage(value)
    document.querySelector("#message").textContent = message
}

document.querySelector("#add-item").addEventListener("click", function() {
    itemsCount.value = Number.parseInt(itemsCount.value, 10) + 1;
    renderMessage();
});

document.querySelector("#sub-item").addEventListener("click", function () {
    itemsCount.value = Number.parseInt(itemsCount.value, 10) - 1;
    renderMessage();
});

// the first time the page loads
renderMessage();


```

code die ik uit moest werken voor de berichten

**message.js**

```js

export function getMessage(value) {
    console.log(value)
    if (value <= -1) {
        return "Invalid number"
    }

    if (value === 0) {
        return "You don't have any items in your shopping list"
    }

    if (value === 1) {
        return "You have one item in your shopping list"
    }

     if (value > 1) {
        return "You have more than 1 item in your shopping list"
    }
}

```

![image](https://github.com/OniWithTheHoodie/js-fundamentals/assets/144009897/73da139e-e506-49e4-affc-0dd1b6fc086d)

## Function body


## replace.method() 

Van de methods die ik heb geleerd heb ik mijn eerste method kunnen toepassen ik heb de de replace method gebruikt door de JSON tekst in de curly braces voor financial reviews in een variable te plaatsen. Vervolgens heb ik alle JSON data vervangen door input velden.

````js

<%- include('./partials/head') %>

<body>
        <%- include('./partials/nav') %>

        <main class="main">
            
            <nav class="breadcrumb">
                <ul class="breadcrumb__list">
                    <li class="breadcrumb__item"><a href="/" class="breadcrumb__link">Home</a></li>
                    <li class="breadcrumb__item"><a href="/audit" class="breadcrumb__link">Audit</a></li>
                    <li class="breadcrumb__item"><a href="/financialReview" class="breadcrumb__link">Financial Review</a></li>
                </ul>
            </nav>
        
            <form class="form" action="/financialReview" method="POST">
                <h1 class="form__header">Create financial review prompt</h1>
                <% allPrompts.forEach(prompt => { %>      
                    <p tabindex="0" class="form__paragraph">
                        <%- prompt.text.replace("{{ Financial Statement File }}", '<input class="form__input" type="text" name="financial_statement_file" placeholder="Financial Statement File">')
                                    .replace("{{ Review Date }}", '<input class="form__input" type="date" name="review_date" placeholder="Review Date">')
                                    .replace("{{ Lead Auditor }}", '<input class="form__input" type="text" name="lead_auditor" placeholder="Lead Auditor">') %>
                    </p>
                    
                    <!-- Hier zitten 2 hidden input velden deze input gebruik ik om de data op te slaan en versturen dit is niet zichtbaar voor de gebruiker in de browser -->
                    <!-- als de button gesubmit wordt dan wordt de zichtbare data van de zichtbare input + onzichtbare data van hidden input verzonden naar de server -->
                    <!-- prompt.name komt vanuit de JSON die is gefilterd op id:1 de name: finalcialreview -->
                    <!-- prompt.text komt vanuit de JSON die is gefilterd op id:1 de text: Json text met de curly brackets -->
                    <input type="hidden" name="original_text" value="<%- prompt.text %>">
                    <input type="hidden" value="<%= prompt.name %>">
                    <div class="form__container--buttons">
                        <input class="form__button" type="submit" value="Start conversation using this prompt">
                        <input class="form__cancel" type="reset" value="cancel" />
                    </div>
                <% }) %>
            </form>
        
            <!-- Hier word de prompt bericht die in de lege array zit weergeven in een list -->
            <ul aria-label="This is received prompt" class="prompt">  
                <h2 class="prompt__send"> Send prompt</h2> 
                <li aria-label="received prompt message" class="prompt__message"> <%= promptMessages %></li>
            </ul> 
        </main> 
        
        <%- include('./partials/foot') %>
    </div>
</body>
</html>

``