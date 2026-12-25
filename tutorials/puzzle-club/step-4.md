# One Model for Each Winner

We want to show the first two. Everything that we do for one, we have to do for the other. In a recipe there is an easy way: have two models!

**Split** creates a model for each `__model__(I)`, with all the atoms `X` such that there is `__model__(I,X)`. (It is the opposite of **Merge**.)
Add a **Search Models** ingredient to write these atoms:
```asp
__model__(I) :- __index__(I,_), I <= 2.
__model__(I, winner(I,P,N,U)) :- __model__(I), __index__(I,total(P,N,U)).
#show __model__/1.
#show __model__/2.
```
Then add a **Split** ingredient,
and a **Sort Models Canonically** ingredient, because **Split** may change the order.
