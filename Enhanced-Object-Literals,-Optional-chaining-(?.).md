## Enhanced Object Literals

Einbinden von vorher definierten Objekten in ein anderes Objekt 
und vereinfachte Schreibweise von Funktionen in ES6:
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
```
# Optional Chaining

> Tief verschachtelte Objekt mit unbekanntem Inhalt können  
> mit optional chaining auf Vorhandensein von Eigenschaften  
> überprüft bzw. Fehlermeldungen vermieden werden. Umständliche  
> if Abfragen werden so vermieden.  

```js
if (myCafe.openingHours && myCafe.openingHours.mi) {
  console.log(myCafe.openingHours.mi.von)
}

// mit optional chaining: anstelle eines Fehlers wird undefined ausgegeben

console.log(myCafe.openingHours.mi?.von);

console.log(myCafe.openingHours?.mi?.von); // mehrere möglich
```
nur wenn die dem Fragezeichen voranstehende Eigenschaft vorhanden ist,   
wird auf die folgende zugegriffen. Sonst wird sofort undefined zurückgegeben. 