# From Lines to Facts

Each line has the same shape, so we can describe it with a *regular expression*, and rewrite it as a fact.

Add a **Regex Substitution** ingredient, and fill in its fields:

- the pattern, between the two **/**, is `^(\S+) (\d+):0?(\d+):0?(\d+) (\w+) (\S+) (\d+)$`
- the flags, after the second **/**, are `gm`, that is, all the matches, line by line
- the **Replacement** is `request("$1",$2,$3,$4,"$5","$6",$7).`

Every group in round brackets is a part to keep, and `$1`, `$2`, ... put it in the fact. The `0?` removes the zero from `02`.

The text is still encoded. Add an **Extract Facts** ingredient to get the facts out of it. (It works with simple facts: there must be no other brackets inside.)
```asp
request("203.0.113.7",10,2,11,"GET","/books",200).
request("198.51.100.23",12,40,1,"POST","/login",401).
```
