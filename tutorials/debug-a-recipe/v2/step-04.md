# Look Inside

First question: is it the program, or is it what *arrives* to the program?

Move the pointer to the space above **Search Models**, click **+**, look for **Nop**, and choose it. This operation does nothing: what comes in, goes out.
Now point at the title bar of **Nop**, and click its **pause** button. The recipe stops there, and the **Output** panel shows what arrives to **Search Models**.

Two discoveries:

- the atoms are `available(...)`, but the program says `avaliable`. It is just a typing mistake, and the solver cannot know;
- the second model is empty.

Click **Go on**, below **Nop**, and correct the second line of the program:
```asp
{desk(P,D) : available(P,D)} = 1 :- day(D).
```

(There is also a quicker way to look inside: click the number of models between two ingredients.)

There is still an error. But the first week would be fine, so let's go on.
