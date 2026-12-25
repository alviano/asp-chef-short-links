# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/streaming-services/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/streaming-services/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. Hide the ingredients that only do the work, then disable **Edit ingredients** and **Show ingredient header bars** in the **Recipe panel** (top of this column), and hide the **Operations panel** and the input and output panels.
Do you want to remove also this tutorial? **Before hiding the header bars**, click on the number inside **Show ingredient header bars**, show all the ingredients up to the first **Restore**, and remove them.

## Go on by yourself

- You are not so interested in "Deep Field". Remove it from the **Input**. Which bundle is the cheapest now, and how much do you save?
- If you only need the cheapest bundle, there is no reason to compute all of them. Replace **Search Models** with **Optimize**, and add `:~ subscribe(S), price(S,P). [P@1, S]` to the program.
