# A Program in Steps

Replace the rules of **Search Models** with these:
```asp
#program base.
state(F,0) :- start(F).

#program step(t).
{do(A,t) : act(A)} = 1.
:- do(A,t), needs(A,F), not state(F,t-1).
state(F,t) :- do(A,t), makes(A,F).
state(F,t) :- state(F,t-1), not undone(F,t).
undone(F,t) :- do(A,t), undoes(A,F).

#program check(t).
:- query(t), wanted(F), not state(F,t).

#show do/2.
```

The plan has six steps, and nobody said it.

## How to read it

They are the same rules, in three parts, and `n` is gone:

- `base` is what holds at the start. It is used once.
- `step(t)` is what one more step adds. The `t` is lowercase, because it is not a variable: clingo puts 1 in its place, then 2, then 3...
- `check(t)` is what must be true at the end. After each step clingo looks for a model, and `query(t)` is true only for the last step, so the constraint of the step before doesn't count any more.

Clingo stops at the first step with a model. The work done for the first steps is not lost: each step only adds its rules to the others.
