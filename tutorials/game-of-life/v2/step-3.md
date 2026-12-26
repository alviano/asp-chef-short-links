# The Future

There is nothing to guess: the first grid decides all the others.
Add a **Search Models** ingredient with the following content:
```asp
#const last = 31.

size(N) :- N = #max{R : __cell__(R,_,_)}.
cell(0..N-1,0..N-1) :- size(N).
alive(R-1,C-1,0) :- __cell__(R,C,"#").

% the eight neighbors; the world has no border: after the last row there is the first one
near(R,C,(R+DR+N)\N,(C+DC+N)\N) :- cell(R,C), size(N), DR = -1..1, DC = -1..1, (DR,DC) != (0,0).

alive(R,C,T+1) :- T = 0..last-1, alive(R,C,T), 2 <= #count{R',C' : near(R,C,R',C'), alive(R',C',T)} <= 3.
alive(R,C,T+1) :- T = 0..last-1, cell(R,C), not alive(R,C,T), #count{R',C' : near(R,C,R',C'), alive(R',C',T)} = 3.

#show size/1.
#show alive/3.
```

Here `alive(R,C,T)` means that a cell is alive at time `T`, and `\` is the remainder of a division.
In one model we have 32 grids, from time 0 to time 31, that is, the whole movie:
```asp
alive(0,1,0).
alive(2,2,0).
...
```
