# Who Did It?

Now it's the turn of ASP. Add a **Search Models** ingredient with these rules:
```asp
says(X,S) :- __answer__(says(X,S)).
suspect(X) :- says(X,_).

% one culprit, and only one of them tells the truth
{guilty(X) : suspect(X)} = 1.
{honest(X) : suspect(X)} = 1.

% when a claim is true
true(guilty(X)) :- guilty(X).
true(innocent(X)) :- suspect(X), not guilty(X).
true(liar(X)) :- suspect(X), not honest(X).

% the honest ones say true things, the others don't
:- says(X,S), honest(X), not true(S).
:- says(X,S), not honest(X), true(S).
```

Guess a culprit and an honest guest, then discard the guesses that don't match the notebook. Note how `says(X,S)` takes a whole claim in the variable `S`, whatever it is.

Look for `guilty` in the output. Did you guess it?
