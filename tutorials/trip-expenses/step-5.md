# As Few Transfers as Possible

Now the interesting part. Who owes money can `pay` those who must receive it.

Add an **Optimize** ingredient with the following content:
```asp
{pay(X,Y,A) : A = 1..M} 1 :- balance(X,B), B < 0, balance(Y,C), C > 0, M = #min{-B; C}.

:- balance(X,B), B < 0, #sum{A,Y : pay(X,Y,A)} != -B.
:- balance(Y,C), C > 0, #sum{A,X : pay(X,Y,A)} != C.

:~ pay(X,Y,A). [1@1, X,Y]
```

The two constraints say that in the end everybody is even. The weak constraint counts the transfers:
```asp
pay("Bruno","Ada",30).
pay("Chiara","Ada",60).
pay("Elena","Dario",25).
pay("Fabio","Dario",20).
__costs__((4,)).
```

Is it better than what you would do by hand? The usual way is that who owes the most pays who must receive the most, and so on.
Try it: here it needs 5 transfers.
