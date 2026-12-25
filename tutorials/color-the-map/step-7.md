# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/color-the-map/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/color-the-map/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. Hide the ingredients that only do the work, then disable **Edit ingredients** and **Show ingredient header bars** in the **Recipe panel** (top of this column), and hide the **Operations panel** and the input and output panels.
Do you want to remove also this tutorial? **Before hiding the header bars**, click on the number inside **Show ingredient header bars**, show all the ingredients up to the first **Restore**, and remove them.

## Go on by yourself

- In the **Javascript** ingredient, replace `country.subregion === "South America"` with `country.region === "Africa"`. Are four colors enough? And three? (The picture is bigger now: drag the background to move it, and use the wheel of the mouse to zoom.)
- Can Brazil and Chile have the same color? Add `:- color("BRA",X), color("CHL",Y), X != Y.` to the first **Search Models**. And Brazil and Peru?
