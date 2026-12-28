# The First Question

These are the ferries of a small company. Copy them in the **Input**:
```asp
ferry(naples,capri). ferry(capri,ischia). ferry(ischia,naples).
ferry(ischia,ponza). ferry(ponza,ventotene).
```

Now ask the assistant:
```text
Which places can I reach from each place, also by changing ferries? Add a Search Models with the rules for it, in reach(X,Y).
```

The question names the ingredient that we want, and the result, `reach(X,Y)`. The more precise you are, the better the answer, and the next questions can use that name.

The assistant sees your recipe and the names of the predicates, as `ferry/2`, but not your data. If it wants to read the input, you are asked first: click **OK**, these ferries are no secret.

## Read, then accept

The answer ends with a box: one new **Search Models**, with its rules. Nothing is in your recipe yet. Good rules look like these:
```asp
reach(X,Y) :- ferry(X,Y).
reach(X,Y) :- ferry(X,Z), reach(Z,Y).
```

Is there also a line with `#show`? It would hide the ferries from the next ingredients: ask `Remove #show, I need the ferries too.`

Click **Add to recipe**. If the box is wrong, or there is none, say it to the assistant as you would to a person; or add the ingredient by hand: click where you write to the assistant, press **Ctrl+J** to add something just above it, choose **Search Models**, and use the rules above.

There are 16 atoms of `reach`, and one is `reach(naples,ventotene)`: three changes, but you get there.
