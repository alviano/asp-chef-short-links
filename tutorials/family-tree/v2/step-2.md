# The Family

Copy the following facts in the **Input** panel:
```asp
parent("Rosa",("Carlo";"Lucia";"Paolo")).
parent("Carlo",("Anna";"Marco")).
parent("Lucia","Elena").
parent("Paolo",("Sara";"Luca")).
parent("Anna","Gaia").
parent("Luca","Nico").
me("Gaia").
```

`parent(X,Y)` means that `X` is a parent of `Y`. To keep it simple, we follow only one parent of each person.
The semicolons are a shortcut, and the output has one fact for each child:
```asp
parent("Rosa","Carlo").
parent("Rosa","Lucia").
parent("Rosa","Paolo").
```
