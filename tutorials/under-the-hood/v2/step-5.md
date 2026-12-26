# Only the Good Ones

Let's go on with the good atoms. They are inside `good(...)`, and we want them back as they were.

Add an **Unwrap** ingredient, and set its predicate to `good`.

It takes the atoms out of `good`, and drops everything else. In the output there are only clean facts:
```asp
emp("Ada",2015,sales).
dept(legal).
```
