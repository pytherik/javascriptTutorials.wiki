# Sets und Set Methods

> Sets beinhalten nur Unikate, diese können aber von unterschiedlichen    
> Datentypen sein.

```js
const arr = ['Erik', 
             'Hansi', 
             'Erik', 
             'Bibo',
             3, 
             'Tiffy', 
             'Hansi',
             3];

console.log(arr.length);           // 7        array.length

const arrSet = new Set(arr);
console.log(arrSet.size);          // 5          set.size

console.log(arrSet.has(3)); // true       set.has
console.log(arr.includes('Grobi')); // false    array.includes 

arrSet.add('Grobi');               //            set.add
arr.push('Grobi');                 //          array.push

arrSet.delete('Grobi');            //            set.delete
                                   //        array kommt später...

console.log(arr[0]);               // Erik
console.log(arrSet[0]);            // undefined

for (const item of arrSet) {       // Sets sind iterable
  console.log(item);
}
arrSet.clear();
```
Da der Spread operator auf alle Iterables anwendbar ist, kann man  
mit ihm ein Set in ein Array konvertieren.  
```js
const arrUniq = [...new Set(arr)];
```
Anzahl unterschiedlicher Buchstaben in einem String herausfinden:
```js
console.log('erik hansi'.length);        // 10
console.log(new Set('erik hansi').size); //  9  (i ist doppelt!)
```

