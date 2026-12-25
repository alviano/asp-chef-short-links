# Time Flies

A movie needs a clock. Add a **Timer** ingredient, and set its interval to `1` second.

Every second the timer runs the ingredients that follow it, and adds the time of the day to the model, as in `__timer__(15,42,7)`.
Look at the output: it changes by itself!

The ingredients *before* the timer are not executed again. The movie is computed only once.

Now let's choose the grid to show. Add a **Search Models** ingredient with the following content:
```asp
seconds(3600*H+60*M+S) :- __timer__(H,M,S).
start(3600*H+60*M+S) :- __key__(_,_,time(H,M,S)).
start(0) :- not __key__(_,_,_).

now((T-T0+86400) \ 32) :- seconds(T), start(T0).
living(R,C) :- now(T), alive(R,C,T).

#show size/1.
#show now/1.
#show living/2.
#defined __key__/3.
```

There is something about a `__key__` that we don't have yet. Be patient, it is for a later step.
