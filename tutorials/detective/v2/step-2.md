# The Notebook

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `notebook`, and use this content:
```text
Anna says Bruno did it.
Bruno says Dario did it.
Carla says Carla is innocent.
Dario says Bruno is lying.
```

The output has one atom, `notebook("...")`, with the text in Base64: a text of many lines, in a single string.

The detective is sure of two things: there is only one culprit, and only one of the four tells the truth. Can you guess who did it?
