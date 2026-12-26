# Atoms as Data

We want to ask: *which predicates are there, and with how many arguments?* But in a rule, the name of a predicate cannot be a variable.

Add a **Wrap** ingredient: every atom becomes the argument of a new predicate.
```asp
__atom__(emp("Ada",2015,sales)).
__atom__(emp("Elena",2019)).
```

Now a rule can say `__atom__(X)`, and `X` is a whole atom. To look inside `X`, add an **Introspection Terms** ingredient. It gives functions to the next program: `@functor(X)` is the name of a term, and `@arity(X)` the number of its arguments.
They are in an encoded atom of the predicate `__at_term__`.
