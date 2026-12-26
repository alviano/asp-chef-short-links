# The Program

Copy the program in the **Input** panel, and click its **Encode** button.
The input of a recipe is made of facts, and these are rules: once encoded, they are a single fact.
```asp
ann :- bob.
bob :- ann.
sun :- not rain.
rain :- not sun.
bob :- sun, rain.
```

To see its answer sets, add a **Search Models** ingredient, open its **Options**, set **Models to find** to `0` and turn off **Error if the number differs**.
Leave the program empty: the encoded rules are decoded and used. There are two answer sets:
```asp
rain.
§
sun.
```

Ann and Bob never come. Each of them comes *because the other one does*, and this is not a good reason.
