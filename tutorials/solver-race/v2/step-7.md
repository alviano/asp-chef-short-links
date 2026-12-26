# Better Than Any Setting

Now stop for a moment, and think about the *problem*.

If you have a solution and you swap the two colors, you have another solution. The solver does not know it, and it does all the work twice.
The row in the middle belongs to at most one army. Because we can swap the colors, we can decide that it is **not** the black one.

Add this line at the end of the program:
```asp
:- taken(black,row((n+1)/2)).
```

Look at the time, and at the answer: it is still 7.
```asp
__costs__((-7,)).
```

One line of the program is worth as much as the best settings. And they work together: from 7.2 seconds to 1.1, on my computer.
