# The First Attempt

Add a **Search Models** ingredient with the following content:
```asp
day(mon;tue;wed;thu;fri).
{desk(P,D) : avaliable(P,D)} = 1 :- day(D).
:- desk(P,_), #count{D : desk(P,D)} > 2.

#show week/1.
#show desk/2.
```

We expect a plan for each week. But we get an error, and the recipe stops there:
```
Stopped at #10. Search Models
Error: Expecting 1 models, found 0
```

Maybe you have already seen why. Pretend that you have not!
