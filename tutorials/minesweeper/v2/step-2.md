# Read the Grid

Copy the grid in the **Input** panel, and click its **Encode** button, as it is not a list of facts:
```
??????
?1122?
?1001?
?2101?
??1011
??1000
```

Add a **Parse CSV** ingredient, open its **Options**, and **delete** the **Separator**: without a separator, every character is a cell.

The output has one fact for each cell, with its row, its column and its value:
```asp
__cell__(1,1,"?").
__cell__(2,2,1).
__cell__(2,3,1).
```
