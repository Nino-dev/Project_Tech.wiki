# Front-end: Context

Context binnen JavaScript is gerelateerd aan objecten. Het verwijst bijvoorbeeld naar het object binnen een functie die wordt uitgevoerd. Je kunt de context veranderen middels function methods.

## this

Binnen JavaScript wordt "this" gebruikt als een shortcut/verwijzing naar een object. 

**Voorbeeld in JS:**

```
var person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

Het window object is bijvoorbeeld een global object binnen de browser. Zodra je simpelweg een console log doet met daarin this is het resultaat wat je terug krijgt dan ook het window object. 

In Node.js is het global object bijv. **global** of the **module.exports**.

* In a method, this refers to the owner object: this refereert hier onder naar het object person. 
```
var person = {
  firstName: "John",
  lastName : "Doe",
  id     : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

* Alone, this refers to the global object: oftewel naar het window object.
```
var x = this;
```

* In a function, this refers to the global object: dit is zo by default binnen een functie in JS.
```
function myFunction() {
  return this;
}
```

* In a function, in strict mode, this is undefined. JavaScript strict mode does not allow default binding.
```
"use strict";
function myFunction() {
  return this;
}
```

* In an event, this refers to the HTML element that received the event.
```
<button onclick="this.style.display='none'">
  Click to Remove Me!
</button>
```

* Methods like call(), and apply() can refer this to any object.

## Verschil scope/context

Scope verwijst naar de zichtbaarheid/toegankelijkheid van variables en context verwijst naar de waarde van this binnen de scope.

## Nieuwe instantie

Wanneer een functie wordt aangeroepen met het keyword **new** is het een constructor functie die een nieuwe instantie returned. 
In dit geval refereert de waarde van this naar de nieuwe instantie. 

## Bronnen

W3Schools. (z.d.-b). JavaScript this. Geraadpleegd op 4 maart 2021, van [https://www.w3schools.com/js/js_this.asp](https://www.w3schools.com/js/js_this.asp)

Ahmed, H. (2019b, juli 8). Understanding Scope in JavaScript. Scotch. [https://scotch.io/tutorials/understanding-scope-in-javascript#toc-context](https://scotch.io/tutorials/understanding-scope-in-javascript#toc-context)

Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. [https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e](https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e)
 