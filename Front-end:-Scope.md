# Front-end: Scope

Binnen JavaScript zijn er 2 soorten scope:

* Local scope
* Global scope

Daarnaast creërt iedere functie een nieuwe scope (een blokje waarin bijv. variables accessible zijn).
Scope bepaalt de toegankelijkheid (zichtbaarheid) van deze variables. 

## Local Scope 
Variables die gedefinieerd zijn binnen een functie zijn niet toegankelijk (zichtbaar) van buiten de functie. Dit wordt ook wel local scope genoemd omdat ze alleen binnen deze functie toegankelijk zijn. 

**Voorbeeld in JS:**

```
// code here can NOT use carName

function myFunction() {
  var carName = "Volvo";

  // code here CAN use carName

}
```

Omdat lokale variables alleen binnen hun eigen functies worden herkend, kunnen variabelen met dezelfde naam in verschillende functies worden gebruikt.

In JavaScript zijn objecten en functies ook variables.

Scope bepaalt de toegankelijkheid van variables, objecten en functies vanuit verschillende delen van de code.

## Global Scope

Een variable die buiten een functie wordt gedeclareerd wordt een global.

Een global variable heeft een globaal bereik: alle scripts en functies op een webpagina hebben er toegang toe. 

**Voorbeeld in JS:**

```
var carName = "Volvo";

// code here can use carName

function myFunction() {

  // code here can also use carName

}
```

Wanneer je een value assigned aan een variable binnen een functie die niet is gedeclareerd, wordt het automatisch een global variable.

**Voorbeeld in JS:**

```
myFunction();

// code here can use carName

function myFunction() {
  carName = "Volvo";
}
```

## Lexical Scope

Lexical Scope betekent dat in een geneste groep van functies, de binnenste functies toegang hebben tot de variables van de parent functies. 

**Voorbeeld in JS:**

```
function grandfather() {
    var name = 'Hammad';
    // likes is not accessible here
    function parent() {
        // name is accessible here
        // likes is not accessible here
        function child() {
            // Innermost level of the scope chain
            // name is also accessible here
            var likes = 'Coding';
        }
    }
}
```

## var, const en let

Code blocks zoals bijvoorbeeld een if statement creëren een block scope. Variables zoals const en let zijn toegankelijk binnen deze block scope. Bij var is dit niet het geval: zowel binnen als buiten het blok toegankelijk. 

Een code block realiseert geen scope voor var variables, een function body doet dit wel.

## Bronnen

Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. [https://scotch.io/tutorials/understanding-scope-in-javascript#toc-lexical-scope](https://scotch.io/tutorials/understanding-scope-in-javascript#toc-lexical-scope)

W3Schools. (z.d.). JavaScript Scope. Geraadpleegd op 4 maart 2021, van [https://www.w3schools.com/js/js_scope.asp](https://www.w3schools.com/js/js_scope.asp)

Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. [https://dmitripavlutin.com/javascript-scope/#21-var-is-not-block-scoped](https://dmitripavlutin.com/javascript-scope/#21-var-is-not-block-scoped)

