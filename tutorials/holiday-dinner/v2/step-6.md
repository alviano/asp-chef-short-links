# What Time Is It?

Slots are fine for the solver, but people have a clock.
Let's take the fastest plan (with the fewest cooks), and count back from dinner.

We need to write times as `16:00`. The function `@string_format` does it: programs can call functions on strings without adding anything to the recipe.
Add a **Search Models** ingredient with the following content:
```asp
best(I) :- plan(I,length(L)), plan(I,cooks(N)), #count{J : plan(J,length(L')), plan(J,cooks(N')), (L',N') < (L,N)} = 0.
start(T,S) :- best(I), plan(I,start(T,S)).
task(T,D,P) :- best(I), plan(I,task(T,D,P)).
length(L) :- best(I), plan(I,length(L)).
cooks(N) :- best(I), plan(I,cooks(N)).
dinner(H,M) :- best(I), plan(I,dinner(H,M)).

% minutes from midnight
minutes(T, B, B+10*D) :- start(T,S), task(T,D,_), length(L), dinner(H,M), B = 60*H + M - 10*(L-S).
clock(X, @string_format("%02d:%02d", X/60, X\60)) :- minutes(_,X,_).
clock(X, @string_format("%02d:%02d", X/60, X\60)) :- minutes(_,_,X).

row(T, P, From, To) :- task(T,_,P), minutes(T,B,E), clock(B,From), clock(E,To).
begin(C) :- B = #min{X : minutes(_,X,_)}, clock(B,C).

#show row/4.
#show begin/1.
#show cooks/1.
```

Now the answer to our question is in the output:
```asp
cooks(2).
begin("16:00").
```
