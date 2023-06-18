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
