# Move Through the Plan

The output has everything, but it is hard to read. Let's look at one step at a time.

Add a **Slider** ingredient, open its **Options**, and set

- **Label** to `Step of the plan`,
- **Minimum** and **Maximum** both to `step`,
- **Predicate for the value** to `now`.

The range is taken from the predicate `step` in the model, so the slider is always as long as the plan.
Move it, and look at the last atom in the output:
```asp
now(1).
```
