# If You Must Guess, Guess Well

When you have opened all the ✅ cells, you may have to guess.
Then count: in how many solutions does a cell hide a mine?

We need all the solutions again. Add a **Search Models** ingredient with
```asp
{mine(X)} :- candidate(X).
:- number(X,N), #count{Y : near(X,Y), mine(Y)} != N.

#show number/2.
#show candidate/1.
#show mine/1.
```
and, as before, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**.

Rules look at one model at a time, so they cannot compare the four solutions.
Add a **Merge** ingredient: it puts all of them in one model, where `__model__(3, mine((1,1)))` means that `mine((1,1))` is in the third one.
Now counting is easy. Add one more **Search Models** ingredient:
```asp
layouts(N) :- N = #count{I : __model__(I)}.
number(X,N) :- __model__(1, number(X,N)).
risk(X, 100*K/N) :- __model__(1, candidate(X)), layouts(N), K = #count{I : __model__(I, mine(X))}.

#show layouts/1.
#show number/2.
#show risk/2.
```

You should see, among others,
```asp
layouts(4).
risk((1,1),25).
risk((1,4),75).
risk((4,1),50).
```
