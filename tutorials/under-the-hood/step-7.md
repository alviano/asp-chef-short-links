# Without Variables

Now two ingredients that go in opposite directions:

- add a **Reify Program** ingredient. The program is prepared for the solver, and described with facts, such as `rule(...)`;
- add an **Unreify Program** ingredient, and disable **SHOW DIRECTIVES**. It reads those facts, and writes them again as rules.

It is not the program from which we started! To read it, add an **Output Encoded Content** ingredient, set its height to `480`, and activate **ECHO**, because we need the program also later.

It starts with lines like `__atom__(1).` They are the atoms that are always true: the solver does not need their names, and they are lost. No other rule mentions them here, so let's remove these lines: a program is text!
Add a **Regex Substitution** ingredient, and move it up, before **Output Encoded Content**. The pattern is `^__atom__\(\d+\)\.\n`, the flags are `gm`, and the replacement is empty.

Now it is short, and easy to read. Among others, there are these lines:
```asp
{mentor("Ada","Chiara")}.
{mentor("Bruno","Dario")}.
helped("Chiara") :- mentor("Ada","Chiara").
helped("Chiara") :- mentor("Greta","Chiara").
:- not helped("Chiara").
:- mentor("Ada","Hugo"), mentor("Ada","Chiara").
```

This is what the solver sees:

- there are no variables: each rule was copied for all the useful values;
- `senior`, `junior` and `emp` are not in the bodies anymore: they are always true or always false, so they were already checked;
- there is no `mentor("Bruno","Chiara")`. They are both in `it`, so nobody has to think about it.

If a program is slow, this is the place to look. Is this list much longer than you expected?
