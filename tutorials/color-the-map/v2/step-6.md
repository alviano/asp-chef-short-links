# Draw the Map

We know where the countries are, so we can put them in the right place.
Add another **Search Models** ingredient:
```asp
palette(1,"#ffd43b"). palette(2,"#8ce99a"). palette(3,"#74c0fc"). palette(4,"#ffa8a8").

__graph__(defaults, node_radius(22), node_font("24px sans-serif")).
__graph__(node(X), label(Flag), color(P), fx(13*(Lon+85)), fy(13*(11-Lat))) :-
    country(X,_,Flag), position(X,Lat,Lon), color(X,C), palette(C,P).
__graph__(link(X,Y), undirected, color("#adb5bd")) :- border(X,Y), country(Y,_,_), X < Y.
```

Here `fx` and `fy` fix the position of a node, in pixels from the top left corner. They are the longitude and the latitude, moved and enlarged to fill the picture. (The latitude has a minus, because on the screen `y` grows downward.)

Then add a **Graph** ingredient, and make it taller, to see the whole continent: drag the short line at its bottom.

It is not a map with coastlines, but you can recognize it. Is there a link between two countries with the same color?
