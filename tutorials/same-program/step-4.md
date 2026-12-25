# The Second Program

There is only one **Input**, but a recipe can also produce its own data.

Add a **Clear** ingredient, to start again from an empty model.
Then add an **Encode** ingredient with the second program. This is the same as the **ENCODE** button of the input.
```asp
a :- not b.
b :- not a.
```

Now repeat the same steps:

1. add a **Reify Program** ingredient;
2. add a **Meta Here and There Models** ingredient;
3. add a **Search Models** ingredient, set **# of models** to `0` and disable **RAISE ERROR**;
4. add a **Merge** ingredient with predicate `second`.

This time the models are 6, so we already know the answer. But which one makes the difference?
