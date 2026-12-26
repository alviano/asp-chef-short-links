# The Finished Recipe

Well done! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/s/tutorials/semantics-lab/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/s/tutorials/semantics-lab/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. In the menu **···** of the ingredients that only do the work, turn off **Details**. Then click **Share** at the top right, choose **A page**, and look at the result with **Preview**.

Do you want to remove also this tutorial? Its ingredients are all those up to the first **Restore**. Click the lines like **5 hidden ingredients** to see them, and point at the slider and at the text to see their small bar. Then choose **Remove** in the menu **···** of each of them. (Read this before you start: the text disappears with them.)

## Go on by yourself

Change the program in the **Input**, and look at the table.

- Remove the first two rules. Now stable and supported models are the same, because the program has no positive cycle: it is *tight*.
- Add `:- sun.` to the program. A constraint removes the same rows, whatever the semantics.
- Add `ann :- sun.` and try to guess the table before you look.
