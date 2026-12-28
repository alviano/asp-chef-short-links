# Which Solver, and When?

| | Solver | Write | Good for |
|---|---|---|---|
| Times, order, distances | clingo-dl | `&diff` | schedules: only differences of two variables, and very fast |
| Whole numbers | clingcon | `&sum`, `&dom`, `&distinct`, `&disjoint` | quantities, budgets, tasks that do not overlap |
| Fractions | clingo-lpx | `__theory__(lpx).` and `&sum` | mixes, flows, shares |

## Good to know

- **One solver for each ingredient.** Two of them can't be in the same program. Use two ingredients, as here, or the solver that can do it all: clingcon has also `&diff`, and clingo-lpx has `&diff`, `&sum`, and whole numbers with `&int{ x }`. It is slower on large problems.
- **Without an objective**, clingo-dl gives the smallest times and clingo-lpx one solution for each model, but clingcon gives **each assignment as another model**. They can be millions: give small domains, and don't ask for all of them.
- **Choose in the right order.** Here each question was answered on its own, from the first to the last. It is simple and fast, but the first answer doesn't know the next questions. If the price of the flour could change how many cakes to make, both should be in the same ingredient: with clingo-lpx, and `&int{ made(P) : sells(P,_) }.` for the products.
- **Do you need them?** If the numbers are few and small, `#sum` and `#minimize` of clingo are enough.

There is more in the documentation of **Search Models** and **Optimize**.
