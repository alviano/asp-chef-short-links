# Find the Odd Ones

Add a **Search Models** ingredient, set **Decode predicate** in its **Options** to `__at_term__`, so that it can use those functions, and copy the following content:
```asp
shape(X, @functor(X), @arity(X)) :- __atom__(X).
kind(F,N,C) :- shape(_,F,N), C = #count{X : shape(X,F,N)}.

% a kind of atom with only one instance is suspicious
odd(X)  :- shape(X,F,N), kind(F,N,1).
good(X) :- shape(X,_,_), not odd(X).

#show kind/3.
#show odd/1.
#show good/1.
```

The rules do not mention `emp` or `dept`: they work with *any* facts.
```asp
kind("emp",3,6).
kind("dept",1,3).
odd(emp("Elena",2019)).
odd(empl("Fabio",2020,it)).
```

Elena has no department, and Fabio has a predicate with a typing mistake.
