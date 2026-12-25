# A First Plan

Time is a sequence of steps, and `at(X,S,T)` says that `X` is on side `S` at time `T`.
At every step the farmer may cross the river, and carry one item that is on the same side.

Add an **Optimize** ingredient with the following content:
```asp
#const horizon = 12.
time(0..horizon).
who(farmer).
who(X) :- item(X).
opposite(left,right). opposite(right,left).

at(X,left,0) :- who(X).

{cross(T)} :- time(T), T > 0.
:- cross(T), T > 1, not cross(T-1).
{carry(X,T) : item(X)} 1 :- cross(T).
:- carry(X,T), at(X,S,T-1), not at(farmer,S,T-1).

moved(farmer,T) :- cross(T).
moved(X,T) :- carry(X,T).
at(X,S',T) :- moved(X,T), at(X,S,T-1), opposite(S,S').
at(X,S,T) :- time(T), at(X,S,T-1), not moved(X,T).

:- who(X), not at(X,right,horizon).

:~ cross(T). [1@1, T]

step(0).
step(T) :- cross(T).

#show step/1.
#show carry/2.
#show picture/2.
#show at(X,S,T) : at(X,S,T), step(T).
```

The weak constraint (the line with `:~`) makes every crossing cost 1, so that an optimal model is a shortest plan.
The cost is added to the output:
```asp
__costs__((5,)).
```

Five crossings! Look at the atoms `carry(X,T)` in the output. Do you trust this plan?
