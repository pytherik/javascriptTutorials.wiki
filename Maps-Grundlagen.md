# Maps Grundlagen
Maps keys können von jedem Datentyp sein, also auch Ojekte

```js
const myCafe = new Map();
myCafe.set('name', 'Eriks Schnarchcafé');    // set erzeugt key=>value Paare  
myCafe.set(1, 'Berlin, Germany');
console.log(myCafe.set(2, 'Paris, France')); // gibt die gesamte Map aus  
```
Es können mehrere key => value Paare aneinander gekettet werden:
```js
myCafe
  .set('categories', ['Kaffee', 'Bier', 'schnarch', 'ächz', 'stöhn']
  .set('open', 6)
  .set('close', 24)
  .set(true, 'Wir ächzen noch')
  .set(false, 'Wir schnarchen schon');

/* Ausgabe
Map(8) {'name' => 'Eriks Schnarchcafé', 
        1 => 'Berlin, Germany', 
        2 => 'Paris, France', 
        'categories' => Array(5), 
        'open' => 6, …}
[[Entries]]
0: {"name" => "Eriks Schnarchcafé"}
1: {1 => "Berlin, Germany"}
2: {2 => "Paris, France"}
3: {"categories" => Array(5)}
4: {"open" => 6}
5: {"close" => 24}
6: {true => "Wir ächzen noch"}
7: {false => "Wir schnarchen schon"}
size: 8
*/

console.log(myCafe.get(true));  // Wir ächzen noch  

const time = 21;

console.log(myCafe.get(time >= myCafe.get('open') && time <= myCafe.get('close'))   
```


