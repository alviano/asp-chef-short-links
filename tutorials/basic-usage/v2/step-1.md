# Pills of Answer Set Programming

> We want to **learn ASP**, and we want to do it **using ASP!**

## What the hell is this?!?

This is **ASP Chef**, a very recent product of mine aiming at bringing in our community the _amazing user experience_ of [CyberChef](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)&input=V1c5MUlHTmhibTV2ZENCeWRXNGdRVk5RSUdobGNtVWdPaWc9) that many cybersecurity learners and professionals are used to.


## Layout

The layout of ASP Chef is designed to ease the definition of pipelines using the [clingo-wasm](https://github.com/domoritz/clingo-wasm) ASP engine.
On the left you can see the list of **operations**.
Type something in the field **Find an operation** to restrict the shown operations.
Click on an operation to add it at the end of the recipe, which is shown here in the middle.
**Input** and **Output** are on the right of the screen.

Each operation in the recipe is called **ingredient**.
Point at its title bar to see its buttons: help, skip, stop, and the menu **···** with everything else.
Between two ingredients there is the number of models that go from one to the other: click it to see them.
There is also a **+**, to add an ingredient right there.

Finally, the bar at the top has the name of the recipe, the button **Share**, and the menu **···** of the whole recipe.


## Keybindings

Press `Ctrl K` (`⌘ K` on a Mac) at any time to find an operation or a command, without the mouse.

You can jump to the field **Find an operation** by releasing the focus (press `ESC`) and using the keybinding `F`.
After that, you may notice that some keybindings are shown on the first 11 operations;
the first operation is associated with `ENTER`, then there are `1`, `2` and so on, and finally there is `0`.

Similarly, you can jump to the input panel with the keybinding `I`.

Other keybindings are available for the commands of the menu **···** at the top right:
- `H` to toggle the inline help;
- `O` to set the options of ASP Chef;
- `Arrow Left` to toggle the operations;
- `Arrow Right` to toggle input and output;
- `D` to toggle the details of the ingredients;
- `E` to toggle the editing of ingredients;
- `B` to toggle the title bars of the ingredients;
- `P` to pause and resume the recipe;
- `S` to open a link safely, that is, without running its recipe;
- `C` to copy the link of the recipe;
- `R` to reload the recipe.


## Next steps

Use the slider above to move to the next step!
