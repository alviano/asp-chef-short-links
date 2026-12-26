# Let the Program Speak

The names are right, the data arrives, and there is no plan. So some constraint is too strong. Which one?

A constraint that fails says nothing. The trick is to let it *say its name*: instead of forbidding something, we derive an atom `problem(...)`, and ask for as few problems as possible.

**Remove** the **Search Models** ingredient (in its menu **···**), and add an **Optimize** ingredient with the following content:
```asp
day(mon;tue;wed;thu;fri).
{desk(P,D) : available(P,D)} 1 :- day(D).

problem(nobody_on(D)) :- day(D), not desk(_,D).
problem(too_many_days(P)) :- desk(P,_), #count{D : desk(P,D)} > 2.
:~ problem(X). [1, X]

#show week/1.
#show desk/2.
#show problem/1.
```

No error anymore. The first week has a plan, and the third one has an explanation:
```asp
problem(nobody_on(wed)).
```

It was not a mistake in the program: nobody is available on Wednesday. This version is better also when everything works, because real data is never perfect.
