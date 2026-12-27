# A Mistake Without Errors

When something is broken, ASP Chef tells you, and the assistant can correct itself. The dangerous mistakes are the others: rules that look right, run without errors, and say something false.

Let's make one. In the **Search Models** with `reach`, replace the rules with these:
```asp
reach(X,Y) :- ferry(X,Y).
reach(X,Z) :- ferry(X,Y), ferry(Y,Z).
```

They look fine, don't they? But now **naples** is red too: from Naples you can't come back to Naples!

(It is not red? Then the rules of your graph compute `reach` again, on their own. Replace them with those written in the previous two steps.)

Can you see why? If not, ask:
```text
Now naples is red too, but there are ferries that go back to it. Find the mistake and fix it.
```

A good answer says that the second rule allows only one change of ferry, and that Naples needs two. Accept the correction, and check: only **ponza** and **ventotene** are red.

Assistants can also make things worse: they are sure of what they say, even when it is wrong. If this happens, don't insist: click **Undo**, and write again the two rules of `reach` of the third step.

## How to check

You found this mistake because you knew the answer. Do the same with the answers of an assistant: try them on data so small that you can solve them by hand. Then change the data:

- add `ferry(ventotene,naples).` to the **Input**: no place is red;
- remove it: the two places are red again.
