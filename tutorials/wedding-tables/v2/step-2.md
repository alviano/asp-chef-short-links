# The Guests

Copy the following facts in the **Input** panel:
```asp
guest("Ada"). guest("Bruno"). guest("Chiara"). guest("Dario"). guest("Elena"). guest("Fabio").
guest("Greta"). guest("Hugo"). guest("Irene"). guest("Luca"). guest("Marta"). guest("Nico").

knows("Ada","Bruno"). knows("Ada","Chiara"). knows("Bruno","Chiara"). knows("Chiara","Dario").
knows("Dario","Elena"). knows("Elena","Fabio"). knows("Elena","Greta"). knows("Fabio","Greta").
knows("Greta","Hugo"). knows("Hugo","Irene"). knows("Irene","Luca"). knows("Luca","Marta").
knows("Marta","Nico"). knows("Irene","Marta"). knows("Nico","Ada").

together("Ada","Bruno").
apart("Chiara","Greta"). apart("Dario","Irene").

__const__(tables,3).
__const__(seats,4).
```

The last two facts are parameters. We are going to use them soon.
