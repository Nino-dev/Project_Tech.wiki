# Front-end: Hoisting

## Default behaviour

Hoisting is JavaScript's standaard gedrag om alle declarations naar de bovenkant van de huidige scope te verplaatsen (bovenkant van huidige script of functie). 

Dit houdt dus in dat een variable gebruikt kan worden voordat hij gedeclareerd is. Hier onder een voorbeeld die laat zien hoe dit in zijn werking gaat. Beide voorbeelden hebben dezelfde uitkomst, namelijk **5**. Dit komt dus omdat er door hoisting de variable naar de bovenkant van de scope wordt verplaatst en dus gebruikt kan worden voordat hij in de code gedeclareerd is. 

**Voorbeeld 1:**

```
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```
**Voorbeeld 2:**

```
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

## let en const

Bij let en const werkt hoisting iets anders. Let en const worden ook verplaatst naar de bovenkant van de code, alleen NIET geïnitialiseerd. Dit betekend dat de code wel bewust is van de variables, maar ze kunnen niet gebruikt worden voordat ze gedeclareerd zijn. 

Het gebruiken van een **let** variable voordat deze gedeclareerd is zal resulteren in een **ReferenceError**.

**Voorbeeld in JS:**

```
carName = "Volvo";
let carName;

// result is a ReferenceError
```

Bij het gebruiken van een **const** variable voordat deze gedeclareerd is uit zich in een syntax error waardoor de code niet zou runnen. 

**Voorbeeld in JS:**

```
carName = "Volvo";
const carName;

// this code won't run
```

## JavaScript initialisaties worden niet gehoist

JavaScript hoist alleen declarations, geen initialisaties. Het verschil tussen de twee is dat een bij een declaratie de variable specifiek wordt aangeroepen: ```var x;```. Bij een initialisatie wordt er een waarde toegekend aan de variable: ```var x = 5;```.

## Bugs voorkomen

Om bugs m.b.t. hoisting te voorkomen is het een best practice om alle variables altijd aan de bovenkant van een scope te declareren. Dit is ook hoe JavaScript de code interpreteert. 

## Bronnen

W3Schools. (z.d.-a). JavaScript Hoisting. Geraadpleegd op 5 maart 2021, van [https://www.w3schools.com/js/js_hoisting.asp](https://www.w3schools.com/js/js_hoisting.asp)

Wakio, M. (2021, 25 februari). Understanding Hoisting in JavaScript. DigitalOcean. [https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local.](https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local.)

 




