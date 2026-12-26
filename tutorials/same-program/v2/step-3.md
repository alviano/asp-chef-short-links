# Here and There

The answer comes from the logic of *here-and-there*. A model is a pair of sets: what is true **here**, and what is true **there**, where *here* is a part of *there*.

**Theorem** (Lifschitz, Pearce and Valverde, 2001): two programs are strongly equivalent if and only if they have the same here-and-there models.

So we do not have to look for the right rules. We compare two finite lists.

First, put the first program back in the **Input**, and **remove** the **Search Models** ingredient (in its menu **···**).

Then add a **Reify Program** ingredient, which describes the program with facts,
and a **Meta Here and There Models** ingredient, which adds the definition of these models, written in ASP.

Run it: add a **Search Models** ingredient, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**.
There are 5 models. An element like `(a,h)` says that `a` is true here, and `(a,t)` that `a` is true there.

To finish, add a **Merge** ingredient with predicate `first`,
and a **Store** ingredient, to keep the result for later. Write `first program` in its **Name**.
