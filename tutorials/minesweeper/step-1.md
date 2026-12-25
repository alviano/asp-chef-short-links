# Minesweeper

In Minesweeper, the number in an open cell says how many of the (up to eight) cells around it hide a mine.
Here is a game that somebody left open. The cells with `?` are still closed:

```
??????
?1122?
?1001?
?2101?
??1011
??1000
```

Which cells can we open without any risk?
And if we must take a risk, which one is the smallest?

In this tutorial you are going to

- read a grid with **Parse CSV**,
- compute what is true in *all* the solutions with **Intersection**,
- compare many models with **Merge**.

Every block of code has a button to copy it.
Move the slider above to go to the next step.
