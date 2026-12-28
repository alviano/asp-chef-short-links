# The Finished Recipe

Case closed! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/v2/s/tutorials/detective/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/v2/s/tutorials/detective/solution): all the ingredients, to read and to change.

You can turn your own recipe into a page. In the menu **···** of the ingredients that only do the work, turn off **Details**. Then click **Share** at the top right, choose **A page**, and look at the result with **Preview**.

Do you want to remove also this tutorial? Its ingredients are all those up to the first **Restore**. Click the lines like **5 hidden ingredients** to see them, and point at the slider and at the text to see their small bar. Then choose **Remove** in the menu **···** of each of them. (Read this before you start: the text disappears with them.)

## Go on by yourself

- What if only one of the four **lies**? Change the program: `= 1` becomes `= 3` in the line of `honest`. The culprit is another one.
- Is there only one solution? In the **Options** of **Search Models**, ask for all the models, and don't report an error if their number differs.
- Teach the grammar a new sentence: `Dario says it was Anna or Carla.` You need a new `claim` in Prolog, and a new rule for `true` in ASP.
- Prolog programs can run forever. Try the query `repeat, fail.`: after 5 seconds the recipe stops with an error. **Set Timeout** changes the limit, for clingo and for Prolog.
