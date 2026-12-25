# Finer Settings

A configuration is a set of many choices. You can also change some of them one by one.

Add a **Set SAT Preprocessing** ingredient, and move it up, before **Optimize**. Before the search starts, the solver simplifies the program, and here you decide how hard it tries. Compare the four values, and leave `no`.

Then add a **Set Transformation of Extended Rules** ingredient, and move it before **Optimize** too. It is about rules with `#count`, `#sum` and choices: the solver can use them as they are, or rewrite them as simple rules.
Its initial value is `all`, that is, rewrite everything. **Look at the time!** Our `size` counts up to 49 queens, and as simple rules it becomes huge. Now select `no`.

The lesson: a setting is not good or bad, it is good or bad *for a program*. When you add one, measure.
