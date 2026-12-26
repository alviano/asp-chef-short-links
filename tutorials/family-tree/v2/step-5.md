# Ask

Now the query. Add another **Encode** ingredient, set the **Predicate** in its **Options** to `__query__`, and use this content:
```prolog
me(Me), related(Me, Who, Relation).
```

Then add a **@preview/SWI Prolog** ingredient. The first time it takes a moment, because the whole Prolog system is loaded in your browser.

There is one atom for each answer, with the values of the variables in alphabetical order: `Me`, `Relation`, and `Who`.
```asp
__answer__("Gaia","grandparent","Carlo").
__answer__("Gaia","cousin of degree 1, 1 times removed","Luca").
```

So Luca is a first cousin, once removed. And his son Nico?
