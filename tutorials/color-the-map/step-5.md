# Four Colors

Change the first line of the program:
```asp
#const colors = 4.
```

Now there is a solution. And there always is, for every map: it is the famous [four color theorem](https://en.wikipedia.org/wiki/Four_color_theorem).

But why are three not enough? Let's ask the data. Four countries that touch each other need four colors.
Add this rule at the end of the program:
```asp
reason(A,B,C,D) :- border(A,B), border(A,C), border(A,D), border(B,C), border(B,D), border(C,D),
    A < B, B < C, C < D.
```

There is just one such group: Argentina, Bolivia, Brazil and Paraguay.
```asp
reason("ARG","BOL","BRA","PRY").
```
