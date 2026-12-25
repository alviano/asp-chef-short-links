# Three Colors

The rest is a classic. Add a **Search Models** ingredient with the following content:
```asp
#const colors = 3.

{color(X,1..colors)} = 1 :- country(X,_,_).
:- border(X,Y), color(X,C), color(Y,C).
```

You get an error, because there is no model. Three colors are not enough!
