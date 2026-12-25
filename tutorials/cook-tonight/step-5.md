# Choose

There is nothing to search here: we only derive some atoms, and keep those that we need. **Show** is made for this.

The score of a dish is the percentage of its ingredients that we have. Dishes that take too long, or have meat for a vegetarian, are discarded.

Add a **Show** ingredient with the following content:
```asp
limit(M) :- minutes(M).
limit(60) :- not minutes(_).

discarded(D) :- dish(D,M), limit(L), M > L.
discarded(D) :- uses(D,I), meat(I), vegetarian(true).

missing(D,I) :- uses(D,I), not have(I).
score(D, 100*H/N) :- dish(D,_), not discarded(D),
    N = #count{I : uses(D,I)}, H = #count{I : uses(D,I), have(I)}.
best(D) :- score(D,S), S = #max{S' : score(_,S')}.
ready(D) :- best(D), score(D,100).

#show score/2.
#show best/1.
#show ready/1.
#show missing(D,I) : best(D), missing(D,I).
```

With the answers of the previous step, two dishes are ready:
```asp
ready("Omelette").
ready("Shakshuka").
score("Chickpea stew",66).
```

Only the predicates named in the `#show` directives are left in the output.
