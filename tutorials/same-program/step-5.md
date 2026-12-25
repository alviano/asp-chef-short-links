# Compare

Copy the **ID** of the **Store** ingredient, add a **Restore** ingredient, paste the ID in it, and activate **ECHO**: this way the first list is added to the second, instead of replacing it.

Then add a **Search Models** ingredient with the following content:
```asp
model(first,I) :- first(I).      true(first,I,X,W) :- first(I,(X,W)).
model(second,I) :- second(I).    true(second,I,X,W) :- second(I,(X,W)).

atom(X) :- true(_,_,X,_).
other(first,second). other(second,first).

% a model of a program that the other program does not have
differ(P,I,Q,J) :- other(P,Q), model(P,I), model(Q,J), true(P,I,X,W), not true(Q,J,X,W).
differ(P,I,Q,J) :- other(P,Q), model(P,I), model(Q,J), true(Q,J,X,W), not true(P,I,X,W).
only(P,I) :- other(P,Q), model(P,I), differ(P,I,Q,J) : model(Q,J).

equivalent :- not only(_,_).

#show equivalent/0.
#show only/2.
#show here(P,I,X) : only(P,I), true(P,I,X,h).
#show there(P,I,X) : only(P,I), true(P,I,X,t).
```

The second program has a model that the first does not have:
Both `a` and `b` are true *there*, and nothing is true *here*.
