## Der spread operator

Inhalt eines Arrays auslesen.
```js
const arr = [5, 6, 7];
const newArr = [1, 2, 4, ...arr]; // wird zu [1, 2, 4, 5, 6, 7]

console.log(newArr);              // Ausgabe als Array [1, 2, 4, 5, 6, 7]
console.log(...newArr);           // einzelne Werte     1, 2, 4, 5, 6, 7
```
Vorhandene Arrays erweitern
```js
const arr = ['Erik', 'Hansi', 'Bibo'];
const arrPlus = [...arr, 'Grobi', 'Tiffy']; // wird ['Erik', 'Hansi', 'Bibo', 'Grobi', 'Tiffy']

const arr2 = ['Mulder', 'Scully'];
const arrPlus2 = [...arr, ...arr2];        // wird ['Erik', 'Hansi', 'Bibo', 'Mulder', 'Scully']
``` 
Der spread operator ist auf alle iterables (arrays, strings, sets, maps) anwendbar.  
Nicht auf Objekte!
```js
const e = 'erik';
const eletters = [...e];                   // wird ['e', 'r', 'i', 'k']
```

### Verwendung in Funktionen

```js
function add(...args) {
  let res = 0;
  args.forEach(arg => {
    res += arg;
  })
  return res;
}
const values = [1, 2, 3, 4];
const result = add(...values); // kommt 10 raus!
```
### Verwendung mit Objekten
```js
const restaurant = {
  name: 'Zur Henkersmahlzeit',
  location: 'Schmutzgasse 13, Stragele, Baden-Würggemberg',
  categories: ['Deutsch', 'Hausmannskost', 'Fleisch', 'Eigener Stall'],
  lastMeal: ['Blutwurst', 'Pellkartoffeln', 'Wurstsalat', 'Altbier'],
  dessert: ['schlimme Augenwurst', 'kalter Hund', 'falscher Hase'],
  order: function(lastMealIdx, dessertIdx) {
    return [this.lastMeal[lastMealIdx], this.dessert[dessertIdx]];
  }
}

const newRestaurant = { foundedIn: 1970, ...restaurant, founder: 'Erik' };
console.log(newRestaurant);

foundedIn: 1970, name: 'Zur Henkersmahlzeit', location: 'Schmutzgasse 13, Stragele, Baden-Würggemberg', categories: Array(4), lastMeal: Array(4), …}
```
diese Kopie ist ein neues Objekt!
```js
newRestaurant.name = 'Zum Hackebeil';
console.log(restaurant.name, newRestaurant.name);

Zur Henkersmahlzeit Zum Hackebeil
```


