## Array destructuring

> Komplexe Datenstrukturen wie Objekte in kleineren Strukturen  
> wie einfachen Variablen nutzbar machen

herkömmliche Methode:
```js
const arr = [2, 3, 4];
const a = arr[0];
const b = arr[1];
const c = arr[2];
```
gleiches Resultat mit destructuring:
```js
const [a, b, c] = arr;
```

## Destructuring von Arrays aus Objekten

```js
const restaurant = {
  name: 'Zur Henkersmahlzeit',
  location: 'Schmutzgasse 13, Stragele, Baden-Würggemberg',
  categories: ['Deutsch', 'Hausmannskost', 'Fleisch', 'Eigener Stall'],
  lastMeal: ['Blutwurst', 'Pellkartoffeln', 'Wurstsalat', 'Altbier'],
  dessert: ['schlimme Augenwurst', 'kalter Hund', 'falscher Hase'],
  order: function(lastMealIdx, dessertIdx) {
    return [this.lastMeal[lastMealIdx], this.dessert[dessertIdx]];
};

const [first, second] = restaurant.categories;     // holt Deutsch und Hausmannskost
const [, , third, fourth] = restaurant.categories; // holt Fleisch und eigener Stall
const [meal, dessrt] = restaurant.order(2, 0);     // holt Wurstsalat und schlimme Augenwurst
```
Verschachteltes, nested destructuring

```js
const nested = [2, 4, [5, 6]];
const [i, , j] = nested;       // ergibt 2 und [5, 6]

const [i, , [j, k]] = nested   // ergibt 2 5 6
```
Default Values
```js
const [i=1, j=1, k=1] = [8]    // ergibt 8 1 1
```
## Object destructuring

```js
const restaurant = {
  name: 'Zur Henkersmahlzeit',
  location: 'Schmutzgasse 13, Stragele, Baden-Würggemberg',
  categories: ['Deutsch', 'Hausmannskost', 'Fleisch', 'Eigener Stall'],
  lastMeal: ['Blutwurst', 'Pellkartoffeln', 'Wurstsalat', 'Altbier'],
  dessert: ['schlimme Augenwurst', 'kalter Hund', 'falscher Hase'],
  openingHours: {
    do: {
      von: 12,
      bis: 22
      },
    fr: {
      von: 12,
      bis: 24
      },
    sa: {
      von: 0,
      bis: 24
      }
    },
  order: function(lastMealIdx, dessertIdx) {
  return [this.lastMeal[lastMealIdx], this.dessert[dessertIdx]];
};

const { name, openingHours, categories } = restaurant;
console.log(name, openingHours, categories); 

Zur Henkersmahlzeit {do: {…}, fr: {…}, sa: {…}} (4) 
['Deutsch', 'Hausmannskost', 'Fleisch', 'Eigener Stall']
```
Ursprüngliche Variablennamen umbenennen
```js
const { name: restaurantName, openingHours: hours, categories: tags } = restaurant;
```
Default Values setzten um Fehler beim Versuch nicht existierende Keys abzufragen  
zu unterdrücken. 'menu' existiert nicht, 'lastMeal' existiert!
Umgang mit APIs, deren Inhalt nicht immer klar ist.
```js
const { menu = [], lastMeal: meal = [] } = restaurant;
// ergibt in der Ausgabe [] für menu und tatsächliche Werte von lastMeal für meal
```
Um bereits initialisierten Variablen neue Werte zuzuweisen, ist das Destructuring  
in Klammern zu setzen
```js
let a = 123;
let b = 345;
const obj = { a: 23, b: 42 };
({ a, b }) = obj;
```
## Nested Objects

```js
const { fr } = openingHours; // {von: 12, bis: 24} (funktioniert wirklich!)

