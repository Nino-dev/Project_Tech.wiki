# Front-end: Closures

JavaScript variables kunnen tot het local of global scope behoren. Global variables kunnen local (private) gemaakt worden met closures.
Een closure is een functie in JavaScript waarbij een binnenste functie toegang heeft tot de variables van de buitenste (parent) functie.

Een closure heeft 3 scope chains:
* toegang tot zijn eigen scope - variables gedefinieerd tussen de curly braces
* toegang tot de variables van de buitenste functie (lexical scope)
* toegang tot de global variables 

## Lexical scope & closures

De lexical scope zorgt voor toegankelijkheid tot de variables van de outer scope van de parent functie.

**Voorbeeld in JS:**

```
function outerFunc() {
  let outerVar = 'I am outside!';

  function innerFunc() {
    console.log(outerVar); // => logs "I am outside!"
  }

  innerFunc();
}

outerFunc();
```

Binnen de innerFunc() scope, wordt de variable outerVar benaderd vanuit de lexical scope. 

Het aanroepen van innerFunc() gebeurt binnen zijn lexical scope (de scope van outerFunc()).

In onderstaand voorbeeld wordt innerFunc() aangeroepen buiten zijn lexicale scope (buiten outerFunc()). 

**Voorbeeld in JS:**

```
function outerFunc() {
  let outerVar = 'I am outside!';

  function innerFunc() {
    console.log(outerVar); // => logs "I am outside!"
  }

  return innerFunc;
}

const myInnerFunc = outerFunc();
myInnerFunc();
```

innerFunc() wordt nu uitgevoerd buiten zijn lexical scope. Dit is wat belangrijk is:
innerFunc() heeft nog steeds toegang tot outerVar vanuit zijn lexical scope, ondanks dat hij executed is buiten zijn lexical scope.

In andere woorden closes innerFunc() closes over (oftewel onthoudt) de variable outerVar vanuit zijn lexical scope.

## Conclusie 

Een closure is een functie die toegang heeft tot zijn lexical scope, zelfs als hij buiten zijn lexical scope wordt uitgevoerd.

Eenvoudiger gezegd, de closure is een functie die de variables onthoudt van de plaats waar hij gedefinieerd is, ongeacht waar hij later wordt uitgevoerd.

Een vuistregel om een closure te identificeren: als je in een functie een vreemde variable ziet (niet gedefinieerd in de functie), dan is die functie hoogstwaarschijnlijk een closure omdat de vreemde variabele wordt vastgelegd.

## Bronnen

Pavlutin, D. (2020b, augustus 20). A Simple Explanation of JavaScript Closures. Dmitri Pavlutin Blog. [https://dmitripavlutin.com/simple-explanation-of-javascript-closures/](https://dmitripavlutin.com/simple-explanation-of-javascript-closures/)

W3Schools. (z.d.-a). JavaScript Function Closures. Geraadpleegd op 5 maart 2021, van [https://www.w3schools.com/js/js_function_closures.asp](https://www.w3schools.com/js/js_function_closures.asp)
