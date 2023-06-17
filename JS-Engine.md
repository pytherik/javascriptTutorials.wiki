# Javascript Engine

Die JS Engine ist ein Programm, das den JavaScript Code ausführt.
**V8** zum beispiel tut dies für Chrome oder node.
![jsengine w=200](https://github.com/pytherik/javascriptTutorials/assets/62411607/a377a0c2-3a3d-4d42-8788-e3805afcce9a)
## Compilation und Interpretation

### Compilation
- der gesamte Code wird auf einmal in Maschinensprache konvertiert
- wird in einer binary Datei gespeichert und kann ausgeführt werden  
### Interpretation
- der Code wird in der Laufzeit Zeile für Zeile ausgeführt
- viel langsamer als compilierter Code
- moderne JS Engines compilieren just in time (JIT)
- dabei wird er jedesmal neu in Maschinensprache konvertiert
- es entsteht aber keine binary Datei

### JIT (just in time compilation)
- Parsing: der Code wird gelesen 
- der Abstract Syntax Tree wird erzeugt (AST)
  - jede Zeile wird in Sprachrelevante Stücke zerteilt wie
    - const
    - function keywords
  - und im AST in strukturierter Art gespeichert
  - hier wird auf Syntax Errors geprüft
  - dann wird der Machine Code generiert
- der Code kann jetzt ausgeführt werden
- währen die Ausführung läuft, wird der Code optimiert
  - dies kann mehrfach wiederholt werden
  - der ursprüngliche Code wird dabei verworfen  
> unterschiedliche Engines arbeiten auf ähnliche Weise wie hier V8  

![JITCompilation](https://github.com/pytherik/javascriptTutorials/assets/62411607/f4b649f1-f9cc-4605-85c7-d48ba4bd1705)

## JavaScript Runtime
- Runtime im Browser enthält alle nötigen Komponenten
  - JS Engine
  - WEB APIs (verfügbare Funktionen im Window-Objekt die die  
    Engine benutzen kann)
    - DOM
    - FetchAPI
    - Timers ...
  - Callback Queue (Datenstruktur, enthält alle ausführungsbereiten Callback-Functions)
    - Event handler Funktionen von den Event Listenern
  - Event-Loop
    - ist der Call-Stack leer werden dort die Callback-Functions hineingegeben und ausgeführt  
> Die JS Runtime für nodejs unterscheidet sich darin, dass WEB APIs nur für die  
> JS Runtime im Browser zur verfügung stehen.  

![JSRuntimeInBrowser](https://github.com/pytherik/javascriptTutorials/assets/62411607/075700d7-722d-4cac-9ce1-fc818b33b6c5)
