# Don't Wait Too Long

There is another way to be stuck: a program that takes forever.
By default a computation is stopped after 5 seconds, with an error that says `TIMEOUT`. While you look for a mistake, you may want to know it sooner.

Add a **Set Timeout** ingredient above **Optimize**, with the **+**, and set it to `2` seconds.

It works for all the ingredients after it. This small problem takes much less, so nothing changes. When a program is right and it is just difficult, use the same ingredient to give it *more* time.
