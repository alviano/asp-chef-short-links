# Find a Plan

Every task gets a start. It must respect the order, and no place can host more tasks than its capacity. The cooks are a place too, as the oven and the stove.

Add an **Optimize** ingredient with the following content:
```asp
#const horizon = 36.
time(0..horizon-1).
capacity(cook,N) :- cooks(N).

{start(T,S) : S = 0..horizon-D} = 1 :- task(T,D,_).
:- before(A,B), task(A,D,_), start(A,S), start(B,S'), S' < S+D.

busy(P,T,S..S+D-1) :- start(T,S), task(T,D,P).
:- capacity(P,N), time(X), #count{T : busy(P,T,X)} > N.

% going(X): something is still to be done after X slots
going(X) :- start(T,S), task(T,D,_), X = S+D-1.
going(X) :- going(X+1), X >= 0.
:~ going(X). [1@1, X]

length(L) :- L = #count{X : going(X)}.

#show length/1.
#show start/2.
#show task/3.
#show dinner/2.
#show cooks/1.
```

The weak constraint makes every slot cost 1, so the best plan is the shortest one:
```asp
length(26).
```
That is 260 minutes, more than four hours. Let's look for help!
