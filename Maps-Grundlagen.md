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
  .set('categories', ['Kaffee', 'Bier', 'schnarch', 'ächz', 'stöhn'])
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

// resultiert in true oder false und holt so die values von key true oder false
console.log(myCafe.get(time >= myCafe.get('open') && time <= myCafe.get('close')));   
```
Wie bei Sets gibt es auch die Methoden .has und .delete:
```js
console.log(myCafe.has('categories')); // true
myCafe.delete(2);                     // Eintrag 2 mit Paris wurde gelöscht

myCafe.size;                          // 7, alle key => value Paare

myCafe.clear()                        // löscht alle Einträge
```
Um Arrays als Keys zu benutzen müssen sie vorher definiert sein. Dann kann der  
Variablenname als Key eingesetzt werden:
```js
const arrKey = [1, 2];
myCafe.set(arrKey, 'Test');

console.log(myCafe.get(arrKey)); // Test

// selbst wenn arrKey später verändert wird, funktioniert der Key noch!
arrKey.push(3);
console.log(myCafe.get(arrKey)); // Test
```
Die Nutzung von Objekten als Keys findet Anwendung, wenn man DOM Elemente dafür  
benutzen will:
```js
myCafe.set(document.querySelector('h1'), 'Big Heading'); // { h1 => "Heading" }
                                                         //   key: h1
                                                         //   value: "Heading" ...
```
## Maps: Iteration und alternative zu .set

Mehrere key => value pairs können einfacher mit einem verschachtelten  
Array gesetzt werden:
```js
const question = new Map([
  ['Frage', 'Wer ist der größte im Universum?'],
  [1, 'Jupiter'],
  [2, 'Sirius 2'],
  [3, 'Hansi'],
  ['correct', 3],
  [true, 'okay'],
  [false, 'nich okay']
]);

/* wird zu 
0: {"Frage" => "Wer ist der größte im Universum?"}
1: {1 => "Jupiter"}
2: {2 => "Sirius 2"}
3: {3 => "Hansi"}
4: {"correct" => 3}
5: {true => "okay"}
6: {false => "nich okay"}
*/
```
Da die Ausgabe der Object.entries() Methode genau so ein Array mit key => value pair-arrays  
erzeugt, kann diese als Map konvertiert werden:
```js
const hoursMap = new Map(Object.entries(openingHours));
```
Map sind anders als Objekte direkt iterierbar:
```js
for (const[key, value] of question) {
    if (typeof key === 'number') {  // gibt nur die Antworten aus
    console.log(key, value)    
    } 
}
const answer = prompt('Deine Antwort: ');
if(Number(answer) === question.get('correct')) {
    alert(question.get(true));
} else {
    alert(question.get(false));
}
```
### Map in Array convertieren

```js
const questArr = [...question];
console.log(questArr);
```