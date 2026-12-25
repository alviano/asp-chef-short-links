# Can I Replace This Rule?

You want to simplify a big program. Somewhere in it there is

```asp
a ; b.
```

and you would like to write instead

```asp
a :- not b.
b :- not a.
```

The two have the same answer sets. Is it safe to replace one with the other, *whatever the rest of the program is*?
This property is called **strong equivalence**, and there is a way to check it without looking at the rest of the program.

In this tutorial you are going to

- see why the same answer sets are not enough,
- compute *here-and-there* models with **Reify Program** and **Meta Here and There Models**,
- work on two programs in the same recipe, with **Store**, **Clear** and **Restore**.

You should already know what an answer set is.
Every block of code has a button to copy it.
Move the slider above to go to the next step.
