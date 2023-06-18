# for of loop

### Index Wert in der Schleife mit ausgeben
```js
const menu = ['Salat', 'Wurst', 'Fleisch', 
              'Käse', 'Wasser', 'Bier', 'Wein'];

for(const item of menu.entries()) {
  console.log(item);
}
// erzeugt Ausgabe:
[0, 'Salat']
[1, 'Wurst']
[2, 'Fleisch']
[3, 'Käse']
[4, 'Wasser']
[5, 'Bier']
[6, 'Wein']
```