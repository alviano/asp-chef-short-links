# Read the Spreadsheet

Copy the following text in the **Input** panel, and click its **Encode** button:
```
Who,Paid,What
Ada,140,Cabin
Dario,90,Cabin
Bruno,50,Fuel
Chiara,20,Bread and cheese
Dario,35,Dinner
Elena,55,Museum
Fabio,60,Boat tour
Ada,30,Ice cream
```

Add a **Parse CSV** ingredient, open its **Options**, and set **Separator** to `COMMA`.

Every cell of the spreadsheet is now a fact, with its row, its column and its value:
```asp
__cell__(1,1,"Who").
__cell__(2,1,"Ada").
__cell__(2,2,140).
```
