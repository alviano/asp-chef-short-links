# The Finished Recipe

The picture is on the wall! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/v2/s/tutorials/how-many-steps/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/v2/s/tutorials/how-many-steps/solution): all the ingredients, to read and to change.

## Go on by yourself

- There is a second picture: add `picture(portrait).` to the input. How many steps now? And how many different plans of that length? (In the **Options** of **Search Models**, ask for all the models, and don't report an error if their number differs.)
- With two pictures, hang the portrait as soon as you can. Use **Optimize** in place of **Search Models**, and add `#program step(t).` and `:~ do(fetch(portrait),t). [t]` to the rules. **Optimize** finds the best among the shortest plans.
- The ladder must go back to the store. You need two new actions, one to take it and one to put it away, and one more `wanted`. No rule changes.
- Do you know the tutorial [Cross the river](https://asp-chef.alviano.net/s/tutorials/river-crossing)? There, the plan has at most 12 steps, and **Optimize** makes it short. Write it in steps.
