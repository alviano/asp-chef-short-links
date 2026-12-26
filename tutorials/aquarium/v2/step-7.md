# Output Format

The output is expected to be a CSV as follows:

> `S` lines of `S` chars each, where `.` denotes a free cell, and `*` denotes a cell with water.

Add a **Search Models** with the following content:
```asp
__cell__(I,J,"*") :- water(I,J).
__cell__(I,J,".") :- group(I,J,_), not water(I,J).
```

After that, add a **Generate CSV** ingredient, open its **Options**, and delete the **Separator**.
Finally, add a **Select Predicates** ingredient, select only `__base64__` and click **Decode** in the **Output** panel.
You should see the following output:
```
****..
**.***
.*..**
***.**
*....*
***.**
```