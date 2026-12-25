# Facts and Rules Together

Every new colleague needs a mentor from another department. We are not going to solve this now: we want to see the *program*.

A program is made of facts and rules. First the facts: add an **Encode Input** ingredient. The whole model becomes the text of a program, encoded in one atom.
Then the rules: add an **Encode** ingredient with the following content:
```asp
senior(X) :- emp(X,Year,_), Year < 2020.
junior(Y) :- emp(Y,_,_), not senior(Y).

{mentor(X,Y)} :- senior(X), junior(Y), emp(X,_,D), emp(Y,_,D'), D != D'.
helped(Y) :- mentor(_,Y).

:- junior(Y), not helped(Y).
:- mentor(X,Y), mentor(X,Y'), Y < Y'.
```

There are two atoms `__base64__`, one for each piece. Add a **Pack Program** ingredient to have the whole program in a single atom.
