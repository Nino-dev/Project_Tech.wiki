# Front-end: Scope

Binnen JavaScript zijn er 2 soorten scope:

* Local scope
* Global scope

Daarnaast creeërt iedere functie een nieuwe scope (een blokje waarin bijv. variables accessible zijn).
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

## Global Scope








