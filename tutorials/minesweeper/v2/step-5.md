# What Is Certain

We could compare the models by hand, but there is an operation for this.

**Remove** the last **Search Models** ingredient (in its menu **···**), and add an **Intersection** ingredient in its place:
```asp
{mine(X)} :- candidate(X).
safe(X) :- candidate(X), not mine(X).

:- number(X,N), #count{Y : near(X,Y), mine(Y)} != N.
```

**Intersection** keeps only the atoms that are true in every answer set.
So here `mine(X)` means that there is a mine *for sure*, and `safe(X)` that there is none *for sure*:
```asp
mine((1,5)).
mine((4,6)).
mine((5,2)).
safe((1,2)).
safe((2,6)).
safe((3,6)).
safe((6,2)).
```

Four cells can be opened!
