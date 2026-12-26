# Back to the Spreadsheet

Your friends want a spreadsheet, not a picture.
**Generate CSV** is the opposite of **Parse CSV**, so we need facts `__cell__(Row,Column,Value)`.

Add a **Search Models** ingredient with the following content:
```asp
row(X,Y,I+1) :- pay(X,Y,_), I = #count{X',Y' : pay(X',Y',_), (X',Y') <= (X,Y)}.
__cell__(1,1,"From"). __cell__(1,2,"To"). __cell__(1,3,"Amount").
__cell__(I,1,X) :- row(X,Y,I).
__cell__(I,2,Y) :- row(X,Y,I).
__cell__(I,3,A) :- row(X,Y,I), pay(X,Y,A).

#show __cell__/3.
```

Add a **Generate CSV** ingredient, open its **Options**, and set **Separator** to `COMMA`.
The output is a single atom with the encoded text. To read it, click **Decode** in the **Output** panel:
```
From,To,Amount
Bruno,Ada,30
Chiara,Ada,60
Elena,Dario,25
Fabio,Dario,20
```

To see it also in the recipe, click **Decode** again, and add an **Output Encoded Content** ingredient.
