## Enhanced Object Literals

Einbinden von vorher definierten Objekten in ein anderes Objekt 
und vereinfachte Schreibweise von Funktionen in ES6:
```js
const openingHours = 
{
  moBisFr: {
  von: 10,
  bis: 20
  },
  saUndSo: {
  von: 12,
  bis: 19
   }
}

const myCafe = 
{
  name: 'Erik\'s Café',
  location: 'JWD',
  openingHours,                 // vor ES6 firstObj: firstObj
  getMoBisFr() {                // getMoBisFr: function(){...}
    return this.openingHours.moBisFr
  }
};
```
