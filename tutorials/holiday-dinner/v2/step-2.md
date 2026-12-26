# The Kitchen

Copy the following facts in the **Input** panel.
A fact `task(Name,Duration,Where)` is something to do, and its duration is in slots of 10 minutes: roasting the turkey takes 9 slots of the oven, that is, one hour and a half.
```asp
task("Stuff the turkey",3,cook). task("Roast the turkey",9,oven). task("Carve the turkey",2,cook).
task("Peel the potatoes",4,cook). task("Roast the potatoes",5,oven).
task("Make the pie",5,cook). task("Bake the pie",4,oven).
task("Chop the vegetables",4,cook). task("Simmer the soup",6,stove).
task("Make the gravy",3,stove). task("Lay the table",3,cook). task("Make the salad",3,cook).
task("Whip the cream",2,cook).

before("Stuff the turkey","Roast the turkey"). before("Roast the turkey","Carve the turkey").
before("Peel the potatoes","Roast the potatoes"). before("Make the pie","Bake the pie").
before("Chop the vegetables","Simmer the soup"). before("Roast the turkey","Make the gravy").

capacity(oven,1). capacity(stove,2).
dinner(19,30).

cooks(1).
```

For now, there is one cook.
