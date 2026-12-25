# Who Is Knocking at the Door?

A small bookshop has a website, and the web server writes a line for every request:

```
203.0.113.7 10:02:11 GET /books 200
```

That is: who, when, what, and the result (200 is fine, 401 is a wrong password, 404 is a page that does not exist).
Somebody is up to no good. Can you find them?

(The addresses are reserved for examples, and belong to nobody.)

In this tutorial you are going to

- turn lines of text into facts with **Regex Substitution** and **Extract Facts**,
- find something suspicious with **Search Models**,
- draw the traffic with **@vis.js/Graph2d**, and make a report with **Filter** and **Table**.

Every block of code has a button to copy it.
Move the slider above to go to the next step.
