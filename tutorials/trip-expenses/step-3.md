# From Expenses to Balances

What matters is the *balance* of each friend: what they paid, minus their share.
Who has a negative balance owes money, and who has a positive balance must receive it.

Add a **Search Models** ingredient with the following content:
```asp
expense(Row,Who,Paid) :- __cell__(Row,1,Who), __cell__(Row,2,Paid), Row > 1.
friend(X) :- expense(_,X,_).
paid(X,P) :- friend(X), P = #sum{A,Row : expense(Row,X,A)}.

total(T) :- T = #sum{A,Row : expense(Row,_,A)}.
friends(N) :- N = #count{X : friend(X)}.

% if the total cannot be divided equally, the first friends pay 1 more
rank(X,I) :- friend(X), I = #count{Y : friend(Y), Y <= X}.
share(X, T/N + 1) :- rank(X,I), total(T), friends(N), I <= T \ N.
share(X, T/N) :- rank(X,I), total(T), friends(N), I > T \ N.

balance(X, P-S) :- paid(X,P), share(X,S).

#show total/1.
#show paid/2.
#show share/2.
#show balance/2.
```

Row 1 is the header, so it is not an expense. The output includes
```asp
total(480).
paid("Ada",170).
share("Ada",80).
balance("Ada",90).
balance("Chiara",-60).
```
