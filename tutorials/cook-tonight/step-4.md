# Read the Answers

The answers are a JSON object, encoded in Base64. We need them as facts.
A **JSON Path Plus** ingredient runs one query on the object, so we need three of them.

1. Add a **JSON Path Plus** ingredient. Set **Decode** to `__output__`, the query to `$.fridge.*`, and **Output predicate** to `have`. Activate **ECHO**, because the next ingredients need the answers too.
2. Add another one, with **Decode** `__output__`, query `$.minutes`, **Output predicate** `minutes`, and **ECHO** active.
3. Add the last one, with **Decode** `__output__`, query `$.vegetarian`, and **Output predicate** `vegetarian`. This time leave **ECHO** off.

In the output, the encoded answers are now facts:
```asp
have("eggs").
have("onions").
minutes(30).
vegetarian(true).
```
