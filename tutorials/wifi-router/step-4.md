# The Best Socket

Add an **Optimize** ingredient with the following content:
```asp
point(1..W,1..H) :- house(W,H).

{router(X,Y) : socket(X,Y)} = N :- routers(N).

walls(X,X',N) :- socket(X,_), point(X',_), N = #count{W : wall(W), X <= W, W < X'; W : wall(W), X' <= W, W < X}.
from(X,Y,X',Y',@signal(X-X',Y-Y',N)) :- socket(X,Y), point(X',Y'), walls(X,X',N).

% with more routers, use the strongest signal
signal(X',Y',S) :- point(X',Y'), S = #max{V : router(X,Y), from(X,Y,X',Y',V)}.

worst(S) :- S = #min{V : device(_,X,Y), signal(X,Y,V)}.
:~ worst(S). [-S@2]
:~ device(D,X,Y), signal(X,Y,S). [-S@1, D]

#show router/2.
#show signal/3.
#show device/3.
#show worst/1.
```

First, the device with the *worst* signal must have as much signal as possible. Then, the sum of all of them.
```asp
router(6,4).
worst(28).
```
