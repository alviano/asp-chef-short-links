# Direct and Indirect

`shop` needs `log-kit`, even if it takes three links to get there. We need all the paths, of any length.
You can write two recursive rules, or let an operation write them for you.

Add a **Transitive Closure** ingredient. Set the input predicate (the first field) to `dep`, and the closure predicate (the second field) to `needs`.

Look at the output: there is no `needs` yet, but there is a new atom `__base64__("...")`.
It is the *program* with the two rules, encoded. The next ingredient is going to run it.
