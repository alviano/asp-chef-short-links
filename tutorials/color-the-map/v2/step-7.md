# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/color-the-map/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/color-the-map/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. In the menu **···** of the ingredients that only do the work, turn off **Details**. Then click **Share** at the top right, choose **A page**, and look at the result with **Preview**.

Do you want to remove also this tutorial? Its ingredients are all those up to the first **Restore**. Click the lines like **5 hidden ingredients** to see them, and point at the slider and at the text to see their small bar. Then choose **Remove** in the menu **···** of each of them. (Read this before you start: the text disappears with them.)

## Go on by yourself

- In the **Javascript** ingredient, replace `country.subregion === "South America"` with `country.region === "Africa"`. Are four colors enough? And three? (The picture is bigger now: drag the background to move it, and use the wheel of the mouse to zoom.)
- Can Brazil and Chile have the same color? Add `:- color("BRA",X), color("CHL",Y), X != Y.` to the first **Search Models**. And Brazil and Peru?
