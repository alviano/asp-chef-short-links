# Look Inside

First question: is it the program, or is it what *arrives* to the program?

In the **Operations panel** look for **Nop**, and add it. This operation does nothing: what comes in, goes out. Then move it up, before **Search Models**, with the arrow in its header.
Now click the **pause** button in the header of **Nop**. The recipe stops there, and the **Output panel** shows what arrives to **Search Models**.

Two discoveries:

- the atoms are `available(...)`, but the program says `avaliable`. It is just a typing mistake, and the solver cannot know;
- the second model is empty.

Click the **pause** button again to let the recipe go on, and correct the second line of the program:
```asp
{desk(P,D) : available(P,D)} = 1 :- day(D).
```

There is still an error. But the first week would be fine, so let's go on.
