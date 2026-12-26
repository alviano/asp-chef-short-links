# All the Bundles

A *bundle* is a set of subscriptions with everything you want, and nothing useless: if you drop one of them, you miss something.

Add a **Search Models** ingredient with the following content:
```asp
{subscribe(S)} :- price(S,_).

% everything you want
:- want(X), not subscribe(S) : offers(S,X).

% nothing useless: each service has something that no other service of the bundle has
useful(S) :- subscribe(S), want(X), offers(S,X), not subscribe(S') : offers(S',X), S' != S.
:- subscribe(S), not useful(S).

total(T) :- T = #sum{P,S : subscribe(S), price(S,P)}.

#show subscribe/1.
#show total/1.
```

Open its **Options**, set **Models to find** to `0` (all of them), and turn off **Error if the number differs**.

There are 3 bundles. Before we choose one, let's see what they have in common.
