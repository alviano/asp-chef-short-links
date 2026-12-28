# Draw It

A list of atoms is not a map. Ask:
```text
Draw the ferries as a graph, with an arrow for each ferry.
```

This time the box has two ingredients: a **Search Models** that writes the graph in the predicate `__graph__`, and a **Graph** that shows it. You don't need to know that predicate: the assistant has read the documentation. The line above its answer tells what it asked for, if it asked for something.

Click **Add to recipe**, and look above the chat: five places and five arrows.

If the box says that something is wrong, click **Ask to correct it**: the assistant reads the error, and tries again.

To add them by hand, click where you write to the assistant and press **Ctrl+J**, once for a **Search Models** with these rules, and once more for a **Graph**:
```asp
__graph__(link(X,Y), directed) :- ferry(X,Y).
__graph__(node(X), label(X)) :- ferry(X,_).
__graph__(node(Y), label(Y)) :- ferry(_,Y).
```
