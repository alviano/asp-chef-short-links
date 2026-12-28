# Change Your Mind

Something is odd with these ferries: from some places you can't come back. Ask:
```text
Change the rules of the graph: color in red the places from which I cannot come back to naples, also those with no departures. Use reach(X,Y), that is already computed.
```

Now the box is about an ingredient that is already there: the lines with `+` are new, those with `-` go away. Click its button.

Why such a long question? Without its first words, the assistant may add a second graph; without the last ones, it may compute `reach` again. And models often forget ventotene, because no ferry leaves from there: so we name the places with no departures.

**ponza** and **ventotene** must be red, and only them. Is it different? Tell the assistant what you see, as `ventotene must be red too`. Or take the change back, as below, and add these rules to those of the graph:
```asp
__graph__(node(X), color(red)) :- ferry(X,_), not reach(X,naples).
__graph__(node(Y), color(red)) :- ferry(_,Y), not reach(Y,naples).
```

## Take it back

Click **Undo** in the message that appears for a moment, or click an empty part of the page and press **Ctrl+Z**: the whole change is undone, however many ingredients it touched. The box in the chat has its button again: click it, and the red comes back.

So you can try the ideas of the assistant without fear. Ask for another color, or for bigger nodes, and keep what you like.
