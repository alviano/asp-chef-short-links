# Nobody Eats Anybody

Of course not: we never said what `eats` means.
In the plan above, somebody is left alone with their dinner.

Add the missing constraint **at the end** of the program in **Optimize**:
```asp
:- eats(A,B), at(A,S,T), at(B,S,T), not at(farmer,S,T).
```

Now the cost is
```asp
__costs__((7,)).
```
Look at when the goat is carried: it crosses the river three times.
