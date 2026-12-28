# The Finished Recipe

The bakery is ready to open! Compare your recipe with the finished one:

- [open it as a page](https://asp-chef.alviano.net/v2/s/tutorials/bakery/page): only what a reader needs;
- [open it in the editor](https://asp-chef.alviano.net/v2/s/tutorials/bakery/solution): all the ingredients, to read and to change.

## Go on by yourself

- The oven gets a second shelf, and now bakes two products at the same time. What changes in the rules of the first **Optimize**?
- The bread rises for one hour after it is kneaded, before it goes in the oven. One `&diff` is enough. Does the best order change?
- Cookies are sold in boxes of 4. Add a variable `boxes`, and a `&sum` that ties it to `made(cookies)`.
- A kind of flour is worth opening only for at least 3 kilos. How do you say it, with a choice for each kind?
- The bags of strong flour are of half a kilo. Use `&int{ bags }.` and a `&sum` to tie `bags` to `kilos(strong)`.
