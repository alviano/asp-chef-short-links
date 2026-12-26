# What We Know About Dishes

Copy the following facts in the **Input** panel. They say how many minutes each dish takes, and what it uses:
```asp
dish("Omelette",10). uses("Omelette",("eggs";"cheese")).
dish("Spaghetti alla carbonara",20). uses("Spaghetti alla carbonara",("pasta";"eggs";"cheese";"bacon")).
dish("Pasta with tomato",20). uses("Pasta with tomato",("pasta";"tomatoes";"basil")).
dish("Caprese salad",10). uses("Caprese salad",("tomatoes";"mozzarella";"basil")).
dish("Eggplant parmigiana",60). uses("Eggplant parmigiana",("eggplants";"tomatoes";"mozzarella";"cheese";"basil")).
dish("Shakshuka",30). uses("Shakshuka",("eggs";"tomatoes";"onions")).
dish("Onion soup",60). uses("Onion soup",("onions";"bread";"cheese")).
dish("Chickpea stew",30). uses("Chickpea stew",("chickpeas";"tomatoes";"onions")).
meat("bacon").
```

The semicolons are a shortcut: in the output there is one fact for each ingredient of a dish.
```asp
uses("Omelette","eggs").
uses("Omelette","cheese").
```
