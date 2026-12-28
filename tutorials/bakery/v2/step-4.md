# Which Flour? Fractions

The flour is a mix of three. Add them to the **Input** panel, with the euros for a kilo, and the parts of protein and of fiber:
```asp
kind(white,0.9,0.10,0.03).
kind(strong,1.4,0.14,0.03).
kind(whole,1.1,0.13,0.11).
```

Then add a third **Optimize** ingredient:
```asp
__theory__(lpx).

% the flour for what we make, in kilos
total(T*0.001) :- T = #sum{ N*M,P : __value__(made(P),M), needs(P,flour,N) }.

% no negative kilos, and all together they are the total
&sum{ kilos(K) } >= 0 :- kind(K,_,_,_).
&sum{ kilos(K) : kind(K,_,_,_) } = T :- total(T).

% at least 12% of protein, and at most 6% of fiber
&sum{ (Protein-0.12)*kilos(K) : kind(K,_,Protein,_) } >= 0.
&sum{ (Fiber-0.06)*kilos(K) : kind(K,_,_,Fiber) } <= 0.

% as cheap as possible
&minimize{ Price*kilos(K) : kind(K,Price,_,_) }.
```

## How to read it

clingcon and clingo-lpx both have `&sum`, so the rules alone don't say which one you want. ASP Chef uses clingcon, unless the program has the line `__theory__(lpx).`: it is not a fact of your problem, but a note for ASP Chef (and for dumbo-asp, where it comes from; clingo alone doesn't know it). With clingo-lpx the variables can have any value, not only whole numbers.

The first rule reads the values of `made(...)`, that come from the ingredient above: they are normal atoms there. So each solver goes on from the work of the previous one.

Look at the values of `kilos(...)`. They have three arguments: the exact value, as a fraction in a string, and a number with up to 10 digits after the point. Use the string in other constraints, and the number everywhere else.

## An experiment

Remove the line `__theory__(lpx).`: now the same rules go to clingcon, that knows only whole numbers, and it stops at the first decimal with an error. Then put the line back.
