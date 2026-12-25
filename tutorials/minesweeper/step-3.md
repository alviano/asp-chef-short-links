# Better Names

Open and closed cells are different things, so let's give them different names.
We also need to know which closed cells are near a number: they are our `candidate` cells, and nothing is known about the others.

Add a **Search Models** ingredient with the following content:
```asp
number((R,C),N) :- __cell__(R,C,N), N != "?".
closed((R,C)) :- __cell__(R,C,"?").

near((R,C),(R',C')) :- number((R,C),_), closed((R',C')), |R-R'| <= 1, |C-C'| <= 1.
candidate(X) :- near(_,X).

#show number/2.
#show closed/1.
#show near/2.
#show candidate/1.
```

Here a cell is a pair, as in
```asp
number((2,2),1).
closed((1,1)).
candidate((1,1)).
```
