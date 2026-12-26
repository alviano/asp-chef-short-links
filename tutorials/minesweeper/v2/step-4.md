# One Solution Is Not Enough

Where can the mines be? Guess them, and check the numbers.
Add another **Search Models** ingredient:
```asp
{mine(X)} :- candidate(X).
:- number(X,N), #count{Y : near(X,Y), mine(Y)} != N.

#show mine/1.
```

The output is a list of mines that agrees with all the numbers. But is it the only one?

Open its **Options**, set **Models to find** to `0`, which means *all of them*, and turn off **Error if the number differs** (we do not know how many to expect).
Now there are 4 models. Compare them: some mines are in all of them, others are not.

If you open a cell because *one* solution says that it is safe, you may lose.
