# When There Is No Plan

Somebody took the ladder. In the **Input** panel, remove
```asp
start(in_store(ladder)).
```

After 5 seconds there is an error: `TIMEOUT`. There is no plan with 6 steps, nor with 7, nor with 8... and clingo doesn't know that it will never find one. It goes on until the time is over.

You know better: nobody needs 20 steps to hang a picture. Add this line to the rules:
```asp
#const imax = 20.
```

Now the answer comes at once: `Expecting 1 models, found 0`. It means that there is no plan in the first 20 steps, counting the step 0 with no action at all.

Put the ladder back in the input. The line with `imax` can stay: it is a good habit.
