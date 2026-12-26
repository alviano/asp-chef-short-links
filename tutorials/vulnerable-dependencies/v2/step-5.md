# Draw It

A list does not show *why*. Let's draw the dependencies, and color them.

Add a **Search Models** ingredient with the following content:
```asp
library(X) :- dep(X,_).
library(X) :- dep(_,X).

risky(X) :- affected(X).
risky(X) :- vulnerable(X).

color(X,"#ff8787") :- vulnerable(X).
color(X,"#ffd43b") :- affected(X), not vulnerable(X).
color(X,"#b2f2bb") :- library(X), not risky(X).

__graph__(defaults, directed, node_radius(32), node_font("10px sans-serif")).
__graph__(node(X), label(X), color(C)) :- color(X,C).
__graph__(link(X,Y), color("#e03131")) :- dep(X,Y), risky(Y).
__graph__(link(X,Y), color("#adb5bd")) :- dep(X,Y), not risky(Y).

#show check/2.
#show __graph__/2.
#show __graph__/3.
#show __graph__/4.
```

Then add a **Graph** ingredient, and make it taller, to see all the libraries: drag the short line at its bottom.

Red libraries have the problem, yellow ones are affected, green ones are fine. Follow the red arrows, from the shop to the problems.
Write the name of a library in the search box to find it.
