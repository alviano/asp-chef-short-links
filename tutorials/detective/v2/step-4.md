# Ask Prolog

Prolog also needs a query. Add another **Encode** ingredient, set the **Predicate** in its **Options** to `__query__`, and use this content:
```prolog
statement(S).
```

Then add a **@preview/SWI Prolog** ingredient. The first time it takes a moment, because the whole Prolog system is loaded in your browser.

There is one atom for each answer:
```asp
__answer__(says(anna,guilty(bruno))).
__answer__(says(bruno,guilty(dario))).
__answer__(says(carla,innocent(carla))).
__answer__(says(dario,liar(bruno))).
```

The sentences are now terms, and ASP can work with them.

## Two experiments

- In the program, remove the dot at the end of the line of `claim(liar(X))`. The recipe stops, and tells you the ingredient and the place where Prolog got lost: just after the missing dot. Put the dot back.
- In the notebook, add the line `Elena says she was asleep.` The grammar doesn't know this sentence, and the answer is `unread("Elena says she was asleep.")`: nothing is lost in silence. Remove the line.
