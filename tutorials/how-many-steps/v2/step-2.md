# The World

Write this in the **Input** panel:
```asp
% what is true now, and what we want
start(closed). start(hands_free).
start(in_store(ladder)). start(in_store(X)) :- picture(X).
picture(map).
wanted(hung(X)) :- picture(X). wanted(closed).

% the actions: what each one needs, makes true, and undoes
act(open).          needs(open,closed).                  makes(open,opened).   undoes(open,closed).
act(close).         needs(close,(opened;hands_free)).    makes(close,closed).  undoes(close,opened).

act(fetch(X)) :- start(in_store(X)).
needs(fetch(X),(opened;hands_free;in_store(X))) :- act(fetch(X)).
makes(fetch(X),holding(X)) :- act(fetch(X)).
undoes(fetch(X),(hands_free;in_store(X))) :- act(fetch(X)).

act(place(ladder)). needs(place(ladder),holding(ladder)). makes(place(ladder),(ladder_ready;hands_free)). undoes(place(ladder),holding(ladder)).

act(hang(X)) :- picture(X).
needs(hang(X),(holding(X);ladder_ready)) :- picture(X).
makes(hang(X),(hung(X);hands_free)) :- picture(X).
undoes(hang(X),holding(X)) :- picture(X).
```

There are no rules on time here. The facts only say what is true at the start (`start`), what we want (`wanted`), and what each action `needs`, `makes` true, and `undoes`.

For example, `fetch(map)` needs an open store and free hands. After it you are holding the map, your hands are not free, and the map is not in the store.
