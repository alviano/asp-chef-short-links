# A Report

For the report we need only the atoms `report(...)`, in order of time.

Add a **Filter** ingredient with pattern `^report`. An atom that does not match the pattern is removed.
The atoms of a model have no special order. Seconds are the argument in position 3 and minutes in position 2 (the hour is always the same). To sort by minutes and then by seconds, we start from the *least* important:

- add a **Sort by Predicate or Argument** ingredient, with **Sort by argument** `3`;
- add another one, with **Sort by argument** `2`.

Now the order is right, and the story is clear: five wrong passwords, and then a look for the page of the administrator.

Finally, add a **Table** ingredient, to show the report and search in it.
