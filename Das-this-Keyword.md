# this keyword/variable

> Spezielle Variable, die für jeden Execution Context (jede Funktion)  
> erstellt wird. Nimmt oder zeigt auf den Wert des 'Besitzers' der Funktion,  
> in der es benutzt wird. Der Wert hängt auch davon ab, wie die Funktion  
> aufgerufen wurde, ist NICHT static.

- in Methoden
  this = das Objekt, welches die Methode aufruft
- einfacher Funktionsaufruf
  - this = undefined
- in Arrow Functions
  - this = this der Eltern-Funktion (lexical this)
  - deswegen sollte man Methoden nicht als arrow functions anlegen
- Event Listener 
  - this = DOM Element zu dem der Handler gehört

**this** zeigt niemals auf die Funktion in der es gebraucht wird und auch   niemals auf das variable environment der Funktion!
