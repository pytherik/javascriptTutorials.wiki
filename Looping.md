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
