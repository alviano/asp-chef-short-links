# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/debug-a-recipe/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/debug-a-recipe/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. Hide the ingredients that only do the work, then disable **Edit ingredients** and **Show ingredient header bars** in the **Recipe panel** (top of this column), and hide the **Operations panel** and the input and output panels.
Do you want to remove also this tutorial? **Before hiding the header bars**, click on the number inside **Show ingredient header bars**, show all the ingredients up to the first **Restore**, and remove them.

## What to do when a recipe does not work

1. Stop the recipe in the middle, and look at what arrives. (Every ingredient has the **pause** button. **Nop** is useful to have a fixed place for it.)
2. Compare the names of the predicates, letter by letter, and the number of their arguments.
3. Replace the constraints with `problem(...)`, and count the problems.
4. The result never changes? Think of the cache.

## Go on by yourself

- Give Dario one more day in the third week, `wed`. Is there still a problem?
- In the first week Chiara is on holiday: remove her facts. What does the recipe say?
