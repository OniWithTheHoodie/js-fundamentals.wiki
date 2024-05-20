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