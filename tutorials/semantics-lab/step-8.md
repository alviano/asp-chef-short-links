# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/semantics-lab/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/semantics-lab/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. Hide the ingredients that only do the work, then disable **Edit ingredients** and **Show ingredient header bars** in the **Recipe panel** (top of this column), and hide the **Operations panel** and the input and output panels.
Do you want to remove also this tutorial? **Before hiding the header bars**, click on the number inside **Show ingredient header bars**, show all the ingredients up to the first **Restore**, and remove them.

## Go on by yourself

Change the program in the **Input**, and look at the table.

- Remove the first two rules. Now stable and supported models are the same, because the program has no positive cycle: it is *tight*.
- Add `:- sun.` to the program. A constraint removes the same rows, whatever the semantics.
- Add `ann :- sun.` and try to guess the table before you look.
