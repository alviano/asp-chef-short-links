# Four Kitchens at Once

You could change `cooks(1)` to `cooks(2)`, take note of the length, and try again with 3.
But a recipe works on a *list* of models, and every ingredient is applied to each of them. Let's use it.

First, delete `cooks(1).` from the **Input**.

Then add a **Search Models** ingredient **before** **Optimize**: click the button with the square and the up arrow in the header of **Optimize**, or add it at the end and move it. Its content is
```asp
{cooks(1..4)} = 1.
```
Set **# of models** to `0`, and disable **RAISE ERROR**: we want all the models, whatever their number.

There are four models, each with a different number of cooks, and **Optimize** finds the best plan for each of them.

Finally, add a **Merge** ingredient at the end, and set its predicate to `plan`.
Now the four plans are in one model, and we can compare them:
```asp
plan(1,cooks(2)).
plan(1,length(21)).
...
```
Here `plan(1,...)` is what was in the first model. The numbers of the models may be different for you.
