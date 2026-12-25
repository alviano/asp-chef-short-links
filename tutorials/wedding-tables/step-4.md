# Parameters

How many tables, and how many seats? In a program, we would write
```asp
#const tables = 3.
#const seats = 4.
```
But then to change them you have to open the program. It is better to have them in the **Input**, close to the guests.

Add a **Predicate to Constants** ingredient. The fields are already fine: every fact `__const__(name,value)` becomes a line `#const name = value.` in another encoded program.

Look at the output: the two facts are gone, and there are two atoms `__base64__`.
