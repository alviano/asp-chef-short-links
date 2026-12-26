# Count and Sort

Add a **Search Models** ingredient to count the votes:
```asp
total(P,N,U) :- puzzle(P,U), N = #count{X : vote(X,P)}.
#show total/3.
```

Now the ranking. We don't need rules for it: add a **Sort by Predicate or Argument** ingredient, set **Sort by argument** to `2` (the number of votes), and turn on **Descending**.

The atoms are in the right order, but the next program would not know: for a program, a model is a set. So add an **Index** ingredient, which writes the position of each atom.
```asp
__index__(1,total("Fortress",3,"https://...")).
__index__(2,total("Aquarium",2,"https://...")).
__index__(3,total("Billy the Kid",1,"https://...")).
```
