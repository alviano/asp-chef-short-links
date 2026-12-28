# When? Times and Order

Write this in the **Input** panel: each product is kneaded, then baked, and the numbers are minutes.
```asp
takes(bread,knead,20).   takes(bread,bake,40).
takes(cake,knead,15).    takes(cake,bake,35).
takes(cookies,knead,10). takes(cookies,bake,12).
```

Then add an **Optimize** ingredient with these rules:
```asp
% nothing starts before 0, and a product is kneaded before it is baked
&diff{ 0 - start(P,A) } <= 0 :- takes(P,A,_).
&diff{ start(P,knead) - start(P,bake) } <= -D :- takes(P,knead,D).

% one baker and one oven: of two products, one goes first
{before(P,Q,A); before(Q,P,A)} = 1 :- takes(P,A,_), takes(Q,A,_), P < Q.
&diff{ start(P,A) - start(Q,A) } <= -D :- before(P,Q,A), takes(P,A,D).

% the end is after everything, and as early as possible
&diff{ start(P,A) - end } <= -D :- takes(P,A,D).
&minimize{ end }.
```

## How to read it

`&diff{ x - y } <= -20` says that `x` is at least 20 less than `y`: here, that `x` starts at least 20 minutes before `y`. There are always two variables, or one and 0.

The variables, as `start(bread,bake)`, are not atoms. Rules **choose the order** with `before`, and clingo-dl **finds the times**. In the output each variable has its value: look for `__value__(end,...)`.

With all the times one after the other it would take 132 minutes. How many are they now?
