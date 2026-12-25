# Queens in Peace

Leave the **Input panel** empty, and add an **Optimize** ingredient with the following content:
```asp
#const n = 7.
cell(1..n,1..n).

% a queen attacks along four lines: her row, her column, and two diagonals
line(row(R),R,C)    :- cell(R,C).
line(col(C),R,C)    :- cell(R,C).
line(down(R-C),R,C) :- cell(R,C).
line(up(R+C),R,C)   :- cell(R,C).

% each line belongs to at most one army
army(white). army(black).
{taken(P,L) : army(P)} 1 :- line(L,_,_).

% there is a queen where the army has all the lines
queen(P,R,C) :- cell(R,C), army(P), taken(P,L) : line(L,R,C).

size(K) :- K = 1..n*n, K <= #count{R,C : queen(white,R,C)}, K <= #count{R,C : queen(black,R,C)}.
:~ size(K). [-1, K]

#show queen/3.
```

The program is short, but wait and see... Most likely, you get this error:
```asp
Error: TIMEOUT 5 seconds (it can be increased with a Set Timeout ingredient).
```
(If you don't, congratulations for your computer. Go on anyway.)
