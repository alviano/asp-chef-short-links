# Stable Models, the Hard Way

What is a stable model, in terms of those facts? Somebody wrote it in ASP, in a few rules.

Add a **Meta Stable Models** ingredient, which adds those rules to the model (encoded).
Then run them: add a **Search Models** ingredient, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**.
You get the same two models as before.

Now collect them in one model: add a **Merge** ingredient, and set its predicate to `stable`.
```asp
stable(1).
stable(1,rain).
stable(2).
stable(2,sun).
```

Finally, add a **Store** ingredient, to keep this result for the end. Its **Name** is `stable`.
