# Guess the Length

Add a **Search Models** ingredient with these rules:
```asp
#const n = 4.

% one action for each step, and only if it has what it needs
{do(A,T) : act(A)} = 1 :- T = 1..n.
:- do(A,T), needs(A,F), not state(F,T-1).

% what is true after each step
state(F,0) :- start(F).
state(F,T) :- do(A,T), makes(A,F).
state(F,T) :- state(F,T-1), T = 1..n, not undone(F,T).
undone(F,T) :- do(A,T), undoes(A,F).

% at the end there is all we want
:- wanted(F), not state(F,n).

#show do/2.
```

There is an error: `Expecting 1 models, found 0`. Four steps are not enough. Now change the number in the first line, and look at the output each time:

| `n` | What happens |
|---|---|
| 5 | no plan |
| 6 | a plan! |
| 7 | no plan again |
| 8 | a plan that opens and closes the store once more, for nothing |

So a big number is not a safe guess: with 7 you would think that there is no way to hang the picture. The right way is to try 0, 1, 2, and so on, and to stop at the first plan. Clingo can do it for you.
