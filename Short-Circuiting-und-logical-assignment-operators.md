# Short Circuiting

Der || operator sucht den ersten nicht-falsy Wert
```js
console.log(0 || 'erik');       // 'erik'
console.log('hansi' || 'erik'); // 'hansi'
```
Der && operator steigt beim ersten falsy Wert aus
```js
console.log(false && 'erik');  // false
```
er kann anstelle einer if Anweisung verwendet werden
```js
const ja = true;
const yes = false;

if(ja === true) {
  console.log('yes');
}

ja && console.log('ja');

yes || console.log('yes'); // yes ja yes
```
Sollte so nicht unbedingt verwendet werden, da es den Code unverständlicher macht.

## Assignment operators

Verkürzte Schreibweise für OR Zuweisung  an Variablen, deren Wert falsy ist. 
> Achtung: 0 ist falsy!
```js
const visitor1 = {
  name: 'erik',
  stay: 15
};
const visitor2 = {
  name: 'hansi',
  eats: 'wurst'
};

visitor1.stay = visitor1.stay || 20;     .
visitor2.stay = visitor2.stay || 20;     .
                                    // erzielen das gleiche Ergebnis
visitor1.stay ||= 20;                    .
visitor2.stay ||= 20;                    .
```
Hier hilft der nullish assignment operator ??
Behandelt 0 als Wert, nur null und unassigned sind falsy!
```js
const visitor1 = {
  name: 'erik',
  stay: 0
};

visitor1.stay ??= 10;         // hier wird der ursprüngliche Wert 0 beibehalten
```
mit dem AND assignment operator können bestehende Werte geändert werden
```js
visitor1.name &&= 'hansi';    // ändert 'erik' zu 'hansi'
```
Wenn visitor.name nicht gesetzt ist passiert nichts, da && beim ersten falsy Wert abbricht! 

console.log(visitor1);
console.log(visitor2);
