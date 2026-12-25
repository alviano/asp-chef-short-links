# The Best Tables

Add an **Optimize** ingredient with the following content:
```asp
{sits(G,T) : T = 1..tables} = 1 :- guest(G).
:- T = 1..tables, #count{G : sits(G,T)} > seats.

same(A,B) :- sits(A,T), sits(B,T), A != B.
:- together(A,B), not same(A,B).
:- apart(A,B), same(A,B).

% the names of the tables do not matter: fill them in alphabetical order
first(T,G) :- T = 1..tables, G = #min{X : sits(X,T)}.
:- first(T,G), first(T+1,G'), G' < G.

% nobody alone, and as many friends as possible at the same table
alone(G) :- guest(G), not same(G,F) : friend(G,F).
:~ alone(G). [1@2, G]
:~ knows(A,B), not same(A,B). [1@1, A,B]

#show sits/2.
#show alone/1.
```

The program uses `friend`, `tables` and `seats`, and does not define any of them: they come from the encoded programs.

The most important cost comes first: nobody is alone. Then 3 pairs of friends are at different tables, and it is impossible to do better.
