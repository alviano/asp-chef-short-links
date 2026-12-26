# The Same, or Not?

Copy the first program in the **Input** panel, and click its **Encode** button:
```asp
a ; b.
```

Add a **Search Models** ingredient, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**. Leave the program empty.
There are two answer sets, one with `a` and one with `b`. Replace the text in the **Input** with the second program, and you get the same two.

Now write these rules in the **Search Models** ingredient. They are "the rest of the program":
```asp
a :- b.
b :- a.
```

With the first program there is one answer set, with both `a` and `b`:
```asp
a.
b.
```
With the second program there is none! So they are *not* interchangeable.
But this was a lucky guess. What if we do not find the right rules?
