# for of loop

### Index Wert in der Schleife mit ausgeben
```js
const menu = ['Salat', 'Wurst', 'Fleisch', 
              'Käse', 'Wasser', 'Bier', 'Wein'];

for(const item of menu.entries()) {
  console.log(item);
}

// .entries() erzeugt für jedes Item ein neues Array incl. Index:
[0, 'Salat']
[1, 'Wurst']
[2, 'Fleisch']
[3, 'Käse']
[4, 'Wasser']
[5, 'Bier']
[6, 'Wein']
```

### Destructuring .entries() in der for of Schleife
```js
for(const [idx, item] of menu.entries()) {
  console.log(`${idx + 1}: ${item}`);
}

1: Salat
2: Wurst
3: Fleisch
4: Käse
5: Wasser
6: Bier
7: Wein
```
# Indirektes Iterieren über Objekte

Um über Objekte iterieren zu können muss man einzeln auf die Keys und Values
zugreifen. 

### Key, Values, entries()
```js
const openingHours = 
{
  mo: {
  von: 10,
  bis: 20
  },
  di: {
  von: 12,
  bis: 19
   },
  sa: {
  von: 10,
  bis: 24
  },
  so: {
  von: 0,
  bis: 12
   }

}

const myCafe = 
{
  name: 'Erik\'s Café',
  location: 'JWD',
  openingHours,                 // vor ES6 firstObj: firstObj
  getMoBisFr(day) {                // getMoBisFr: function(){...}
    return this.openingHours[day];
  }
};

const properties = Object.keys(openingHours);
console.log(properties);  // Ausgabe:  ['mo', 'di', 'sa', 'so']

const values = Object.values(openingHours);

console.log(values); // Ausgabe: 0: {von: 10, bis: 20}
                     //          1: {von: 12, bis: 19}
                     //          2: {von: 10, bis: 24}
                     //          3: {von: 0, bis: 12}

let openTxt = `Wir haben ${properties.length} Tage die Woche geöffnet: `;
for (const day of properties) {
    openStr += `${day}, `;
}

console.log(openTxt); // Ausgabe: 'Wir haben 4 Tage die Woche geöffnet: mo, di, sa, so, '

for (const val of values) {
    console.log(val.von);
}  // Ausgabe: 10
   //          12
   //          10
   //          0

```
Gleichzeitig Keys und Values in einer Variablen speichern:
```js
const entries = Object.entries(myCafe.openingHours);

console.log(entries);
/* Ausgabe:
(4) [Array(2), Array(2), Array(2), Array(2)]
0: Array(2)
0: "mo"
1: {von: 10, bis: 20}
length: 2
[[Prototype]]: Array(0)
1: Array(2)
0: "di"
1: {von: 12, bis: 19}
length: 2
[[Prototype]]: Array(0)
.
.
usw. */

for(const [key, {von, bis}] of entries) {
  console.log(`Am ${key} geöffnet von ${von} bis ${bis}`);
}
/* Ausgabe
Am mo geöffnet von 10 bis 20
looping objects:36 Am di geöffnet von 12 bis 19
looping objects:36 Am sa ...
*/ 
```
