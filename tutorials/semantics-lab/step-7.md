# Side by Side

Let's put the results together. Add a **Restore** ingredient with the **ID** of the **second** **Store** (the stable models), and activate **ECHO**: what is stored is added to the current model, instead of replacing it.
Add another **Restore** ingredient with the **ID** of the **third** **Store** (the supported models), again with **ECHO**.

Every stable or supported model is also a classical model. So we make a table with one row for each classical model, and we say which of them are stable, and which are supported.

Add a **Search Models** ingredient with the following content:
```asp
model(stable,I) :- stable(I).        true(stable,I,X) :- stable(I,X).
model(supported,I) :- supported(I).  true(supported,I,X) :- supported(I,X).

% the same model: the same atoms are true
differ(K,S,I) :- classical(K), true(S,I,X), not classical(K,X).
differ(K,S,I) :- classical(K,X), model(S,I), not true(S,I,X).
also(K,S) :- classical(K), model(S,I), not differ(K,S,I).

fact(X) :- classical(_,X).
column(X,C) :- fact(X), C = #count{Y : fact(Y), Y <= X}.
column(stable,N+1) :- N = #count{X : fact(X)}.
column(supported,N+2) :- N = #count{X : fact(X)}.

cell(0,C,X) :- column(X,C).
cell(K,C,"✅") :- classical(K,X), column(X,C).
cell(K,C,"✅") :- also(K,S), column(S,C).
cell(K,C,"·") :- classical(K), fact(X), column(X,C), not classical(K,X).
cell(K,C,"no") :- classical(K), model(S,_), column(S,C), not also(K,S).

#show cell/3.
```

To draw the table, add an **Encode** ingredient with
```markdown
{{= base64("RWFjaCByb3cgaXMgYSBjbGFzc2ljYWwgbW9kZWwgb2YgdGhlIHByb2dyYW06Cgp7eyAjc2hvdyBtYXRyaXgoUixDLFYpIDogY2VsbChSLEMsVikuIH19") }}
```
and a **Markdown** ingredient.

Read the last two columns from the top to the bottom: 5 classical models, 4 of them are supported, and only 2 are stable.
