# Again, From the Beginning

The movie starts from a random point, because it depends on the clock. We want a key to restart it.

Add a **Keybinding** ingredient, **before** the **Timer**: move the pointer to the space above **Timer**, click **+**, and choose it. Set its **Key** to `r`.

Press `Escape`, so that no field has the focus, and then `r`.
There is a new atom in the model, such as `__key__("r",index(18),time(15,43,10))`. It is the moment when you pressed the key, and the program that we wrote before counts the seconds from there.

The movie starts again from your grid, as often as you like.
