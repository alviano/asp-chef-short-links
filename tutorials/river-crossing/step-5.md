# Move Through the Plan

The output has everything, but it is hard to read. Let's look at one step at a time.

Add a **Slider** ingredient, and set

- the label (the first field) to `Step of the plan`,
- the minimum and the maximum (the second and the third field) both to `step`,
- the output predicate (the last field) to `now`.

The range is taken from the predicate `step` in the model, so the slider is always as long as the plan.
Move it, and look at the last atom in the output:
```asp
now(1).
```
