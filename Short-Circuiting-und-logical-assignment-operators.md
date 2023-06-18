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

