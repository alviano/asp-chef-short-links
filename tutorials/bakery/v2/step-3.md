# How Many? Whole Numbers

Add this to the **Input** panel. For each piece: the euros earned, and what it needs, in grams (eggs are pieces). At most so many can be sold.
```asp
earns(bread,2). earns(cake,9). earns(cookies,4).
sells(bread,20). sells(cake,8). sells(cookies,15).

needs(bread,flour,500).
needs(cake,flour,300).    needs(cake,eggs,4).    needs(cake,butter,200).
needs(cookies,flour,200). needs(cookies,eggs,1). needs(cookies,butter,100).

stock(flour,10000). stock(eggs,30). stock(butter,2000).
```

Then add another **Optimize** ingredient, below the first one:
```asp
% how many of each product
&dom{ 0..Max } = made(P) :- sells(P,Max).

% what they need is in the storeroom
&sum{ N*made(P) : needs(P,X,N) } <= Stock :- stock(X,Stock).

% as much money as possible
&maximize{ E*made(P) : earns(P,E) }.
```

## How to read it

`&dom` gives the possible values of a variable, and `&sum` is a sum with any number of variables, each multiplied by a number. The solver is now clingcon, because `&diff` can't do this.

Look at the values of `made(...)`. The cost is negative: for a solver, the highest gain is the lowest cost.

## An experiment

Tomorrow is a holiday, and at least 6 cakes are ordered. Add this line to the rules, and look at what is lost:
```asp
&sum{ made(cake) } >= 6.
```
Then remove it.
