# Let a Template Do It

Look at the rules again: they never name the ladder or the picture. They are good for any problem made of actions, with what they need, make and undo. This way of writing plans is called STRIPS, and is more than fifty years old.

So somebody has already written these rules. Replace those of **Search Models** with
```asp
__apply_template__("@dumbo/incremental STRIPS planning",
    (action, act), (init, start), (precondition, needs),
    (adds, makes), (deletes, undoes), (goal, wanted),
    (occurs, do), (holds, state)).

#show do/2.
```

The plan is the same. Each pair has the name of a predicate in the template, and your name for it.

The templates whose names start with `@dumbo/incremental` are parts of the same thing, if you need only some of them. For example, `@dumbo/incremental inertia` says that what is true stays true, if nothing changes it. Read about them in **@dumbo/Template Documentation**.
