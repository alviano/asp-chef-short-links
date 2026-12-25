# Tables of Data

Your wishes go in the **Input panel**:
```asp
want("The Lighthouse"). want("Night Train"). want("Paper Moon").
want("Cold Harbor"). want("Deep Field"). want("Salt and Stone").
```

The catalog of the services is not something you change every day, so it can stay in the recipe.
Add an **Extensional Relation** ingredient, set its predicate to `offers`, and copy the following lines:
```
"Nimbus","The Lighthouse"
"Nimbus","Night Train"
"Nimbus","Paper Moon"
"Vela","The Lighthouse"
"Vela","Cold Harbor"
"Orbit","Night Train"
"Orbit","Cold Harbor"
"Orbit","Deep Field"
"Kite","Paper Moon"
"Kite","Deep Field"
"Pixel","Salt and Stone"
"Pixel","Paper Moon"
```

Each line is the content of a fact. Do the same for the prices, with another **Extensional Relation** ingredient and predicate `price`:
```
"Nimbus",9
"Vela",6
"Orbit",15
"Kite",4
"Pixel",7
```

The output has your wishes, and the two tables:
```asp
want("The Lighthouse").
offers("Nimbus","The Lighthouse").
price("Nimbus",9).
```
